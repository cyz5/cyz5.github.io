

## 1. 学习目标

|层级|本课完成后应具备的能力|
|---|---|
|理解|区分 **ISO C++ 语言基线**、**freestanding 实现**、历史 **Embedded C++（EC++）** 、**MISRA C++:2023** 与项目自己的语言子集，明确各自约束什么。|
|掌握|用编译选项、静态分析、链接产物审计和目标板测试，将子集规则落实到应用代码、第三方库、启动代码和 ISR。|
|精通|从源码追踪到目标文件和汇编，解释异常、RTTI、静态初始化、虚分派、模板实例化和原子操作的 Flash、RAM 与时延成本。|
|能够设计|为 MCU/RTOS 固件制定可执行的 C++17 子集，定义调用上下文、资源上限、准入证据和例外机制。|

## 2. 前置要求

- **知识要求**：理解对象生命周期、RAII、模板实例化、C++ 内存模型、Cortex-M 异常入口、RTOS 调度、ELF 段和链接脚本。
- **技能要求**：能读取 `objdump` 反汇编和链接 map，能追踪复位到 `main()` 的路径，能用 DWT、定时器或 GPIO 测量板上时延，能检查第三方库的构建选项。

## 3. 技术概述

**嵌入式 C++ 项目子集是一份可验证的工程约定**。它规定哪些特性可在什么上下文使用、允许引入哪些运行时依赖，以及用什么证据证明最终固件满足约束。例如，允许启动阶段使用受控分配器、同时要求控制 ISR 的调用图内无分配、无阻塞，属于项目子集规则。

|层次|解决的问题|工程产物|
|---|---|---|
|**ISO C++ 语言版本**|语言、对象模型和标准库接口的语义|C++17 基线、编译器版本、目标 ABI|
|**Freestanding 实现**|无完整宿主环境时，工具链提供的语言和标准库支持|可用头文件、启动路径、ABI 和运行库清单|
|**历史 EC++**|面向早期嵌入式工具链收缩 C++ 特性范围，经典定义排除模板、异常和 RTTI 等特性|遗留编译器、库或维护项目的兼容约束|
|**MISRA C++:2023**|面向关键系统的 C++ 编码规则与指南，语言基线为 C++17|分析规则配置、违规处置、偏离记录|
|**项目子集**|产品的内存上限、任务和 ISR 上下文、初始化次序、依赖与 ABI 边界|构建配置、源码规则、产物门禁、测量报告|

`-ffreestanding` 表达编译环境假设。以 GCC 为例，它隐含 `-fno-builtin`，但编译器仍可能生成对内存操作例程或目标 ABI 辅助函数的调用。编译器接受一个头文件、最终镜像链接成功、该接口满足实时预算，是三个需要分别验证的结果。[GCC C 方言选项](https://gcc.gnu.org/onlinedocs/gcc/C-Dialect-Options.html) · [MISRA C++](https://misra.org.uk/misra-cpp/)

## 4. 核心特性横向对比

|维度|历史 EC++|C++17 项目子集|MISRA C++:2023 加项目子集|
|---|---|---|---|
|适用目标|遗留工具链和代码维护|新产品的资源、实时性与可移植性约束|关键系统编码合规与产品约束|
|模板|经典子集排除模板|可批准定长容器、编译期校验和静态分派|按适用规则分析，再评估实例化成本|
|异常与 RTTI|经典子集排除|可按镜像或模块策略禁用|依据适用规则、部署环境和项目约束决定|
|多态|受历史工具链和子集限制|静态分派、函数表或受控虚分派|同时评估调用关系、生命周期和分析覆盖|
|内存管理|由交付库与项目决定|可按启动、运行、ISR 分阶段约束|编码规则、偏离流程与资源预算共同约束|
|验收证据|编译器与遗留库兼容性|编译配置、ELF、map、反汇编、目标板测试|增加规则适用性、分析覆盖和偏离记录|

**课程基线**采用 **C++17、Cortex-M4 裸机或静态配置 RTOS、固定容量存储、错误显式返回**。目标固件中的异常与 RTTI 采用禁用策略。量产项目应将这些选择落实到具体构建目标和调用上下文。

## 5. 底层原理与功能特性深度解析

### 5.1 编译选项决定翻译单元如何生成代码

```
arm-none-eabi-g++ -std=c++17 -mcpu=cortex-m4 -mthumb -Os \
  -ffreestanding -fno-exceptions -fno-rtti \
  -ffunction-sections -fdata-sections \
  -Wall -Wextra -Wconversion -Wsign-conversion \
  -c controller.cpp -o controller.o
```

- **`-fno-exceptions`** 对当前翻译单元生效。预编译库仍可能引入异常相关代码，需审计最终 ELF 和依赖构建配置。
- **`-fno-rtti`** 关闭 GCC 为相关语言操作生成的 RTTI。虚函数仍可使用，虚表及间接调用仍可能存在。混用不同 RTTI 设置的继承层次需遵循工具链限制。
- **`-ffunction-sections` 和 `-fdata-sections`** 配合链接器 `--gc-sections` 回收未引用输入段。向量表、启动表等由硬件或链接脚本间接引用的段，应按平台启动契约保留并在产物中验证。

[GCC C++ 方言选项](https://gcc.gnu.org/onlinedocs/gcc/C_002b_002b-Dialect-Options.html) · [GNU ld 选项](https://sourceware.org/binutils/docs/ld/Options.html)

### 5.2 异常边界与显式错误传播

在采用表驱动展开的目标上，异常成本可能分布在展开表、运行库、清理路径和抛出路径中。正常路径和失败路径需要独立核算。禁用异常的模块还要审查依赖接口的失败行为。`noexcept` 是函数契约，异常逃逸时会触发 `std::terminate`，因此调用链必须与契约匹配。

```
#include <cstdint>
#include <limits>

enum class ScaleStatus : std::uint8_t {
    ok,
    out_of_range,
};

struct ScaleResult {
    ScaleStatus status;
    std::int32_t value;
};

[[nodiscard]] ScaleResult scale(std::int32_t sample,
                                std::int32_t gain) noexcept {
    const auto product = static_cast<std::int64_t>(sample) * gain;
    if (product < std::numeric_limits<std::int32_t>::min() ||
        product > std::numeric_limits<std::int32_t>::max()) {
        return {ScaleStatus::out_of_range, 0};
    }
    return {ScaleStatus::ok, static_cast<std::int32_t>(product)};
}
```

乘法在扩宽后发生，覆盖两个 `int32_t` 操作数的完整取值域。上线时还要检查目标汇编，确认 64 位操作新增的指令或辅助调用符合热路径预算。

### 5.3 常量初始化与局部静态守卫

启动代码通常在进入应用前完成 `.data` 搬运、`.bss` 清零和构造函数数组调用，实际顺序以 BSP 为准。跨翻译单元的动态初始化带来依赖顺序问题。需要首次动态初始化的函数局部静态对象还可能生成 **guard** 调用，包括 `__cxa_guard_acquire` 和 `__cxa_guard_release`。

```
#include <cstdint>

struct AdcConfig {
    std::uint16_t sample_hz;
    std::uint8_t channel;
};

constexpr AdcConfig kCurrentSense{20000U, 3U};

static_assert(kCurrentSense.sample_hz == 20000U);
```

硬件初始化由启动编排代码显式执行并返回状态。`-fno-threadsafe-statics` 会移除相关线程安全机制，采用该选项前需证明不存在并发首次初始化，或用规则排除需要动态初始化的局部静态对象。

### 5.4 模板与多态的成本来自实际生成代码

```
#include <cstdint>

template <typename Driver>
[[nodiscard]] bool set_output(Driver& driver, std::uint16_t value) noexcept {
    static_assert(noexcept(driver.write(value)));
    return driver.write(value);
}

struct OutputPort {
    void* context;
    bool (*write)(void*, std::uint16_t) noexcept;
};

[[nodiscard]] bool set_output(OutputPort port,
                              std::uint16_t value) noexcept {
    return port.write != nullptr && port.write(port.context, value);
}
```

模板版本让编译器在实例化点看到驱动类型，可内联，也可能为每种驱动复制代码。函数表版本统一了调用接口，成本来自上下文、函数指针和间接分派。虚分派的典型非去虚化路径要读取对象的虚表指针和槽位，再间接跳转，具体布局由 ABI 与继承结构决定。评估时固定优化级别与 LTO 设置，并确认反汇编中实际保留了哪种调用。

### 5.5 RAII 可以约束寄存器操作的作用域

```
#include <cstdint>
#include "platform_cmsis.h"  // BSP 提供的 CMSIS 设备头文件封装

class InterruptMask final {
public:
    InterruptMask() noexcept : saved_(__get_PRIMASK()) {
        __disable_irq();
    }

    ~InterruptMask() noexcept {
        __set_PRIMASK(saved_);
    }

    InterruptMask(const InterruptMask&) = delete;
    InterruptMask& operator=(const InterruptMask&) = delete;

private:
    std::uint32_t saved_;
};
```

保存并恢复 **PRIMASK** 可保留调用前的屏蔽状态，支持同一内核上的嵌套作用域。该屏蔽范围覆盖可配置优先级异常，NMI、HardFault、DMA 和其他内核仍需按各自机制处理。FreeRTOS 等系统还定义了自身的临界区与中断优先级契约，访问内核对象时使用对应的端口 API。[CMSIS Core 寄存器访问](https://arm-software.github.io/CMSIS_6/latest/Core/group__Core__Register__gr.html)

## 6. 性能量化分析

下表是 **Cortex-M4、80 MHz、32 位目标 ABI** 下的容量计算和验收示例。当前没有目标板或构建产物，**实测周期数与镜像开销待采集**。表中的周期阈值、类型尺寸和段大小应按实际构建分别验证。

|项目|计算值或验收示例|验证方式|
|---|---|---|
|80 MHz 周期换算|**12.5 ns/周期**|核对实际核心时钟配置|
|20 kHz 中断周期预算|**50 µs = 4,000 周期**|用定时器或 GPIO 核对中断触发频率|
|若给 ISR 正文分配 5 µs|**400 周期**|分别测正文、异常入口与退出、可抢占条件下的端到端延迟|
|第 10 节 64 个 `uint16_t` 槽位|**128 B** 数据区|`sizeof`|
|若两个索引原子各 4 B、对齐 4 B|队列对象 **136 B**，另查所在段的链接对齐|`sizeof`、`alignof` 和 map|
|队列从 64 降到 32 槽|数据区少 **64 B**，可存样本数减半|突发与消费者停顿测试|
|20 kHz 连续采样、初始队列为空|**64 个样本覆盖约 3.2 ms**；若停顿时已有 16 个样本，剩余容量约 **2.4 ms**|注入消费者停顿并核对首次丢样时刻|
|虚分派、RTTI、异常、静态守卫的镜像增量|**由基线与候选 ELF 的差值确定**|固定工具链及链接配置，对照 map、符号、段和反汇编|

用以下口径核算资源：

- **时间** `t_us = cycles × 1,000,000 / core_clock_hz`。分别记录最小值、中位数、P99、测试最大值，并写明抢占、DMA、Flash 等待状态和测试覆盖范围。测试最大值与经过分析的最坏执行时间上界应分别报告。
- **Flash** 统计落在 Flash 加载地址范围中的可装载内容，包括 `.data` 的加载镜像，并单列对齐和填充。使用差分公式 `ΔFlash = Flash_candidate − Flash_baseline`。
- **RAM** 按链接布局累计静态数据、预留栈、任务栈、池或堆以及特殊内存区。静态任务栈已经计入 `.bss` 时，避免重复累计。运行期另测任务和 ISR 的栈峰值。
- **队列容量** 根据最坏停顿期间的到达量、停顿前积压及突发余量计算。消费者运行时的长期处理速率也必须覆盖持续输入速率，否则扩容只会推迟溢出。

### 可复现的目标板测量

对实现 DWT `CYCCNT` 的 Cortex-M 目标，在 BSP 中启用追踪与周期计数器并确认计数确实递增。以下封装把计时边界固定在一次间接调用之外，因此测试体应消费结果，并在反汇编中检查目标代码仍然存在。

```
#include <cstdint>
#include "platform_cmsis.h"

using BenchmarkBody = void (*)() noexcept;

[[nodiscard]] std::uint32_t measure_cycles(BenchmarkBody body) noexcept {
    __COMPILER_BARRIER();
    const std::uint32_t begin = DWT->CYCCNT;
    __COMPILER_BARRIER();

    body();

    __COMPILER_BARRIER();
    const std::uint32_t end = DWT->CYCCNT;
    __COMPILER_BARRIER();
    return end - begin;
}
```

用同样的封装测空测试体，报告原始周期和计时基线。无符号差值支持计数器在测量中跨过一次回绕，前提是实际测量区间短于一个完整计数周期。**ISR 端到端延迟**另用硬件触发与 GPIO 边沿测量，以覆盖入口、抢占和退出。

## 7. 应用场景选型指南

```
入口：新增一种 C++ 特性、依赖或抽象
├─ 调用链可从 ISR 或硬实时任务进入
│  ├─ 类型在构建时确定 → 直接调用或静态分派，核对汇编和周期
│  ├─ 运行时必须切换驱动 → 函数表或受控虚分派，测量完整调用链
│  └─ 需要跨 ISR 与任务传递数据
│     ├─ 单生产者、单消费者 → 固定容量 SPSC，验证原子指令与溢出策略
│     └─ 多生产者或需要阻塞等待 → 对应 RTOS 原语，验证 ISR API 和优先级
├─ 仅在启动或维护任务中使用
│  ├─ 容量已知 → 固定缓冲区或对象池，定义耗尽结果
│  └─ 容量随配置变化 → 按预算审批分配域，测量峰值和失败路径
└─ 需要编码合规
   └─ 增加适用性分析、规则覆盖、偏离记录和版本化证据
```

|场景需求|方案|理由|
|---|---|---|
|20 kHz 控制 ISR|直接调用或静态分派，定长状态|调用关系和存储边界可从产物追踪|
|多板型共享上层协议|在启动时绑定函数表或受控虚接口|隔离板型差异，运行期分派成本可测|
|自检失败时进入安全态|显式初始化顺序与错误码|失败路径可以注入并验证输出状态|
|审核第三方静态库|固定库版本、构建选项和依赖符号基线|让库的运行时行为进入同一套验收范围|

## 8. 工程最佳实践

|特性|ISR|硬实时任务|启动或维护任务|准入证据|
|---|---|---|---|---|
|固定容量容器、`constexpr`|允许|允许|允许|对象尺寸、边界检查、最坏操作次数|
|模板静态分派|允许|允许|允许|ELF 尺寸和热路径反汇编|
|函数表或虚分派|有时延预算时允许|有时延预算时允许|允许|生命周期、实际分派路径和时延|
|原子操作|限批准的操作与内存序|按任务间契约|按并发模型|锁自由检查、反汇编、抢占测试|
|动态分配|禁用|默认禁用|仅进入批准的分配域|容量、时延、耗尽策略和调用图|
|动态初始化的局部静态对象|禁用|默认禁用|按启动与并发契约批准|guard 调用、首次进入路径|
|异常与 RTTI|按本课目标配置禁用|同左|同左|翻译单元配置、第三方库和最终 ELF|

- **构建门禁**覆盖应用、BSP 和自编译依赖。链接时生成 map。使用 `arm-none-eabi-size -A`、`arm-none-eabi-nm -C`、`arm-none-eabi-readelf -SW` 和 `arm-none-eabi-objdump -d -C` 核查结果。
- **符号门禁**按策略检查分配函数、`__cxa_throw`、`__cxa_guard_*`、终止处理函数及可能的原子辅助调用。对允许仅在启动阶段使用的符号，继续查来源和调用点。单独出现 `.ARM.exidx` 需要结合工具链配置和引用来源判断。
- **接口规范**规定所有权、借用指针有效期、失败时输出状态以及并发上下文。C ABI 边界使用明确的宽度和布局，固定工具链或验证跨模块 ABI。
- **RTOS 优先级**按具体端口配置规则审核。对 Cortex-M FreeRTOS 端口，核对调用 `FromISR` API 的中断优先级、NVIC 优先级位数及配置值的编码，再用抢占压力测试验证。涉及任务间互斥时，核对互斥量的优先级继承语义和最长持锁时间。
- **合规偏离**绑定规则、代码位置、理由、替代控制措施和验证证据。将第三方代码的适用范围记录在案。

## 9. 常见错误与避坑指南

### 9.1 用 `volatile` 发布普通共享数据

```
// 错误
std::uint32_t sample;
volatile bool ready;

void publish_bad(std::uint32_t value) noexcept {
    sample = value;
    ready = true;
}
```

**根因**是 `volatile` 访问没有建立普通共享数据的发布与获取关系，单个标志还可能掩盖生产者覆盖未消费数据的问题。**风险**包括读到旧数据、丢样和优化后才出现的竞争。**正确实现**使用第 10 节的固定容量 SPSC 队列，通过 release/acquire 交付槽位，并显式处理队列满。

### 9.2 窄化后才检查范围

```
// 错误
const auto command = static_cast<std::uint16_t>(raw);
if (command > 1000U) {
    return false;
}

// 正确。raw 的接口类型为 std::int32_t。
if (raw < 0 || raw > 1000) {
    return false;
}
const auto command_checked = static_cast<std::uint16_t>(raw);
```

**根因**是转换已改变原值。例如 `65536` 转为 `uint16_t` 得到 `0`。**风险**是越界命令被当作合法低值。先验证原始值域，再转换。

### 9.3 临界区退出时无条件开中断

```
// 错误
__disable_irq();
update_registers();
__enable_irq();

// 正确。裸机共享寄存器更新遵循第 5 节的屏蔽契约。
{
    const InterruptMask mask;
    update_registers();
}
```

**根因**是退出逻辑丢失进入前的屏蔽状态。**风险**是嵌套调用提前打开中断，ISR 观察到外层更新的中间状态。恢复保存的状态，并把作用域限制在必须原子完成的寄存器操作。

### 9.4 在实时路径误用自动扩容容器

```
// 错误。容量不足会走分配路径。
samples.push_back(value);

// 正确。ISR 使用固定容量队列，显式记录溢出。
if (!samples_queue.try_push(value)) {
    platform_latch_sample_overflow_from_isr();
}
```

**根因**是容器容量变化引入分配、复制或移动，以及与运行库相关的失败路径。**风险**包括周期超限、分配失败和运行期终止。ISR 记录操作自身也要有固定成本，并纳入同一预算。

### 9.5 关掉静态守卫后保留并发首次初始化

```
// 错误。两个执行上下文可能同时首次调用。
Driver& driver_bad() noexcept {
    static Driver driver = make_driver();
    return driver;
}

// 正确。由启动编排初始化，然后把依赖交给任务。
Driver driver;
if (!driver.init()) {
    platform_startup_failed();
    return;
}
run_tasks(driver);
```

**根因**是编译选项改变了局部静态对象的并发初始化保护，应用仍允许多个上下文首次访问。**风险**包括重复配置外设、观察到部分初始化状态和硬件状态混乱。启动完成后再开放消费者，并让驱动对象的寿命覆盖所有借用者。

## 10. 多机制组合使用方案

下面的框架组合 **固定容量存储、SPSC 所有权、显式错误、静态对象、C ABI 中断入口**。队列只有一个生产者和一个消费者，容量为 2 的幂，所有槽位均可使用。BSP 的 `platform_take_adc_sample` 契约是读取一个有效样本并完成平台要求的确认操作，无样本时返回 `false`。启动顺序由 BSP 保证，队列初始化完成后才使能 ADC 中断。

```
#include <array>
#include <atomic>
#include <cstddef>
#include <cstdint>
#include <type_traits>

template <typename T, std::size_t Capacity>
class SpscQueue final {
    using Index = std::uint32_t;

    static_assert(Capacity >= 2U);
    static_assert((Capacity & (Capacity - 1U)) == 0U);
    static_assert(Capacity < (std::uint64_t{1} << 31U));
    static_assert(std::is_trivial_v<T>);
    static_assert(std::is_nothrow_copy_assignable_v<T>);
    static_assert(std::atomic<Index>::is_always_lock_free);

    static constexpr Index kCapacity = static_cast<Index>(Capacity);
    static constexpr Index kMask = kCapacity - 1U;

public:
    [[nodiscard]] bool try_push(const T& value) noexcept {
        const Index write = write_.load(std::memory_order_relaxed);
        const Index read = read_.load(std::memory_order_acquire);
        if (write - read == kCapacity) {
            return false;
        }

        slots_[write & kMask] = value;
        write_.store(write + 1U, std::memory_order_release);
        return true;
    }

    [[nodiscard]] bool try_pop(T& value) noexcept {
        const Index read = read_.load(std::memory_order_relaxed);
        const Index write = write_.load(std::memory_order_acquire);
        if (read == write) {
            return false;
        }

        value = slots_[read & kMask];
        read_.store(read + 1U, std::memory_order_release);
        return true;
    }

private:
    std::array<T, Capacity> slots_{};
    std::atomic<Index> write_{0U};
    std::atomic<Index> read_{0U};
};

[[nodiscard]] bool platform_take_adc_sample(std::uint16_t& value) noexcept;
void process_adc_sample(std::uint16_t value) noexcept;
void handle_sample_overflow() noexcept;

namespace {
SpscQueue<std::uint16_t, 64U> samples;

// 运行期由 ISR 单独置位，消费者读取。置位后保持故障记录。
std::atomic<std::uint32_t> sample_overflow{0U};
}

extern "C" void ADC_IRQHandler() noexcept {
    std::uint16_t value{};
    if (platform_take_adc_sample(value) && !samples.try_push(value)) {
        sample_overflow.store(1U, std::memory_order_relaxed);
    }
}

void run_sample_job() noexcept {
    if (sample_overflow.load(std::memory_order_relaxed) != 0U) {
        handle_sample_overflow();
        return;
    }

    constexpr std::size_t kMaxSamplesPerJob = 8U;
    std::uint16_t value{};
    for (std::size_t i = 0; i < kMaxSamplesPerJob; ++i) {
        if (!samples.try_pop(value)) {
            break;
        }
        process_adc_sample(value);
    }
}
```

- **写入发布**通过 `write_` 的 release/acquire，确保读方看到已写好的槽位。**读取完成发布**通过 `read_` 的 release/acquire，确保写方只复用已经读完的槽位。各端自有索引的读取使用 relaxed。
- 索引按 `uint32_t` 回绕，队列容量是 2 的幂，槽位映射跨回绕保持一致。锁自由断言是编译期准入条件，最终仍需核对工具链在 ISR 环境中生成的原子操作。
- 每次任务最多消费 **8 个**样本。以 **20 kHz** 连续输入为例，若任务每 **250 µs** 调用一次，平均每次到达 **5 个**样本，配额还有 **3 个**用于消化积压。调度抖动、任务实际运行时间和其他暂停仍需实测。
- 溢出采用**粘滞告警**。告警检查到任务开头执行，ISR 在本轮处理期间置位时，本轮剩余样本仍可能被处理。若控制链要求溢出立即禁止输出，按故障反应预算在 ISR 或硬件保护链路中动作。恢复或重建队列前先停生产者并同步消费者。

## 11. 工业级实际案例分析

以下两个场景采用工业现场常见约束建模，验收阈值为课程设计值。

### 11.1 电机驱动器的采样与诊断分流

**需求**为 20 kHz 触发电流采样，控制更新在本周期内完成，诊断积压可计数，过流保护具有独立的反应路径。

**架构**由定时器触发 ADC。控制 ISR 读取当前样本，直接更新定点控制器和 PWM 影子寄存器。诊断通过第 10 节的 SPSC 队列进入低优先级任务。过流按产品要求进入外设硬件保护或专用故障路径。

```
void current_sample_from_isr(std::uint16_t sample) noexcept {
    const auto duty = current_controller.step(sample);
    pwm.write_shadow(duty);

    if (!diagnostic_samples.try_push(sample)) {
        latch_diagnostic_loss_from_isr();
    }
}
```

**设计要点**是同时验证采样到输出写入的延迟，以及定时器何时把影子寄存器装载到生效寄存器。以 **5 µs** 作为示例 ISR 正文预算，在 80 MHz 下为 **400 周期**。测试应覆盖诊断队列满、DMA 总线竞争和高优先级中断抢占。诊断丢样与控制故障采用各自的状态和处置契约。

### 11.2 多板型工业 I/O 模块的启动自检

**需求**为同一镜像支持多个硬件版本，启动后选择总线驱动，配置失败时保持输出禁用，并上报失败阶段。

**架构**由启动代码读取板型、绑定常驻驱动、验证回读，再允许应用使能输出。运行期使用第 5 节的 `OutputPort`，其 `context` 由应用长期持有。

```
enum class IoStartup : std::uint8_t {
    ok,
    unsupported_board,
    driver_init_failed,
    self_test_failed,
};

[[nodiscard]] IoStartup start_io(BoardId board,
                                 OutputPort& port) noexcept {
    platform_disable_outputs();
    port = {};

    if (!is_supported(board)) {
        return IoStartup::unsupported_board;
    }

    OutputPort candidate{};
    if (!bind_and_init_driver(board, candidate)) {
        shutdown_board_driver(board);
        return IoStartup::driver_init_failed;
    }

    if (!verify_driver_readback(candidate)) {
        shutdown_board_driver(board);
        return IoStartup::self_test_failed;
    }

    port = candidate;
    return IoStartup::ok;
}
```

**设计要点**是 `shutdown_board_driver()` 必须能处理部分初始化，且 `start_io()` 由启动编排独占调用。验证覆盖未识别板型、总线超时、回读错误和复位后的输出电平。函数成功返回后，上层依据完整系统自检结果决定何时使能物理输出。

## 12. 高频问题深度答疑

1. **企业规范写“使用 Embedded C++”有可执行性吗？**  
    需要补齐语言版本、工具链、适用范围、禁止项和验证证据。遗留合同若明确要求经典 EC++，还要锁定其规范版本及厂商扩展。新项目可直接规定 C++17 和项目子集。
    
2. **禁用异常和 RTTI 后，为什么镜像仍有 `.ARM.exidx` 或 `__cxa_*`？**  
    `.ARM.exidx` 属于 Arm 展开信息，可能由工具链和库配置产生。`__cxa_*` 还包括静态初始化守卫、纯虚调用处理等不同机制。用 map 确定定义和引用来源，再按符号语义判定。[Arm ABI 发布页](https://github.com/ARM-software/abi-aa/releases)
    
3. **能把 `std::array`、`std::atomic`、`std::vector` 一起批准吗？**  
    审批粒度应落在具体类型和操作。`std::array` 的存储容量由类型确定，仍要审查元素的构造和复制。原子类型需验证锁自由和目标指令。`std::vector` 扩容会牵涉分配和元素迁移，应按调用上下文和容量策略评估。
    
4. **静态分派在量产固件里总是更快吗？**  
    它可以暴露内联机会。虚调用也可能被去虚化，模板过度实例化还会改变 Flash 布局和指令取址行为。固定目标和 LTO 配置，核对机器码并测量完整调用链。
    
5. **锁自由原子能直接写进 ISR 允许清单吗？**  
    清单应列出**具体类型、操作和目标**。锁自由的读改写可能由带重试的独占访问循环实现，受抢占影响。先检查实现是否调用运行库，再评估重试、屏障和嵌套中断下的执行上界。
    
6. **通过 MISRA 静态分析后，为什么还需要审计 ELF？**  
    源码分析检查其覆盖范围内的规则。链接可能引入 ABI 辅助函数、预编译库、启动或展开内容。最终 ELF、map 和反汇编还能回答 RAM、Flash、调用关系和初始化顺序的问题。
    

## 13. 课程核心总结

- 嵌入式 C++ 子集应明确**语言基线、特性规则、调用上下文和验收证据**。
- 资源管理优先采用**编译期容量、显式初始化、明确所有权和有界失败路径**。在 ISR 边界额外验证抢占、原子指令和故障反应时间。
- 性能评估先确认实际分派方式。**已内联调用**可消除调用边界，**直接调用**具有固定目标，**保留的间接调用**需要测量分派及目标执行时间。Flash 占用排序由实例化数量、内联和链接布局决定。
- 选型从**调用上下文、资源上限、失败模式**出发，并在目标编译器生成的镜像上验收。

## 14. 快速参考速查表

### 场景选型

|需求|默认方案|关键检查|
|---|---|---|
|ISR 传递定长样本|SPSC 队列|单生产者、单消费者、容量、溢出处理|
|运行时切换驱动|函数表或受控虚接口|句柄有效期、间接调用时延|
|外设依赖初始化|显式启动步骤|失败释放、输出禁用、使能顺序|
|运行期存储上界|`std::array` 或定长池|元素成本、容量耗尽路径|
|ISR 与 RTOS 交互|对应 `FromISR` API|优先级阈值、调度请求、端口契约|

### 特性速查

|特性|主要成本|核查手段|
|---|---|---|
|`constexpr`|需要保留对象时可能占用只读数据空间|ELF 符号和段布局|
|模板|多实例代码与数据体积|符号尺寸、map、LTO 对照|
|虚分派|对象布局、虚表、可能的间接调用|`sizeof`、map、反汇编|
|局部静态动态初始化|守卫存储、首调同步和构造成本|`__cxa_guard_*`、首次调用测量|
|异常|展开数据、运行库、失败路径时延|展开段、符号、异常构建差分|
|原子操作|屏障、重试或辅助调用|锁自由断言、反汇编、压力测试|

## 15. 学习效果自检

- [ ]  能区分 EC++、freestanding、MISRA C++ 和项目子集，并给每项项目规则指定验证方式。
- [ ]  能从复位入口追踪 `.data`、`.bss` 和构造数组，确定外设与任务初始化顺序。
- [ ]  能在反汇编中识别内联、直接调用、间接调用、原子屏障和辅助函数。
- [ ]  能解释 SPSC 的两组 release/acquire 配对，验证满、空和索引回绕边界。
- [ ]  能用输入速率、突发和消费者停顿计算容量，并定义可测的溢出处置。
- [ ]  能提交 ELF 和 map 的差分、板测时延分布、测量条件及编码规则偏离记录。

## 16. 实践与进阶路径

1. **构建与产物差分**。实现直接调用、模板、函数表、虚接口四版同一驱动入口。分别以 `-Os`、`-O2` 和 LTO 构建，记录节大小、符号和实际调用指令。提交按同一链接布局计算的 Flash、RAM 差值。
2. **并发与容量验收**。部署第 10 节框架，验证空、满、回绕、消费者停顿和溢出后的故障交接。宿主可用双线程验证数据顺序。目标板覆盖 ISR 优先级、原子指令和 RTOS 调度行为。
3. **实时时延验收**。同一固件分别测隔离条件、正常抢占和 DMA 负载下的延迟。记录 ISR 正文和端到端响应，检查最慢样本对应的运行条件。按最坏输入速率证明队列能持续排空。
4. **形成项目标准**。将规则写成“**特性、允许上下文、验证方法、例外条件**”四项，把编译选项、符号审计、内存预算和板测阈值接入发布流程。
5. **进阶方向**。进一步阅读 **Arm C++ ABI、链接脚本与启动代码、原子操作的目标指令映射、RTOS 最坏响应时间分析**，把编码规则延伸到最终系统的时序和故障证据。