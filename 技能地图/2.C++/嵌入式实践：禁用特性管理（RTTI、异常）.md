
## 1. 学习目标

|层级|能力产出|
|---|---|
|理解|区分 **RTTI、虚分派、C++ 异常、栈展开信息和处理器异常**，解释各机制对编译器、ABI 与运行库的要求。|
|掌握|用目标级编译选项、编译期检查和最终 ELF 审计管理禁用策略。用显式返回值、RAII 和类型安全分派替代相关用法。|
|精通|从源码追踪到符号、重定位、`.ARM.exidx` 和机器指令，判定残留依赖的来源，并分析失败路径的时延和资源状态。|
|能够设计|为硬实时固件与遗留 C++ 库设计集成边界，定义错误映射、资源收敛、库准入和发布验收规则。|

## 2. 前置要求

- **知识要求**：熟悉 C++17 对象模型、虚函数、继承、RAII、`noexcept`、C ABI，以及 Cortex-M 启动和异常入口。
- **技能要求**：能配置 CMake 或同等构建系统，读取链接 map、ELF 符号与反汇编，使用目标板计时，并对 HAL 或第三方库做故障注入。

## 3. 技术概述

**禁用特性管理的基本单位是构建目标和调用边界**。一个翻译单元通过 `-fno-rtti -fno-exceptions` 编译，只能证明这些选项作用于该翻译单元。预编译库、启动对象和链接器选入的运行库成员仍需单独审计。

|机制|用途|对工程策略的影响|
|---|---|---|
|**RTTI**|为 `typeid` 及需要运行时类型判定的 `dynamic_cast` 提供信息|可保留虚接口，将具体类型分派移到显式标签、封闭类型集合或启动绑定|
|**虚分派**|通过接口调用对象当前实现|禁用 RTTI 后仍可使用。需核对虚表、对象生命周期和间接调用成本|
|**C++ 异常**|按类型匹配处理器，按 ABI 展开栈并执行析构清理|禁用后用状态值传递可恢复错误，正常控制流继续使用 RAII|
|**栈展开信息**|描述如何恢复调用者状态，供异常传播或其他栈遍历用途使用|根据目标 ABI 及诊断需求独立管理。Arm ELF 可包含 `.ARM.exidx`|
|**处理器异常**|由内核处理 IRQ、Fault、SVC 等事件|由向量表、内核状态和 RTOS 端口管理，编译选项不改变其机制|

本课采用 **C++17、Cortex-M4、Arm GNU 工具链**。控制固件默认禁用 RTTI 和 C++ 异常。遗留库兼容边界作为可审批方案，按完整调用链评估。

## 4. 核心特性横向对比

|方案|类型识别与分派|错误传播|主要产物与成本|适用场景|
|---|---|---|---|---|
|RTTI 与异常均启用|`typeid`、运行时 `dynamic_cast`、虚接口|`throw` / `catch`|类型描述、展开数据、运行库及抛出路径成本|宿主工具、明确依赖这些语义的模块|
|禁用 RTTI，启用异常|虚接口、显式分派|`throw` / `catch`|异常类型匹配仍可能使用类型信息|需要兼容抛异常的依赖，同时限制显式 RTTI 用法|
|禁用异常，启用 RTTI|RTTI、虚接口|状态值、结果对象|RTTI 数据保留。需审计可能触发标准库失败路径的调用|保留动态类型查询的既有模块|
|两者均禁用|直接调用、虚接口、函数表、`std::variant`|状态值、RAII、显式故障处理|成本由实际分派、错误分支及链接结果决定|MCU 控制环、ISR 调用链、固定容量固件|
|核心禁用，适配器局部启用异常|C ABI 或明确的封闭接口|适配器捕获并映射状态|最终镜像仍可能包含异常运行时，需预算及审批|无法重编的遗留库，且调用链可以封闭|

## 5. 底层原理与功能特性深度解析

### 5.1 RTTI 与虚分派在目标代码中的关系

使用 Arm GNU 工具链时，可从虚调用、虚表和类型相关符号分别追踪。虚调用通常从对象取虚表指针，再从槽位取目标地址。编译器确认具体类型后，可以将该调用去虚化。需要运行时检查的向下转换或交叉转换，可能进入 `__dynamic_cast`，根据继承关系进行检查和指针调整。多继承场景下，正确的目标子对象地址可能与原始指针不同。

GCC 在 `-fno-rtti` 下仍允许部分无须运行时类型描述的 `dynamic_cast`，例如向无歧义基类的转换和转换到 `void*`。因此，如果项目编码规范要求源码全面禁用 `dynamic_cast`，还需增加静态分析规则。采用不同 RTTI 设置的翻译单元也应避免共享需跨模块解析的多态继承层次。[GCC C++ 方言选项](https://gcc.gnu.org/onlinedocs/gcc/C_002b_002b-Dialect-Options.html)

驱动能力可以直接作为接口输入。以下例子适用于两个板型实现同一寄存器读协议：

```
#include <cstdint>

enum class ReadStatus : std::uint8_t { ok, timeout, io_fault };

class RegisterReader {
public:
    virtual ReadStatus read(std::uint8_t reg,
                            std::uint16_t& value) noexcept = 0;

protected:
    ~RegisterReader() = default;  // 生命周期由具体驱动的所有者管理。
};

[[nodiscard]] ReadStatus read_device_id(RegisterReader& reader,
                                        std::uint16_t& id) noexcept {
    std::uint16_t candidate{};
    const auto status = reader.read(0x02U, candidate);
    if (status == ReadStatus::ok) {
        id = candidate;
    }
    return status;
}
```

两个驱动可以使用不同的寄存器访问实现。调用方只依赖读能力，并获得**成功才更新输出**的明确契约。

### 5.2 用封闭类型集合替代运行时向下转换

消息类型在构建时已知时，可用 `std::variant` 将标签与对象存储绑定。对可能来自不同分支的数据，`std::get_if` 提供可检查的失败路径。

```
#include <cstdint>
#include <variant>

struct Sample {
    std::uint16_t raw;
};

struct Fault {
    std::uint16_t code;
};

using InputEvent = std::variant<Sample, Fault>;

[[nodiscard]] bool try_read_sample(const InputEvent& event,
                                   std::uint16_t& sample) noexcept {
    const auto* value = std::get_if<Sample>(&event);
    if (value == nullptr) {
        return false;
    }
    sample = value->raw;
    return true;
}
```

`variant` 的存储要容纳最大的候选类型及其对齐要求，具体布局由标准库实现决定。本例候选类型均为简单值类型。扩展为复杂类型后，应检查构造、移动和赋值的失败语义，以及 `valueless_by_exception` 对访问路径的影响。对开放式驱动扩展，优先考虑稳定虚接口或启动阶段绑定的函数表。

### 5.3 异常传播与 `noexcept` 的边界

在采用 **Arm EHABI** 的构建中，抛出路径通常涉及异常对象处理、处理器搜索、栈帧展开和清理。可见证据可能包括 `__cxa_throw`、`__cxa_begin_catch`、展开人格例程，以及 `.ARM.exidx` 和 `.ARM.extab`。搜索和清理成本受栈深度、帧信息和析构函数影响。

`noexcept` 声明函数允许的异常行为。启用异常时，异常逃出 `noexcept` 函数会触发 `std::terminate`。在异常禁用的调用链中，应在抛异常一侧完成捕获和错误映射，禁止展开穿过该调用链。[Arm EHABI](https://github.com/ARM-software/abi-aa/tree/main/ehabi32) · [GCC 代码生成选项](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html)

下面用返回值传递诊断信息。乘加在扩宽后执行，覆盖输入类型的完整取值域。

```
#include <cstdint>
#include <limits>

enum class ConvertStatus : std::uint8_t { ok, out_of_range };

struct ConvertResult {
    ConvertStatus status;
    std::int32_t value;  // 仅在 status == ok 时有效。
};

[[nodiscard]] ConvertResult convert_sample(std::int32_t raw,
                                           std::int32_t gain,
                                           std::int32_t offset) noexcept {
    const auto value = static_cast<std::int64_t>(raw) * gain + offset;
    if (value < std::numeric_limits<std::int32_t>::min() ||
        value > std::numeric_limits<std::int32_t>::max()) {
        return {ConvertStatus::out_of_range, 0};
    }
    return {ConvertStatus::ok, static_cast<std::int32_t>(value)};
}
```

异常关闭后，局部对象在 `return`、`break` 和正常离开作用域时仍会析构。应保留 RAII 清理，并显式返回等待超时、校验失败、容量不足等可恢复错误。

### 5.4 构建目标与产物策略

```
add_library(fw_cpp_policy INTERFACE)
target_compile_features(fw_cpp_policy INTERFACE cxx_std_17)

target_compile_options(fw_cpp_policy INTERFACE
    $<$<COMPILE_LANG_AND_ID:CXX,GNU,Clang>:-fno-rtti>
    $<$<COMPILE_LANG_AND_ID:CXX,GNU,Clang>:-fno-exceptions>
)

target_link_libraries(control_core PRIVATE fw_cpp_policy)
target_link_libraries(board_drivers PRIVATE fw_cpp_policy)
target_link_libraries(firmware PRIVATE fw_cpp_policy)
```

`cxx_std_17` 请求**至少 C++17**。如果产品只批准 C++17，再为相关目标固定 `CXX_STANDARD 17`、`CXX_STANDARD_REQUIRED YES` 和 `CXX_EXTENSIONS OFF`，并核对实际编译命令。上面的选项覆盖列出的源码目标。已经编译好的归档成员仍需检查。

可将下列检查放入核心目标的内部策略头，覆盖采用 GCC、Clang 的 C++ 翻译单元：

```
#if defined(__cpp_exceptions) || defined(__EXCEPTIONS)
#error "Firmware core requires C++ exceptions to be disabled"
#endif

#if defined(__cpp_rtti) || defined(__GXX_RTTI)
#error "Firmware core requires RTTI to be disabled"
#endif
```

**展开数据采用独立政策。** 产品若使用故障回溯，先用实际 HardFault 记录验证诊断链，再评估 `-fno-unwind-tables` 和 `-fno-asynchronous-unwind-tables`。预编译库、启动代码及链接器生成的记录仍要通过最终 ELF 核对。

## 6. 性能量化分析

以下以 **Cortex-M4、80 MHz、32 位 Arm ABI、Thumb-2** 为计算基线。当前没有目标板和构建产物，表中给出 **ABI 固定尺寸、计算示例和验收阈值**。板上周期、Flash 差值和栈峰值需按产品配置采集。

|项目|量化结果|约束与验证|
|---|---|---|
|核心时钟换算|**12.5 ns/周期**|运行时核对时钟树|
|20 kHz 控制周期|**50 µs = 4,000 周期**|控制路径、抢占和入口开销共享总预算|
|若给错误判定与记录分配 2 µs|**160 周期**|独立测错误分支，覆盖日志队列已满等情况|
|`.ARM.exidx` 索引项|**每项 8 B**|以最终 ELF 中的项数核算。若有 128 项，段内容为 **1,024 B**|
|示例 `ConvertResult`|若 32 位成员按 4 B 对齐，常见布局为 **8 B**|用 `sizeof`、`alignof` 和反汇编确认。返回体积与返回指令成本分别核算|
|运行时类型转换或异常抛出|**无通用周期常量**|分开测转换成功、失败、不同继承结构，以及不同展开深度和析构负载|

同一功能建议做 **四组构建差分**。分别启用或禁用 RTTI、启用或禁用异常，同时保持编译器、优化、LTO、链接脚本及依赖版本一致。对依赖 RTTI 或抛出的功能，使用语义等价的替代实现，并注明这部分差值包含方案变化。

```
Flash 差值 = 候选镜像 Flash 加载字节数 − 基线镜像 Flash 加载字节数
执行时间 = 周期数 ÷ 核心频率
栈预算 = 调用链峰值 + 栈上异常帧及嵌套开销 + 平台规定余量
```

- **Flash** 按加载地址统计，包含 `.data` 的初始镜像、相关展开段及布局影响。用 map 追踪哪些归档成员被拉入。
- **时间** 分别测成功、失败和恢复路径。DWT 测正文，GPIO 或硬件定时器测端到端。记录最大观测值及对应负载，实时上界另结合抢占与执行路径分析。
- **优化收益** 以差分确认。例如，若两个最终 ELF 的 `.ARM.exidx` 分别有 128 项和 96 项，该段差值为 **256 B**。整镜像收益还取决于 `.ARM.extab`、运行库和布局变化。
- **优先检查的瓶颈** 是失败路径中的日志、锁等待、外设复位和重试。它们可能占据主要时延，应各自设定上界。

## 7. 应用场景选型指南

```
入口  新增模块、语言特性或第三方库
├─ 从 ISR 或硬实时任务调用
│  ├─ 类型在编译期已知 → 直接调用或静态分派
│  ├─ 运行期选择实现 → 启动时绑定函数表或虚接口
│  └─ 操作可失败 → 固定大小状态值，限定失败路径和资源清理
├─ 输入属于有限种消息类型
│  └─ 使用显式标签或 variant，验证未知类型和错误访问
├─ 依赖会抛异常
│  ├─ 可重编 → 选择状态返回配置，重审库内部失败路径
│  ├─ 可封闭调用链 → 在异常启用侧增设捕获边界，审批运行时成本
│  └─ 可能经过核心或回调再抛出 → 调整调用关系或更换依赖
└─ 需要故障回溯
   └─ 单独制定展开数据政策，并以目标板故障注入验证
```

|场景需求|方案|理由|
|---|---|---|
|ISR 解析固定设备事件|`std::variant` 的受检访问或经过验证的显式标签|标签校验和失败行为可测|
|一套上层代码支持多个板型|启动时绑定能力接口|把板型选择移出热路径|
|任务中读取可能损坏的配置|状态码和输出暂存，成功后发布|失败时旧配置保持有效|
|维护工具接入会抛异常的厂商库|在适配器捕获，返回稳定 ABI 状态|可统一处理库特有异常，并限定传播范围|

## 8. 工程最佳实践

|决策项|ISR / 硬实时任务|普通任务|遗留兼容目标|
|---|---|---|---|
|错误传播|固定大小状态值，限定重试和记录成本|状态值、错误细分、显式恢复|捕获库异常并转换为边界状态|
|类型选择|静态分派或经测量的间接分派|虚接口、函数表、封闭类型集合|RTTI 按局部配置及 ABI 约束审批|
|对象及内存跨边界|明确借用期与上下文|指定申请和归还方|优先传缓冲区、标量、状态值|
|验收证据|调用链、反汇编、最大时延和栈量|状态传播与故障注入|库版本、边界调用图、异常测试和 ELF 差值|

构建与发布采用三层门禁：

1. **编译层**。检查核心目标实际编译命令，并加入负向编译用例，验证 `throw` 和依赖 RTTI 的向下转换会被拒绝。源码若全面禁用 `dynamic_cast`，用静态分析覆盖 GCC 仍接受的转换形式。
2. **链接层**。结合 map、符号、展开表和反汇编识别实际引用来源。LTO 或剥离符号会改变可见结果，发布时保留同一次链接产生的未剥离 ELF。
3. **运行层**。按错误类别注入失败，验证返回码、输出是否修改、资源是否释放、系统状态是否可重试，并记录时延和栈峰值。

```
arm-none-eabi-nm -C --defined-only firmware.elf
arm-none-eabi-readelf -SW firmware.elf
arm-none-eabi-readelf -u firmware.elf
arm-none-eabi-objdump -d -C firmware.elf
```

审计时重点追踪 **`__cxa_throw`、`__cxa_begin_catch`、`__dynamic_cast`、`_Unwind_*`** 及类型描述。`__cxa_guard_*` 常用于局部静态初始化，`__cxa_pure_virtual` 用于纯虚调用故障路径，应按各自语义审核。`.ARM.exidx` 的存在本身不足以判定 C++ 抛出路径已进入固件。

## 9. 常见错误与避坑指南

### 9.1 用 `static_cast` 替换未验证的向下转换

```
// 错误。Backend& 可以引用不同实现。
void reset_bad(Backend& backend) noexcept {
    static_cast<SpiBackend&>(backend).reset_bus();
}

// 正确。由启动层传入明确的 SPI 能力。
void reset_spi(SpiBackend& backend) noexcept {
    backend.reset_bus();
}
```

**根因**是调用方缺少具体类型保证。**风险**是未定义行为，多继承时还可能访问错误的子对象地址。需要支持多个复位实现时，将复位定义为共同能力，并在接口中约定返回状态。

### 9.2 用 `noexcept` 包装可能抛出的库

```
// 错误。若解析器抛出异常，会触发终止。
bool parse_bad(const char* text) noexcept {
    return vendor_parse(text);
}

// 正确。在单独启用异常的适配器中完成捕获。
bool parse_in_adapter(const char* text) noexcept {
    if (text == nullptr) {
        return false;
    }
    try {
        return vendor_parse(text);
    } catch (...) {
        return false;
    }
}
```

**根因**是函数声明没有提供错误映射。**风险**是损坏输入触发终止策略，导致维护任务或整机失效。简例将错误合并为 `false`。量产边界应区分可识别的输入错误、资源不足和未知库故障。

### 9.3 禁用异常后继续调用隐式失败接口

```
// 错误。事件持有 Fault 时，get<Sample> 进入库的失败路径。
auto sample = std::get<Sample>(event).raw;

// 正确。探测当前类型并显式返回。
const auto* sample_value = std::get_if<Sample>(&event);
if (sample_value == nullptr) {
    return Status::unexpected_event;
}
use_sample(sample_value->raw);
```

**根因**是库 API 的错误语义没有随项目策略调整。**风险**是异常构建中原本可捕获的错误，在当前工具链配置下进入终止路径。`optional::value()`、容器 `at()` 和可能分配的操作也须逐项检查。

### 9.4 改用错误码后漏掉提前返回清理

```
// 错误。配置失败时遗留锁。
if (!bus.try_lock()) {
    return Status::busy;
}
if (!bus.configure()) {
    return Status::io_fault;
}
bus.unlock();

// 正确。锁所有权绑定到作用域。
BusLock lock{bus};
if (!lock.owns_lock()) {
    return Status::busy;
}
if (!bus.configure()) {
    return Status::io_fault;
}
return Status::ok;
```

**根因**是新增返回路径绕过了手工释放点。**风险**包括后续任务永久等待或总线恢复失败。`BusLock` 应禁止复制，并只在成功获取后解锁。锁持有时间仍需按 RTOS 调度和优先级继承语义验收。

## 10. 多机制组合使用方案

下面组合 **禁用异常的核心、启用异常的适配器、稳定 C ABI、状态映射和成功后发布**。示例假设厂商解码器同步返回值，对输入只做本次调用内的借用，也不会回调核心。适配器由维护任务调用。

```
// decode_api.h  供 C 与 C++ 共用。
#ifndef DECODE_API_H
#define DECODE_API_H

#include <stddef.h>
#include <stdint.h>

#ifdef __cplusplus
extern "C" {
#define DECODE_NOEXCEPT noexcept
#else
#define DECODE_NOEXCEPT
#endif

enum {
    DECODE_OK = 0,
    DECODE_INVALID = 1,
    DECODE_NO_MEMORY = 2,
    DECODE_LIBRARY_FAULT = 3
};

int32_t decode_rate(const uint8_t* data, size_t size,
                    uint32_t* rate) DECODE_NOEXCEPT;

#ifdef __cplusplus
}
#endif

#undef DECODE_NOEXCEPT
#endif
```

```
// decode_adapter.cpp  此目标启用异常。
#include "decode_api.h"
#include "vendor_decoder.hpp"
#include <new>

extern "C" int32_t decode_rate(const uint8_t* data, size_t size,
                               uint32_t* rate) noexcept {
    if (data == nullptr || size == 0U || rate == nullptr) {
        return DECODE_INVALID;
    }

    try {
        const auto candidate = vendor::decode_rate(data, size);
        if (candidate < 1U || candidate > 20000U) {
            return DECODE_INVALID;
        }
        *rate = candidate;  // 厂商接口返回 uint32_t。
        return DECODE_OK;
    } catch (const vendor::InvalidPacket&) {
        return DECODE_INVALID;
    } catch (const std::bad_alloc&) {
        return DECODE_NO_MEMORY;
    } catch (...) {
        return DECODE_LIBRARY_FAULT;
    }
}
```

```
// config_job.cpp  此目标禁用异常和 RTTI。
#include "decode_api.h"

struct SamplingConfig {
    uint32_t sample_rate_hz;
};

[[nodiscard]] int32_t update_sampling_config(const uint8_t* data,
                                             size_t size,
                                             SamplingConfig& config) noexcept {
    uint32_t candidate{};
    const int32_t status = decode_rate(data, size, &candidate);
    if (status == DECODE_OK) {
        config.sample_rate_hz = candidate;
    }
    return status;
}
```

工程上要验证三项边界条件：

- **配置发布**。示例中的 `config` 由维护任务独占。如控制任务同时读取，应经受保护的快照或消息移交发布。
- **资源与异常**。厂商库的对象销毁、分配和释放留在适配器侧。异常处理测试应覆盖厂商可恢复错误和未知故障。对整个 MCU 镜像禁止动态分配的产品，还要验证异常对象及库内部存储来源。审批不了这些依赖时，改用状态返回版本或将解码移出该镜像。
- **调用方向**。异常捕获留在启用异常的一侧。若厂商库借回调进入核心，须单独审核回调生命周期、执行上下文，以及任何可能的异常传播路径。

## 11. 工业级实际案例分析

以下为两类常见工业场景的工程建模。频率和预算是课程验收示例。

### 11.1 变频器采样驱动

**需求**。控制循环以 **20 kHz** 运行，同一固件支持板载 ADC 和隔离采样模块。读取失败时进入设计规定的输出处理状态。

**架构**。启动层识别板型并绑定读能力，之后才使能控制中断。控制 ISR 消费状态码，固定成本地锁存故障，延后诊断记录。下例依赖 BSP 按控制设计实现故障输出。

```
void run_control_step(ControlInput& input, PwmOutput& pwm) noexcept {
    Sample sample{};
    if (input.read_latest(sample) != SampleStatus::ok) {
        pwm.apply_input_fault_state();
        latch_input_fault_from_isr();
        return;
    }

    pwm.write_shadow(compute_duty(sample));
}
```

**验收**。注入旧样本、读失败和诊断通道满。分别测正常更新和故障输出生效延迟。以 80 MHz 为例，若故障分支正文预算为 **2 µs**，则正文上限为 **160 周期**，另从总周期预算核算异常入口与抢占。

### 11.2 工业网关的配置导入

**需求**。导入旧版工程文件，支持会抛异常的厂商解析库。导入失败时保留当前运行配置，并提供可诊断状态。

**架构**。维护任务读取输入，通过第 10 节适配器生成候选配置。结构、范围及跨字段约束全部通过后才发布。运行任务只消费经过发布的值。

```
[[nodiscard]] ImportStatus import_profile(InputView input,
                                         ConfigStore& store) noexcept {
    Profile candidate{};
    if (const auto status = decode_profile(input, candidate);
        status != ImportStatus::ok) {
        return status;
    }

    if (!validate_profile(candidate)) {
        return ImportStatus::invalid_profile;
    }
    return store.try_publish(candidate);
}
```

**验收**。覆盖截断文件、不支持版本、资源不足、未知厂商异常和发布队列满。每种失败都验证旧配置保持有效。若兼容库放在独立的宿主进程或网关侧，还可保持 MCU 发布镜像沿用核心禁用配置。

## 12. 高频问题深度答疑

1. **禁用 RTTI 后，为什么仍有 `_ZTV` 虚表符号？**  
    虚表仍服务于虚分派。审计应区分虚表、类型信息、类型名和 `__dynamic_cast` 等符号，并结合引用关系判断来源。
    
2. **禁用 RTTI 后，为什么仍可能看到类型描述？**  
    异常类型匹配可使用类型信息。预编译库也可能按其他选项构建。先确认符号所属目标及链接引用，再判断是否违反项目规则。
    
3. **`-fno-exceptions` 会影响 RAII 吗？**  
    正常退出作用域仍按语言规则析构。错误码返回路径可以继续依赖 RAII。若异常可能从库传播到该模块，应在进入禁用模块前处理。
    
4. **看到 `.ARM.exidx` 就应删除吗？**  
    先检查内容、来源和诊断用途。它可能包含 `cantunwind` 条目或由其他输入对象贡献。若产品依赖板上回溯，删减前后都应验证故障采集。
    
5. **异常关闭后，`new (std::nothrow)` 能保证所有失败都变成空指针吗？**  
    `std::nothrow` 处理所选分配函数的分配失败。对象构造、初始化和后续调用各有自己的失败语义，仍要审计。固定容量固件可用对象池和显式获取结果来控制容量与时延。
    
6. **异常的正常路径开销很低，硬实时系统还需要禁用吗？**  
    决策依据是完整预算。表驱动实现可以降低正常路径的显式检查成本，镜像仍可能增加展开数据，抛出路径也要承担搜索、清理和运行时依赖。若故障发生时同样有截止时间，应以最坏调用链和清理动作进行验收。
    

## 13. 课程核心总结

- **编译选项约束翻译单元，最终 ELF 反映集成结果。** 审计范围应包含启动对象、第三方归档和运行库。
- 对有限类型集合使用受检分派。对开放的驱动接口，采用启动绑定、函数表或虚接口，保留清晰的对象所有权。
- 可恢复错误用状态值表达。正常退出用 RAII 收敛资源，可能失败的提交和恢复动作提供显式返回值。
- **性能比较按路径进行**。已内联的直接调用可消除分派，未去虚化的虚调用需要间接寻址，运行时类型转换可能搜索继承关系。抛出路径还要计入处理器搜索、展开和析构。Flash、栈与板上时延分别验收。
- 带异常的遗留库接入点应在异常启用侧封闭，并以状态值、缓冲区或标量向核心传递结果。

## 14. 快速参考速查表

### 场景选型

|现有用法或需求|优先方案|验收重点|
|---|---|---|
|`dynamic_cast` 用于识别驱动能力|能力接口，启动时绑定|错误板型处理、实例寿命、实际调用指令|
|`typeid` 用于消息分类|标签、`variant`、稳定协议类型码|未知标签、版本兼容、非法输入|
|用 `throw` 传递设备错误|状态值与 RAII|失败输出状态、资源释放、重试上界|
|集成抛异常的第三方库|局部捕获适配器|调用链、内存来源、状态映射|
|保留 HardFault 回溯|独立管理展开信息|故障注入、回溯对照及 Flash 预算|

### 特性证据

|产物线索|优先核查|
|---|---|
|`__dynamic_cast`|需要运行时检查的转换及调用来源|
|`vtable for ...`|多态对象和虚分派|
|`typeinfo for ...`|RTTI、异常匹配及库来源|
|`__cxa_throw` / `_Unwind_*`|抛出入口、展开依赖和引用者|
|`.ARM.exidx` / `.ARM.extab`|记录类型、大小、回溯用途及归档贡献|
|`__cxa_guard_*`|局部静态初始化与首次调用上下文|

## 15. 学习效果自检

- [ ]  能解释禁用 RTTI 后虚调用仍可运行，以及哪些转换需要运行时检查。
- [ ]  能区分 `noexcept`、异常编译开关和异常捕获边界。
- [ ]  能识别 `std::get`、`optional::value()` 等接口的失败语义，并改成可检查路径。
- [ ]  能追踪 ELF 中类型描述、展开记录和异常符号所属的归档成员。
- [ ]  能证明错误码迁移后的提前返回会释放资源，并保持调用约定的输出状态。
- [ ]  能对遗留库适配器证明异常传播终止于边界，同时给出内存、时延和集成验收证据。

## 16. 实践与进阶路径

1. **翻译单元实验**。编写虚调用、运行时向下转换、`typeid`、局部静态对象和 `throw` 五个最小程序。使用四种配置编译，记录接受情况、符号和关键指令。加入负向编译验收。
2. **镜像差分实验**。将一个 RTTI 分派改为能力接口，将一个异常路径改为状态值与 RAII。固定发布构建条件，对比 **Flash 加载字节数、静态 RAM、任务栈和失败路径周期**，标注发生变化的归档成员。
3. **边界故障注入**。构造会抛出已知异常、`std::bad_alloc` 和未知异常的替身库，通过适配器验证状态映射。检查失败时输出保持、资源归还和下一次调用可用性。
4. **进阶阅读**。沿 `throw`、运行时类型转换和虚调用分别追踪 **Arm EHABI、Arm C++ ABI、GCC 运行时和链接器垃圾回收**。结合目标板 HardFault 回溯实验，将符号与展开数据策略写入项目发布门禁。[Arm ABI 文档](https://github.com/ARM-software/abi-aa)