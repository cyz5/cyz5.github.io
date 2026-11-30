
## 1. 学习目标

|层级|能力产出|
|---|---|
|理解|区分 `constexpr` 函数、常量表达式上下文、优化器常量折叠和静态对象的常量初始化。|
|掌握|用 C++17 在编译期生成寄存器配置和查找表，并用 `static_assert` 拒绝越界、不整除和配置冲突。|
|精通|从翻译单元、ELF、链接 map 和反汇编追踪结果，判断计算是否留在运行期，查表数据是否消耗 Flash、RAM 或启动时间。|
|能够设计|为多板型固件建立“**纯计算 → 编译期校验 → 启动检查 → 硬件应用**”的配置链，并量化编译时间、镜像体积和目标板时延。|

## 2. 前置要求

- **知识要求** 熟悉 C++17 对象初始化、模板、整型提升、整数溢出和 `volatile`。理解 Cortex-M 时钟树、定时器计数与 ELF 加载地址。
- **技能要求** 能用 `static_assert` 编写正向和负向用例，能读链接 map 与 Thumb 反汇编，能用 DWT 或 GPIO 测量时延，能根据芯片手册核对定时器寄存器的编码和装载顺序。

## 3. 技术概述

**`constexpr` 函数可以同时服务于编译期计算和运行期输入。调用位置决定语言是否要求常量求值。**

```
#include <cstdint>

constexpr std::uint32_t bits_to_bytes(std::uint32_t bits) noexcept {
    // 避免 (bits + 7U) 在输入接近 UINT32_MAX 时回绕。
    return bits / 8U + (bits % 8U != 0U ? 1U : 0U);
}

constexpr auto kFrameBytes = bits_to_bytes(129U);
static_assert(kFrameBytes == 17U);

std::uint32_t frame_bytes_from_header(std::uint32_t bits) noexcept {
    return bits_to_bytes(bits);
}
```

`kFrameBytes` 的初始化必须满足常量表达式要求。`frame_bytes_from_header()` 可以处理只能在运行期取得的输入。普通变量初始化中的 `auto n = bits_to_bytes(129U);` 也可能生成常量，但是否折叠由编译器决定。

嵌入式项目常用三种方式：

- **常量求值** 用循环、分支和定长容器生成时序参数、位掩码及查找表。
- **编译期校验与选择** 用 `static_assert` 验证板型参数，用 `if constexpr` 选择模板实现。
- **静态数据初始化** 将计算结果写入镜像，省去相应的运行期构造计算。数据实际放在 Flash 还是 RAM，取决于对象和链接布局。

本课沿用 **C++17、无异常、无 RTTI、固定容量存储**。C++20 的 `consteval` 和 `constinit` 作为升级选项对照。

## 4. 核心特性横向对比

|机制|对求值的要求|运行期输入|典型用法|
|---|---|---|---|
|`const` 对象|变量禁止通过该类型修改。能否用作常量表达式取决于类型和初始化等条件|支持|保存驱动返回值或启动时取得的时钟频率|
|`constexpr` 对象|初始化必须满足常量表达式要求|初始化时不接受纯运行期值|查找表、定长缓冲区容量、寄存器配置|
|`constexpr` 函数|在要求常量表达式的上下文中执行常量求值|支持|编译期验证和运行期运算共用同一公式|
|`static_assert`|条件必须在编译期判定为真|不适用|验证整数范围、时钟整除及协议参数|
|`if constexpr`|条件必须是常量表达式。模板中未选分支按规则丢弃|已选分支可处理运行期值|按外设能力选择实现|
|`consteval`，C++20|对立即函数的立即调用要求常量求值|不能用运行期值完成立即调用|强制板型配置工厂只在编译期使用|
|`constinit`，C++20|验证静态或线程存储期对象采用静态初始化|初始化后可按对象类型修改|审计可写全局状态的初始化方式|

## 5. 底层原理与功能特性深度解析

### 5.1 常量求值发生在语言语义阶段

编译器先判断初始化、模板参数或断言是否需要常量表达式，再沿实际执行路径求值。C++17 允许在 `constexpr` 函数里使用循环、修改本次求值中创建的局部对象，以及调用受支持的 `constexpr` 库接口。若实际路径执行了不允许的操作，例如 `volatile` 寄存器读取或有符号整数溢出，要求常量表达式的上下文将拒绝该结果。普通运行期调用仍需自行处理输入范围和未定义行为。

以下检查把协议字段掩码的边界条件集中在一个实现中，并保留具体的编译错误信息。

```
#include <cstdint>

template <unsigned Shift, unsigned Width>
constexpr std::uint32_t field_mask() noexcept {
    static_assert(Shift < 32U, "Field shift must be below 32");
    static_assert(Width > 0U && Width <= 32U, "Invalid field width");

    if constexpr (Shift < 32U && Width > 0U && Width <= 32U) {
        static_assert(Width <= 32U - Shift, "Field exceeds register width");

        if constexpr (Width <= 32U - Shift) {
            // 用 64 位中间值覆盖 Width == 32 的完整字段。
            const auto ones = (std::uint64_t{1} << Width) - 1U;
            return static_cast<std::uint32_t>(ones << Shift);
        }
    }

    return 0U;  // 非法实例由上述断言拒绝。
}

static_assert(field_mask<8U, 4U>() == 0x00000F00U);
static_assert(field_mask<0U, 32U>() == 0xFFFFFFFFU);
```

在模板中，`if constexpr` 可避免实例化未选中的依赖代码。分支仍需满足基本语法要求。寄存器访问可以放在已选中的分支内，读取动作依然在运行期执行。

### 5.2 `constexpr` 与优化器折叠产生不同的验收证据

```
#include <cstdint>

constexpr std::uint32_t encode_prescaler(std::uint32_t divider) noexcept {
    // 调用方先验证 divider >= 1。
    return divider - 1U;
}

constexpr auto kPrescalerRegister = encode_prescaler(8U);
static_assert(kPrescalerRegister == 7U);

extern "C" std::uint32_t get_fixed_prescaler() noexcept {
    return kPrescalerRegister;
}

extern "C" std::uint32_t encode_divider_at_runtime(
    std::uint32_t divider) noexcept {
    return divider == 0U ? 0U : encode_prescaler(divider);
}
```

该探针用于观察机器码。固定入口只需返回已确定的值，反汇编可能显示立即数或常量装载。运行期入口须保留针对实参的逻辑，除非调用点经内联或 LTO 后提供了可传播的常量。在正式驱动里，编码结果 `0` 同时代表合法的分频值 `1`，因此无效输入应使用单独的状态返回。

### 5.3 对象实体、链接与启动成本

```
// protocol_constants.hpp
#pragma once

#include <array>
#include <cstdint>

inline constexpr std::array<std::uint16_t, 4U> kRetryDelayMs{
    5U, 10U, 20U, 40U
};
```

C++17 的 `inline constexpr` 允许头文件中的一致定义在多个翻译单元中使用。对这里具有外部链接的变量，取地址时各翻译单元看到同一个对象。若去掉 `inline`，普通命名空间作用域的 `constexpr` 常量通常具有内部链接。如果多个翻译单元各自保留实体，镜像里可能存在多份数据。

产物审计按三个问题进行：

1. **有没有数据实体？** 固定索引读取可能直接折叠成常量。运行期索引、地址逃逸或跨接口传址通常需要保留实体。
2. **实体放在哪里？** 查 map、节及加载段，核对 Flash 加载地址和运行地址。若链接脚本将其搬到 RAM，计入 Flash 初值、RAM 空间和启动复制时间。
3. **有没有初始化代码？** 比较目标构建中的构造入口与复位流程。一个对象采用常量初始化时，仍可能因布局需要在启动期间做镜像搬运。

## 6. 性能量化分析

量化示例选用 **Cortex-M4、80 MHz、Thumb-2、Arm GNU 工具链**。以下数值来自表尺寸、计数公式和示例预算。实际 Flash、周期、栈与构建耗时需要通过目标构建和板测取得。

|项目|计算值或验收示例|验证方法|
|---|---|---|
|核心时钟|**12.5 ns/周期**|核对实际核心时钟|
|20 kHz 定时事件|核心为 80 MHz 时，每周期对应 **4,000 个核心周期**|示波器核对输出周期，DWT 测 ISR 正文|
|CRC-16 字节表|`256 × 2 B =` **512 B** 有效表数据|查对象尺寸、最终 map 和链接填充|
|CRC-16 半字节表|`16 × 2 B =` **32 B**。比字节表少 **480 B** 有效数据|同布局构建，对比 Flash 加载范围|
|每处理 128 B|逐位法执行 **1,024 次位迭代**，半字节表查 **256 次**，字节表查 **128 次**|确认循环是否展开，并测周期/字节|
|字节表生成工作量|**256 × 8 = 2,048 次**源码级位迭代|对比干净构建、增量构建和编译器时间报告|
|CRC 任务预算示例|128 B、预算 **4 µs** 时，正文上限为 **320 周期**，即平均 **2.5 周期/字节**，含循环和调用成本|测完整调用。如果无法满足，调整预算或评估硬件 CRC|

测量时固定编译器版本、优化级别、LTO、存储放置及输入长度。使用 DWT 时先确认 `CYCCNT` 可用，再测空夹具开销。报告短帧与长帧、隔离运行与 Flash 等待状态或 DMA 竞争下的观测值。用运行期输入并消费输出，防止测试过程被优化成固定结果。

```
耗时（µs） = 周期数 × 1,000,000 ÷ 核心频率（Hz）
每字节成本 = CRC 调用周期数 ÷ 输入字节数
Flash 增量 = 候选镜像 Flash 加载字节数 − 基线镜像 Flash 加载字节数
```

字节表减少迭代次数，但增加表访问和镜像占用。Flash 访问成为瓶颈时，可以测量半字节表或 RAM 放置方案。RAM 放置要同时核算启动复制与运行内存。较大的编译期生成任务还受常量求值操作、循环和递归深度限制。对 GCC 可查 `-fconstexpr-ops-limit`、`-fconstexpr-loop-limit` 和 `-fconstexpr-depth`，先测开销和增长趋势，再决定调整限额或改用构建期生成。[GCC C++ 方言选项](https://gcc.gnu.org/onlinedocs/gcc/C_002b_002b-Dialect-Options.html)

## 7. 应用场景选型指南

```
输入在固件构建时已知
├─ 结果是一个标量或小型配置 → constexpr 对象 + static_assert
├─ 结果供运行期索引 → constexpr 表，检查 Flash、RAM 和访问时延
├─ 需要按板型选择不同实现 → 模板 + if constexpr
└─ 生成量大或与跨语言工具共享 → 构建期生成，固件编译期验证约束

输入只能在上电后获得
├─ 有有限组候选值 → 编译期生成候选，启动时检查并选择
└─ 输入连续变化 → 保留同一纯计算函数，运行期检查参数与结果
```

|场景需求|方案|理由|
|---|---|---|
|固定时钟下的 PWM 或采样频率|编译期生成寄存器值|可在构建时检查整除、寄存器位宽和减一编码|
|板型由拨码或 EEPROM 决定|编译期验证候选，启动时选择|固定错误配置提前暴露，实际板型仍由硬件决定|
|协议 CRC 使用固定参数|编译期表生成与已知向量断言|同一实现可用于静态向量测试和接收数据计算|
|定时器时钟受低功耗模式动态切换影响|切换时重新计算，或选择已验证的配置集合|应用配置前可确认当前实际时钟|

## 8. 工程最佳实践

|决策维度|优先方案|验收证据|
|---|---|---|
|寄存器配置错误必须拦截在构建阶段|模板参数和针对字段的 `static_assert`|非法位宽、不可整除及零输入的负向编译用例|
|同一算法要接受静态和动态输入|纯 `constexpr` 函数返回状态与结果|编译期断言和运行期边界用例|
|查表数据跨多个翻译单元|小表使用 `inline constexpr`，较重的生成任务考虑集中到一个 `.cpp`|最终镜像实体数量、编译时间和增量构建影响|
|配置依赖时钟树、熔丝或板型|静态计算加启动时核验|错板、时钟不匹配和应用失败的故障注入|
|寄存器具备预装载、写一清零或同步等待语义|由 BSP 实现运行期应用顺序|手册约束、寄存器回读和示波器结果|

编码规范应明确**单位、有效范围、中间值位宽、舍入方式和失败时输出状态**。频率和时间转换优先用能证明边界的整数比例或定点算法。若使用浮点 `constexpr` 生成阈值，要锁定编译目标与浮点相关选项，并验证最终量化值和容差。编译期验收覆盖数学约束，目标板验收覆盖时序和外设状态。

## 9. 常见错误与避坑指南

### 9.1 在函数参数上直接写 `static_assert`

```
// 错误，在 C++17 中即使调用方传入字面量也无法成立。
constexpr unsigned encode_bad(unsigned divider) {
    static_assert(divider > 0U, "Invalid divider");
    return divider - 1U;
}

// 正确，将固定配置提升为模板参数，并验证寄存器范围。
template <unsigned Divider>
constexpr unsigned encode_divider() noexcept {
    static_assert(Divider >= 1U && Divider <= 65536U,
                  "Divider must fit the 16-bit prescaler encoding");
    return Divider - 1U;
}
```

**根因**是普通形参在定义处无法作为该断言的常量表达式。**风险**是构建失败，或为绕过失败而删掉约束。需要同时处理动态输入时，可让函数返回状态，再由编译期调用者对结果断言。

### 9.2 在窄类型里先乘后扩宽

```
// 错误，乘法可能已在 32 位无符号类型中回绕。
const auto ticks_bad =
    static_cast<std::uint64_t>(timer_hz * delay_us) / 1'000'000U;

// 正确，timer_hz 和 delay_us 的接口类型均为 std::uint32_t。
const auto ticks =
    static_cast<std::uint64_t>(timer_hz) * delay_us / 1'000'000U;
```

**根因**是类型转换发生在乘法之后。无符号回绕可以产生合法常量表达式，构建仍能成功。**风险**是固件使用错误的定时参数。扩宽后还需按需求验证舍入误差、最小计数值和寄存器上限。

### 9.3 试图在常量求值中读取寄存器

```
// 错误，假设 BSP 的这个函数读取 volatile 时钟寄存器。
constexpr auto kTimerHzBad = bsp_read_timer_clock_hz();

// 正确，构建配置与硬件实测值分别取得。
constexpr std::uint32_t kExpectedTimerHz = 80'000'000U;

[[nodiscard]] bool timer_clock_matches() noexcept {
    return bsp_read_timer_clock_hz() == kExpectedTimerHz;
}
```

**根因**是硬件状态只能从实际运行环境取得。**风险**是将板级假设写成常量后遗漏运行期核验，现场更换时钟或板型时产生频率偏差。启动检查应发生在时钟建立之后、输出开放之前。

### 9.4 头文件常量表在不同翻译单元各保留一份

```
// 错误示例。头文件被多个翻译单元包含且各自把表地址传给外部接口。
constexpr auto kDecodeTableBad = make_decode_table();

// 正确。C++17，头文件内定义保持一致。
inline constexpr auto kDecodeTable = make_decode_table();
```

**根因**是第一个变量通常具有内部链接。在确实需要对象地址时，各翻译单元可能保留独立实体。**风险**是镜像体积增加或对象地址比较得到非预期结果。采用 `inline constexpr` 后，用最终 map 检查实体和所在存储区。

## 10. 多机制组合使用方案

以下框架针对**向上计数、边沿对齐、16 位 PSC 和 ARR、周期由更新事件确定**的定时器。公式为 `f_update = f_timer / ((PSC + 1) × (ARR + 1))`。配置要求精确整除。代码组合纯计算、模板验收、启动时钟检查和显式故障状态。

```
#include <cstdint>

enum class TimerStatus : std::uint8_t {
    ok,
    invalid_parameter,
    frequency_not_exact,
    reload_out_of_range,
    clock_mismatch,
    apply_failed,
};

struct TimerConfig {
    std::uint16_t prescaler_register;
    std::uint16_t reload_register;
};

struct TimerPlan {
    TimerStatus status;
    TimerConfig config;
};

[[nodiscard]] constexpr TimerPlan make_timer_plan(
    std::uint32_t timer_hz,
    std::uint32_t update_hz,
    std::uint32_t prescaler_divider) noexcept {
    constexpr std::uint32_t kMaxCount = 65'536U;

    if (timer_hz == 0U || update_hz == 0U ||
        prescaler_divider == 0U || prescaler_divider > kMaxCount) {
        return {TimerStatus::invalid_parameter, {}};
    }

    // 分段验证整除，避免计算 update_hz * prescaler_divider。
    if (timer_hz % prescaler_divider != 0U) {
        return {TimerStatus::frequency_not_exact, {}};
    }

    const auto counter_hz = timer_hz / prescaler_divider;
    if (counter_hz % update_hz != 0U) {
        return {TimerStatus::frequency_not_exact, {}};
    }

    const auto counts = counter_hz / update_hz;
    if (counts == 0U || counts > kMaxCount) {
        return {TimerStatus::reload_out_of_range, {}};
    }

    return {
        TimerStatus::ok,
        {
            static_cast<std::uint16_t>(prescaler_divider - 1U),
            static_cast<std::uint16_t>(counts - 1U),
        }
    };
}

template <std::uint32_t TimerHz, std::uint32_t UpdateHz,
          std::uint32_t PrescalerDivider = 1U>
struct FixedTimer final {
    inline static constexpr auto plan =
        make_timer_plan(TimerHz, UpdateHz, PrescalerDivider);

    static_assert(plan.status != TimerStatus::invalid_parameter,
                  "Check timer frequency, update frequency and prescaler");
    static_assert(plan.status != TimerStatus::frequency_not_exact,
                  "Update frequency must divide the timer clock exactly");
    static_assert(plan.status != TimerStatus::reload_out_of_range,
                  "Timer counts must fit the 16-bit ARR encoding");

    template <class TimerPort>
    [[nodiscard]] static TimerStatus prepare(TimerPort& timer) noexcept {
        // BSP 契约：可重复调用，退出后计数、IRQ 和输出保持禁用。
        timer.disable();

        if (timer.clock_hz() != TimerHz) {
            return TimerStatus::clock_mismatch;
        }

        // BSP 按芯片手册写 PSC/ARR，必要时生成装载事件并清标志。
        // 接口保持输出禁用，失败由调用方返回故障。
        if (!timer.apply_stopped(plan.config)) {
            timer.disable();
            return TimerStatus::apply_failed;
        }

        return TimerStatus::ok;
    }
};

using SamplingTimer = FixedTimer<80'000'000U, 20'000U>;

static_assert(SamplingTimer::plan.config.prescaler_register == 0U);
static_assert(SamplingTimer::plan.config.reload_register == 3'999U);
static_assert(make_timer_plan(80'000'000U, 19'999U, 1U).status ==
              TimerStatus::frequency_not_exact);
static_assert(make_timer_plan(65'536U, 1U, 1U).config.reload_register ==
              65'535U);
static_assert(make_timer_plan(65'537U, 1U, 1U).status ==
              TimerStatus::reload_out_of_range);
```

`TimerPort` 在启动期独占调用。`clock_hz()` 应返回**定时器输入时钟**，并计入芯片系列的总线分频和定时器倍频规则。`prepare()` 成功后，由上层在 ADC、DMA 和中断都就绪时统一启用。中心对齐、重复计数器和外部时钟模式需要各自的周期模型。

## 11. 工业级实际案例分析

以下两个案例按常见工业设备拓扑建模，所列阈值用于课程验收。

### 11.1 变频器的固定采样触发

**需求** 同一控制板以 **20 kHz** 触发 ADC。板级定时器输入为 **80 MHz**，初始化失败时功率输出保持禁用。

**架构** 构建时生成 `PSC = 0` 和 `ARR = 3999`。启动期核验时钟并装载定时器，随后准备 ADC/DMA 触发链。系统自检通过后再启动触发，物理功率输出由上层使能条件控制。

```
[[nodiscard]] bool prepare_current_sampling(
    TimerPort& timer, AdcDma& adc_dma) noexcept {
    if (SamplingTimer::prepare(timer) != TimerStatus::ok) {
        return false;
    }

    if (!adc_dma.arm_timer_trigger()) {
        adc_dma.disarm();  // BSP 支持撤销部分初始化。
        timer.disable();
        return false;
    }

    return true;
}
```

**设计要点** 用示波器同时核对实际 **50 µs** 周期和第一个采样触发边沿。注入时钟误配、ADC/DMA 启动失败和定时器待处理中断，验证故障路径没有提前启动采样。若低功耗恢复会重配时钟，恢复路径也应重新核验。

### 11.2 工业串行 I/O 模块的 CRC-16 校验

**需求** 固定帧格式采用 **CRC-16/IBM-3740**，参数为 `poly=0x1021`、`init=0xFFFF`、输入与输出均不反射、`xorout=0x0000`。固件在接收任务中校验可变长度帧。

**架构** 编译期生成字节表。算法同时用于 `static_assert` 和接收任务。接口接收的数组引用确保存储容量可见，长度和帧尾字节序在协议层核验。

```
#include <array>
#include <cstddef>
#include <cstdint>

constexpr std::array<std::uint16_t, 256U> make_crc16_table() noexcept {
    std::array<std::uint16_t, 256U> table{};

    for (std::size_t i = 0U; i < table.size(); ++i) {
        auto value = static_cast<std::uint32_t>(i) << 8U;
        for (unsigned bit = 0U; bit < 8U; ++bit) {
            const auto feedback = (value & 0x8000U) != 0U ? 0x1021U : 0U;
            value = ((value << 1U) ^ feedback) & 0xFFFFU;
        }
        table[i] = static_cast<std::uint16_t>(value);
    }

    return table;
}

inline constexpr auto kCrc16Table = make_crc16_table();

constexpr std::uint16_t crc16_update(std::uint16_t crc,
                                     std::uint8_t byte) noexcept {
    const auto index = static_cast<std::size_t>((crc >> 8U) ^ byte);
    return static_cast<std::uint16_t>(
        (static_cast<std::uint32_t>(crc) << 8U) ^ kCrc16Table[index]);
}

template <std::size_t Capacity>
[[nodiscard]] constexpr bool try_crc16(
    const std::array<std::uint8_t, Capacity>& data,
    std::size_t length, std::uint16_t& result) noexcept {
    if (length > Capacity) {
        return false;  // 保持调用方原有结果。
    }

    std::uint16_t crc = 0xFFFFU;
    for (std::size_t i = 0U; i < length; ++i) {
        crc = crc16_update(crc, data[i]);
    }

    result = crc;
    return true;
}

constexpr bool crc16_known_answer() noexcept {
    constexpr std::array<std::uint8_t, 9U> ascii{
        0x31U, 0x32U, 0x33U, 0x34U, 0x35U,
        0x36U, 0x37U, 0x38U, 0x39U
    };

    std::uint16_t result{};
    return try_crc16(ascii, ascii.size(), result) && result == 0x29B1U;
}

static_assert(crc16_known_answer(), "CRC-16 check vector failed");
```

**设计要点** 线路字节序由协议规定，需要另测帧尾编码和截断帧。量产测试应包含空输入、最大帧、错误校验值，以及对照独立实现的多个已知向量。若硬件 CRC 仅支持部分参数组合，先确认多项式、初值、反射和输入单元的字节顺序，再比较端到端周期。

## 12. 高频问题深度答疑

1. **用了 `constexpr`，在 `-O0` 下也会完成编译期计算吗？**  
    `constexpr` 对象初始化和 `static_assert` 等位置仍须满足常量表达式要求。`-O0` 下，普通调用可能保留函数调用，常量对象也可能保留存储。用编译验收验证语言要求，用反汇编验证产物。
    
2. **编译期生成的表占 Flash 还是 RAM？**  
    运行期索引通常需要数据实体。常见链接布局会把只读表留在 Flash。若链接脚本将其加载后搬到 RAM，则两侧都有成本。要看最终 ELF 的加载地址、运行地址和启动复制逻辑。
    
3. **为什么约束整数溢出后仍要校验整除和舍入？**  
    整数除法可以合法地截掉余数。一个定时值可能完全符合 C++ 语义，同时超出设备频差要求。对要求精确整除的产品检查余数。允许近似时，定义舍入规则并按整数比例核算实际误差。
    
4. **可以把大查找表都放进头文件吗？**  
    `inline constexpr` 解决对象定义和链接问题，各翻译单元仍可能重复解析和求值。大型表应对比头文件、集中定义和构建期生成三种方案的干净及增量构建耗时。接口只有运行期索引需求时，源文件内的单一定义通常更容易管理。
    
5. **编译期浮点能保证与 MCU 运行期逐位一致吗？**  
    逐位一致需要针对目标、编译选项、运算路径和舍入条件验证。FMA、运行期舍入设置和求值实现都可能影响结果。涉及协议或寄存器编码时，可用整数或定点运算锁定舍入，并断言最终整数值。
    
6. **升级 C++20 后如何选择 `consteval` 和 `constinit`？**  
    板型工厂要求调用时完全确定结果，可用 `consteval`。可写全局对象要求静态初始化，可用 `constinit`。需要兼顾构建配置和运行期输入的公式，继续使用 `constexpr`。
    

## 13. 课程核心总结

- **在要求常量表达式的位置调用 `constexpr` 函数**，并通过 `static_assert` 将板型约束变成可执行的构建规则。
- **先验证数学模型，再验证编码范围**。定时器配置重点核对输入时钟、整除、计数范围和减一编码。应用寄存器时按手册处理装载和使能。
- **性能按工作量和存储路径排序**。固定标量通常可直接装载。CRC 字节表、半字节表、逐位法分别有 **1 次查表/字节、2 次查表/字节、8 次位迭代/字节** 的算法工作量。板上时延排序由指令生成、输入长度和存储等待状态决定。
- **按输入获取时间选型**。构建时确定的内容用常量求值。上电后取得的内容用同一纯计算逻辑做运行期验证。查表和分支专用化都以最终 ELF、栈、目标板周期及构建耗时验收。

## 14. 快速参考速查表

### 场景选型

|场景|首选|重点验收|
|---|---|---|
|固定寄存器掩码|`constexpr` 模板与静态断言|移位宽度和字段边界|
|固定采样频率|编译期生成 `PSC/ARR`|输入时钟、整除、装载时刻|
|可变板型配置|编译期候选加启动选择|未知板型、时钟不匹配|
|协议查找表|编译期生成，运行期查表|标准向量、Flash、周期|
|大表构建过慢|集中定义或构建期生成|镜像一致性、依赖追踪、构建耗时|

### 特性速查

|写法|实际约束|
|---|---|
|`constexpr auto x = f(k);`|初始化必须通过常量表达式检查|
|`auto x = f(k);`|普通初始化，优化器可以折叠|
|`static_assert(predicate);`|构建时拒绝不成立的配置|
|`if constexpr (capability)`|编译期选择分支|
|`inline constexpr auto table = ...;`|可在多个翻译单元中共享一致定义|
|`constinit T state = ...;`|C++20，要求静态初始化|

## 15. 学习效果自检

- [ ]  能预测同一 `constexpr` 函数在常量上下文和普通调用中的求值要求。
- [ ]  能在表达式计算前验证中间位宽，并处理移位、溢出、截断和无符号回绕。
- [ ]  能为定时器零参数、不可整除、恰好满量程和超量程分别编写验收用例。
- [ ]  能从最终 ELF 判断查找表是否存在副本，位于何处，启动时是否需要复制。
- [ ]  能证明板型配置在构建期有效，并验证启动时钟检查和外设失败路径。
- [ ]  能解释何时用字节表、半字节表或逐位法，并以相同条件给出 Flash 与周期差分。

## 16. 实践与进阶路径

1. **常量求值与机器码**。构建第 5 节探针，分别用 `-O0`、`-Os` 和 LTO，比较固定输入和运行期输入的反汇编。补充一条长度非法的 `field_mask` 实例，验收编译器诊断。
2. **定时器边界与硬件验证**。实例化 **80 MHz / 20 kHz** 和 **48 MHz / 12 kHz** 两个板型。加入零频率、非法分频和不可整除配置。板测周期及首个触发边沿，并注入时钟不匹配。
3. **CRC 体积和时延对比**。实现逐位、半字节表和字节表三版，以相同已知向量验证一致性。记录 **1 B、32 B、128 B 和最大帧长**的周期、Flash 加载字节数和栈用量。单独核对 **480 B** 的理论表数据差值与实际镜像差值。
4. **建立发布验收**。将编译期正负用例、镜像尺寸阈值和板测周期预算接入构建流程。对于大型常量生成，增加干净构建和增量构建计时，评估编译期计算与离线生成的成本。