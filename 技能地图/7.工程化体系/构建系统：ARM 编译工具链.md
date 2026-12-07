
> 本课聚焦 **32 位 Arm Cortex-M 裸机 / RTOS 工程**，覆盖 GCC、Clang/LLVM、Arm Compiler 6、汇编器、链接器、启动代码、运行库与构建系统。Cortex-A、AArch64、Linux 交叉工具链的具体 ABI、启动和运行时细节有所不同，不能直接照搬 Cortex-M 配置。

## 1. 学习目标

### 理解

- 理解 ARM 工具链由编译器、汇编器、链接器、运行库、调试与分析工具组成，明确它们之间的输入输出关系。
- 理解目标架构、浮点 ABI、C 语言 ABI、链接脚本、启动文件和 C 运行时初始化之间的约束关系。
- 理解构建配置如何影响代码尺寸、执行时间、调试能力、可复现性和安全属性。

### 掌握

- 掌握 GCC 工具链中 `arm-none-eabi-gcc`、`as`、`ld`、`objcopy`、`objdump`、`nm`、`size` 等工具的使用。
- 掌握通过命令行或 CMake 明确指定 CPU、FPU、浮点 ABI、优化等级和链接选项。
- 掌握利用 map 文件、反汇编、符号表和构建产物检查定位链接与尺寸问题。

### 精通

- 精通启动代码、向量表、`.data` 搬移、`.bss` 清零、C/C++ 构造函数调用和链接脚本的协作流程。
- 精通硬浮点 / 软浮点 ABI 冲突、LTO 交互、段放置错误、未定义行为导致的优化差异等问题的诊断方法。
- 精通面向 CI 的工具链锁定、编译选项审计、产物追溯和可重复构建设计。

### 能够设计

- 能够设计一套面向产品开发的 ARM 交叉编译构建系统，支持多板卡、多构建配置和 CI。
- 能够制定编译选项基线、尺寸 / 性能预算、链接脚本规范和工具链升级验证流程。
- 能够设计从源代码、工具链到固件产物的可追溯构建链路。

## 2. 前置要求

### 知识要求

- 熟悉 C / C++ 编译、目标文件、静态库和符号链接。
- 了解 Cortex-M 的异常模型、向量表、栈指针、Flash 和 SRAM 的基本布局。
- 了解 ELF、段与节、ABI、调用约定、启动代码和中断向量表。
- 了解基本的构建系统概念，如依赖、增量构建和配置管理。

### 技能要求

- 能使用命令行完成编译、链接、反汇编和符号分析。
- 能阅读 map 文件、ELF 文件头和链接器错误。
- 能从芯片手册或 SDK 确认芯片内存布局、FPU 类型和启动要求。
- 能在调试器中检查 PC、SP、LR、异常栈帧和内存内容。

## 3. 技术概述

### 3.1 定义与价值

**ARM 编译工具链**是将源代码转换为目标 Arm 处理器可执行镜像的一组工具和运行时组件。典型流程为：

```
C/C++/汇编源文件
        │
        ▼
预处理器 → 编译器 → 汇编器 → ELF 可重定位目标文件
                                  │
                                  ▼
                       链接器 + 链接脚本 + 库
                                  │
                                  ▼
                       ELF 固件 → BIN / HEX
```

工具链不仅决定“能不能编译”，还影响：

- **ABI 兼容性**：不同目标参数生成的对象文件能否互相调用。
- **实时性与性能**：指令选择、内联、寄存器分配和优化策略。
- **ROM / RAM 占用**：库选择、节回收、LTO 和代码生成策略。
- **调试可用性**：调试信息、优化等级、内联和变量生存期。
- **可交付性**：构建是否可复现，产物是否能追溯到源代码和工具版本。

### 3.2 主流技术分支

|分支|典型工具|主要特点|常见使用场景|
|---|---|---|---|
|GNU Arm Embedded|`arm-none-eabi-gcc`、GNU Binutils、Newlib|开源、生态成熟、CI 易部署|Cortex-M 裸机 / RTOS|
|LLVM / Clang|`clang`、`lld`、LLVM 工具|诊断能力强、工具链组件模块化|跨平台统一构建、静态分析集成|
|Arm Compiler 6|`armclang`、`armlink`、`fromelf`|商业支持、Arm 生态集成|商业项目、受支持的开发环境|
|厂商定制工具链|芯片厂商封装或补丁版 GCC/Clang|与 SDK / IDE 集成紧密|厂商 SDK 项目|

不要仅比较“编译器名字”。必须同时确认 **编译器版本、Binutils / LLD 版本、运行库、目标 ABI、链接器实现和 SDK 配置**。

## 4. 核心特性横向对比

### 4.1 工具链方案对比

|维度|GNU GCC + Binutils|Clang + LLD|Arm Compiler 6|
|---|---|---|---|
|典型编译器|`arm-none-eabi-gcc`|`clang --target=arm-none-eabi`|`armclang`|
|链接器|GNU `ld`|`lld` 或 GNU `ld`|`armlink`|
|生态兼容|Cortex-M 开源生态广|LLVM 生态良好|Arm 商业生态完善|
|诊断能力|稳定、覆盖广|诊断和静态分析集成突出|IDE 集成及商业支持|
|链接脚本|GNU ld script|通常可用 GNU 风格脚本，但需核验兼容性|使用 Arm 链接配置机制|
|运行库|Newlib / Newlib-nano 等|常与 Newlib 等搭配|Arm C Library 等|
|主要风险|版本和参数组合众多|LLVM 与 GNU 工具混用配置复杂|商业授权、版本支持和工具专有配置|
|建议|开源固件通用基线|LLVM 工具链统一或分析驱动项目|需要厂商支持或已有 Arm 工具链体系|

### 4.2 浮点 ABI 对比

|`-mfloat-abi`|参数传递约定|浮点运算代码|约束与用途|
|---|---|---|---|
|`soft`|核心寄存器 / 栈|软件实现|最广泛兼容，但浮点运算通常较慢|
|`softfp`|与软浮点 ABI 兼容|有 FPU 时可生成硬件浮点指令|需要具备相应 FPU；跨库兼容性仍须验证|
|`hard`|按硬浮点 ABI 使用 FPU 寄存器传参|硬件 FPU|所有参与链接的对象和库必须 ABI 一致|

**不能仅凭芯片有 FPU 就选 `hard`。** 还必须确认工具链目标参数、厂商库和所有第三方静态库使用相同 ABI。

### 4.3 优化配置对比

|配置|主要目的|典型风险|
|---|---|---|
|`-O0 -g3`|调试源码行为|代码体积大，时序与发布版本差异明显|
|`-Og -g3`|保留较好的调试体验|仍不等同于发布构建，不能代表产品性能|
|`-O2`|通用性能优化|调试变量和源码映射可能变化|
|`-Os`|优先减小代码体积|速度不一定优于 `-O2`|
|`-O3`|更激进的速度优化|代码尺寸可能增大，缓存 / Flash 等待状态影响更明显|
|LTO|跨翻译单元优化|需要一致的工具链与链接流程；调试、插件和构建缓存需验证|

## 5. 底层原理与功能特性深度解析

### 5.1 从编译参数到机器码

对 Cortex-M4F 的一个典型编译调用如下：

```
arm-none-eabi-gcc \
  -mcpu=cortex-m4 \
  -mthumb \
  -mfpu=fpv4-sp-d16 \
  -mfloat-abi=hard \
  -std=c11 \
  -O2 \
  -ffunction-sections -fdata-sections \
  -Wall -Wextra -Werror \
  -c src/control.c -o build/control.o
```

关键参数意义：

- `-mcpu=cortex-m4`：选择目标指令集和处理器特性。
- `-mthumb`：生成 Thumb 指令。
- `-mfpu=fpv4-sp-d16`：声明可用的单精度 FPU 类型；具体名称应以工具链支持和芯片内核为准。
- `-mfloat-abi=hard`：指定浮点 ABI。
- `-ffunction-sections -fdata-sections`：把函数和数据拆分为独立节，便于链接器回收未使用部分。
- `-c`：只生成目标文件，不进行最终链接。

生成目标文件后，编译器输出的通常不是独立可执行文件，而是带有未决符号、重定位项和调试信息的 ELF 可重定位文件。最终链接时，链接器解析符号、应用重定位、分配内存地址并生成最终 ELF。

### 5.2 ABI 一致性

ABI 定义二进制级协作规则，包括寄存器用途、参数传递、结构体布局、栈对齐、异常机制和浮点参数传递等。**源码相同并不保证目标文件可互换。**

建议将目标参数集中定义并对所有源文件、库和启动文件保持一致：

```
CPU       = Cortex-M4
Instruction set = Thumb
FPU       = FPv4-SP-D16
Float ABI = hard
C ABI     = 工具链默认 AAPCS 约定
```

通过属性和目标文件检查发现不一致：

```
arm-none-eabi-readelf -A build/control.o
arm-none-eabi-readelf -A build/libvendor.a
```

查看内容包括架构、浮点参数 ABI 等属性。并非所有库都能从元数据中充分暴露问题，最终仍需检查链接命令和供应商说明。

### 5.3 启动代码与 C 运行时初始化

典型 Cortex-M 启动流程：

```
复位
  ↓
读取向量表初始 MSP 和 Reset_Handler
  ↓
设置时钟 / 芯片级早期初始化（按项目约定）
  ↓
复制 .data（初值位于 Flash，运行时位于 SRAM）
  ↓
清零 .bss
  ↓
调用 C/C++ 运行时初始化（如构造函数、库初始化）
  ↓
进入 main()
```

最小化的初始化逻辑示意：

```
#include <stdint.h>

extern uint32_t _sidata; /* .data 在 Flash 中的装载地址 */
extern uint32_t _sdata;  /* .data 在 SRAM 中的起始地址 */
extern uint32_t _edata;  /* .data 在 SRAM 中的结束地址 */
extern uint32_t _sbss;   /* .bss 起始地址 */
extern uint32_t _ebss;   /* .bss 结束地址 */

void Reset_Handler(void)
{
    uint32_t *src = &_sidata;
    uint32_t *dst = &_sdata;

    while (dst < &_edata) {
        *dst++ = *src++;
    }

    for (dst = &_sbss; dst < &_ebss; ++dst) {
        *dst = 0U;
    }

    /*
     * 实际工程还需遵循工具链规定调用运行时初始化入口，
     * 不应随意漏掉 C++ 构造函数和库初始化。
     */
    SystemInit();
    __libc_init_array();
    (void)main();

    for (;;) {
        /* main 不应返回；返回时安全停留 */
    }
}
```

这段代码是流程示意，不可替代芯片 SDK 的启动实现。真实项目还需处理堆栈、向量表、FPU 使能、时钟、缓存、TrustZone、安全启动和芯片勘误等。

### 5.4 链接脚本与内存放置

GNU ld 脚本示意：

```
MEMORY
{
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 512K
    RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 128K
}

SECTIONS
{
    .isr_vector :
    {
        KEEP(*(.isr_vector))
    } > FLASH

    .text :
    {
        *(.text*)
        *(.rodata*)
        KEEP(*(.init))
        KEEP(*(.fini))
    } > FLASH

    .data :
    {
        _sdata = .;
        *(.data*)
        _edata = .;
    } > RAM AT > FLASH
    _sidata = LOADADDR(.data);

    .bss (NOLOAD) :
    {
        _sbss = .;
        *(.bss*)
        *(COMMON)
        _ebss = .;
    } > RAM

    /* 防止固件超过配置的内存区域 */
    ASSERT(SIZEOF(.isr_vector) > 0, "vector table missing");
}
```

注意：芯片内存布局、Bootloader 偏移、多镜像分区、RAM 保留区和链接区域均应从项目配置或芯片资料生成，不能长期维护多份互相独立的地址常量。

### 5.5 垃圾回收与 LTO

```
arm-none-eabi-gcc \
  -Wl,--gc-sections \
  -Wl,-Map=build/app.map \
  -ffunction-sections -fdata-sections \
  ...
```

`--gc-sections` 根据可达性回收未引用的节。启动入口、向量表、注册表、回调表等“只被硬件或约定引用”的内容，可能需要 `KEEP()` 或显式保留，否则会被误删。

LTO 在链接时依据跨文件信息优化，可减少抽象边界和未使用代码，但应确保：

- 所有相关对象文件使用兼容的编译器版本和 LTO 格式。
- 链接过程调用编译器驱动，而非绕过 LTO 插件直接调用裸链接器。
- 对关键中断、启动段、外设寄存器访问、第三方库做回归和反汇编审查。
- CI 明确区分启用 LTO 与未启用 LTO 的产物。

## 6. 性能量化分析

### 6.1 量化原则

性能数据依赖 **芯片、编译器版本、参数、存储等待状态、总线和运行负载**。没有给出实际硬件与源码时，不应将示例数据伪装成通用实测结论。项目需通过统一基准实测。

### 6.2 可重复的测量方案

记录以下信息后比较 `-O0`、`-Og`、`-O2`、`-Os`、`-O3` 和 LTO：

```
MCU 型号 / 芯片版本：
工具链及完整版本：
编译与链接参数：
Flash 等待周期 / 时钟配置：
输入数据与循环次数：
中断与 DMA 干扰：
代码尺寸 / 峰值栈 / 峰值堆：
周期数统计方法：
```

可用 DWT 周期计数器测量 Cortex-M 上的函数周期数。示意：

```
#include "core_cm4.h"
#include <stdint.h>

static uint32_t measure_cycles(void (*fn)(void))
{
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
    DWT->CYCCNT = 0U;
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;

    __DSB();
    __ISB();

    fn();

    __DSB();
    return DWT->CYCCNT;
}
```

测量时应：

- 先做预热，再测多轮，报告最小值、中位数和最大值。
- 禁用或记录中断干扰，避免把中断延迟误判为函数耗时。
- 使用硬件计时器或 GPIO 脉冲交叉校验 DWT 结果。
- 检查编译器是否消除了基准函数；通过可观察结果、链接符号和反汇编确认。

### 6.3 计算公式与报告字段

CPU 周期与时间换算：

t=NcyclesfCPUt=fCPU​Ncycles​​

代码尺寸变化：

ΔS(%)=Snew−SbaseSbase×100%ΔS(%)=Sbase​Snew​−Sbase​​×100%

单位周期吞吐率：

R=NitemsNcycles×fCPUR=Ncycles​Nitems​​×fCPU​

资源使用报告至少包含：

```
arm-none-eabi-size -A build/firmware.elf
arm-none-eabi-nm --print-size --size-sort build/firmware.elf
```

- Flash：主要看 `.text`、`.rodata`、初始化数据装载内容及特殊段。
- 静态 RAM：看 `.data`、`.bss`、NoInit 区域和其他 SRAM 段。
- 栈和堆：通常不能只靠 ELF 静态尺寸得出峰值，需结合栈水位、运行时监测和静态分析。
- 链接后实际产物尺寸：要结合 ELF、BIN / HEX 格式以及烧录布局分析。

### 6.4 瓶颈与优化

|瓶颈|观测方法|优化方向|
|---|---|---|
|Flash 访问等待|运行时间与 Flash/RAM 运行结果对照|调整时钟等待周期、热点代码放 RAM（需评估总线与缓存）|
|浮点软件仿真|反汇编检查浮点调用|核对 FPU 与 ABI；必要时使用定点算法|
|库函数拉入过多|map 文件中查看库符号和段|裁剪库功能、使用适合的库、启用节回收|
|不必要的通用抽象|map、反汇编和性能基准|热路径专门化，保持非关键路径可维护|
|栈溢出或栈过大|高水位填充、静态栈分析|控制递归、大对象栈分配与中断嵌套|

## 7. 应用场景选型指南

### 7.1 纯文本决策流程图

```
开始
  │
  ├─ 项目是否受供应商工具链 / 认证 / 商业支持要求约束？
  │      ├─ 是 → 采用指定或受支持版本，并锁定工具链包
  │      └─ 否
  │
  ├─ 现有 SDK、库、Bootloader 是否已有固定 ABI？
  │      ├─ 是 → 继承其 CPU / FPU / 浮点 ABI / 链接器约束
  │      └─ 否 → 形成项目级 ABI 配置并统一应用
  │
  ├─ 是否需要 LLVM 静态分析或统一 LLVM 构建链？
  │      ├─ 是 → 评估 Clang + LLD / GNU ld 的组合兼容性
  │      └─ 否 → GNU GCC + Binutils 作为常见开源基线
  │
  └─ 进入 CI 前验证：
         干净构建、链接检查、尺寸预算、反汇编抽查、硬件回归
```

### 7.2 场景需求—方案—理由

|场景|方案|理由|
|---|---|---|
|通用 Cortex-M 裸机 / RTOS|锁定版本的 GNU Arm 工具链|生态广、部署便利|
|工程已由供应商 IDE 生成|首先保持 SDK 指定版本和参数|避免 startup、库与 ABI 偏差|
|项目已有 LLVM 质量体系|Clang 编译 + 经验证的 LLD 或 GNU ld|便于复用分析和诊断流程|
|多团队共享静态库|统一 ABI、目标参数和构建元数据|降低链接兼容风险|
|安全关键或合规项目|选择符合项目认证与支持要求的版本，保留审计记录|工具链也是被验证的软件基线|

## 8. 工程最佳实践

### 8.1 设计原则

1. **工具链版本锁定**：版本号、下载来源、校验值、补丁和许可证信息入库或由制品库管理。
2. **ABI 配置单一来源**：CPU、Thumb、FPU、浮点 ABI 由统一配置生成，禁止各目标独立复制粘贴。
3. **分离构建配置**：开发、测试、发布使用明确的构建配置，不能仅靠开发者本地环境变量区分。
4. **链接产物可审计**：每个发布固件保存 ELF、map、编译命令、工具链版本和配置摘要。
5. **链接错误即失败**：不允许通过 `--allow-multiple-definition` 等方式掩盖未处理的冲突。
6. **预算纳入 CI**：对 Flash、静态 RAM、堆栈和关键任务周期设定阈值。

### 8.2 选型决策矩阵

|因素|低风险决策|需要重点评估的决策|
|---|---|---|
|SDK 兼容性|使用 SDK 验证过的工具链|自行升级编译器、链接器或库|
|ABI|项目所有库一致|混用硬浮点与软浮点 ABI|
|可复现性|容器 / 固定工具链包|使用主机上不受控的 `PATH`|
|代码尺寸|map 文件和预算有自动检查|仅凭“优化选项更强”预估尺寸|
|安全性|禁止未定义行为并进行代码审查|依赖 `-O0` 掩盖未定义行为|

### 8.3 工业级编码与构建规范

- 将完整编译命令保存在构建日志中，或通过 `compile_commands.json` 暴露。
- 发布构建至少启用有针对性的告警，如 `-Wall -Wextra`；是否将告警升为错误须制定迁移策略。
- 使用 `-ffunction-sections -fdata-sections` 与 `--gc-sections` 时，为向量表和运行时注册表明确设置保留规则。
- 对跨编译器接口优先采用固定宽度整数类型、明确的数据布局，并用静态断言校验结构体大小。
- 不要通过 `-fshort-enums`、`-fpack-struct` 等选项全局改变 ABI，除非协议定义和所有参与方均明确要求。
- 对芯片相关启动代码、链接脚本和编译参数设立代码评审与回归测试。

## 9. 常见错误与避坑指南

### 错误一：目标参数不一致导致浮点 ABI 冲突

**错误配置：**

```
# app.c 使用 hard ABI
arm-none-eabi-gcc -mcpu=cortex-m4 -mfpu=fpv4-sp-d16 \
  -mfloat-abi=hard -c app.c -o app.o

# 某静态库按 soft ABI 构建
arm-none-eabi-gcc -mcpu=cortex-m4 -mfloat-abi=soft \
  -c math.c -o math.o
```

**根因：** 目标文件可能采用不同浮点参数传递约定，导致链接失败或接口行为不兼容。

**正确实现：** 为应用、启动代码、第三方库和最终链接统一 CPU / FPU / ABI 参数；核验库的构建说明与 ELF 属性。

**风险影响：** 链接错误、调用参数错误、难以复现的运行异常。

### 错误二：更改优化等级后出现“幽灵 Bug”

**错误代码：**

```
static int ready;

void isr_handler(void)
{
    ready = 1;
}

int wait_ready(void)
{
    while (ready == 0) {
        /* 空循环 */
    }
    return 0;
}
```

**根因：** `ready` 被 ISR 和主程序并发访问，编译器可能在循环中缓存读取；`volatile` 只能约束特定访问优化，不能替代原子性、内存顺序和临界区设计。

**正确实现：** 先按 MCU、编译器和并发模型选择合适同步方法。简单 Cortex-M 中可使用平台支持的原子操作；对仅由 ISR 写入、主线程读取的单字变量，可使用 `volatile` 作为访问约束，并保证访问原子性和同步规则经过验证。RTOS 场景优先使用任务通知、信号量或原子接口。

```
#include <stdatomic.h>

static atomic_bool ready = ATOMIC_VAR_INIT(false);

void isr_handler(void)
{
    atomic_store_explicit(&ready, true, memory_order_release);
}

void wait_ready(void)
{
    while (!atomic_load_explicit(&ready, memory_order_acquire)) {
        /* 实际系统应结合低功耗等待或 RTOS 阻塞机制 */
    }
}
```

**风险影响：** 产品版本出现死循环、数据竞争和时序相关故障。注意目标工具链的 C11 原子支持及 ISR 可用性，必要时使用芯片 / RTOS 提供的原语。

### 错误三：未保留向量表导致链接器回收

**错误配置：**

```
.isr_vector :
{
    *(.isr_vector)
} > FLASH
```

**根因：** 向量表没有普通代码符号引用时，开启 `--gc-sections` 后可能被回收。

**正确实现：**

```
.isr_vector :
{
    KEEP(*(.isr_vector))
} > FLASH
```

并在启动文件中将向量表放入约定节，检查 map 和最终 ELF。

**风险影响：** 复位后跳转错误、异常入口损坏或固件无法启动。

### 错误四：把裸 `ld` 当成完整的编译器驱动使用

**错误命令：**

```
arm-none-eabi-ld app.o startup.o -T linker.ld -o firmware.elf
```

**根因：** 可能遗漏编译器驱动自动加入的运行库、启动组件、LTO 插件和必要参数。

**正确实现：** 通常由 `arm-none-eabi-gcc` 驱动最终链接：

```
arm-none-eabi-gcc \
  -mcpu=cortex-m4 -mthumb -mfpu=fpv4-sp-d16 -mfloat-abi=hard \
  -T linker.ld -Wl,-Map=build/firmware.map \
  -Wl,--gc-sections \
  build/*.o -o build/firmware.elf
```

**风险影响：** 未定义符号、库顺序错误、LTO 未生效或链接结果与预期不一致。

### 错误五：只用 `.bin` 发布而丢弃 ELF 和 map

**错误流程：**

```
arm-none-eabi-objcopy -O binary firmware.elf release.bin
# 随后删除 firmware.elf 和 firmware.map
```

**根因：** BIN 不包含完整符号、重定位和调试信息，故障现场难以追溯。

**正确实现：** 发布包至少归档 BIN / HEX、原始 ELF、map、构建元数据与校验和。

**风险影响：** 无法定位异常地址、审查内存布局或验证产物来源。

## 10. 多机制组合使用方案

### 10.1 协同架构

```
项目配置 / 板级配置
    ├── 目标 CPU、FPU、ABI
    ├── 内存布局
    └── 功能开关
          │
          ▼
      CMake 目标配置
          ├── 编译器 / 链接器版本
          ├── 编译选项 / 告警
          ├── 链接脚本 / 库
          └── 生成 map / ELF
                │
                ├── 尺寸与符号检查
                ├── 反汇编抽查
                ├── 静态分析 / 测试
                └── 转换 BIN / HEX
                      │
                      ▼
                 CI 固件制品
```

### 10.2 CMake 框架示例

```
cmake_minimum_required(VERSION 3.20)
project(firmware C ASM)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

set(LINKER_SCRIPT "${CMAKE_SOURCE_DIR}/linker.ld")

add_executable(firmware
    startup/startup.c
    src/main.c
    src/control.c
)

target_include_directories(firmware PRIVATE include)

# CPU 参数必须与所有预编译库保持一致。
target_compile_options(firmware PRIVATE
    -mcpu=cortex-m4
    -mthumb
    -mfpu=fpv4-sp-d16
    -mfloat-abi=hard
    -ffunction-sections
    -fdata-sections
    -Wall
    -Wextra
)

target_link_options(firmware PRIVATE
    -mcpu=cortex-m4
    -mthumb
    -mfpu=fpv4-sp-d16
    -mfloat-abi=hard
    "-T${LINKER_SCRIPT}"
    -Wl,--gc-sections
    "-Wl,-Map=${CMAKE_BINARY_DIR}/firmware.map"
)

set_target_properties(firmware PROPERTIES
    SUFFIX ".elf"
)

# 可在 CI 中执行；不要用生成 BIN 替代 ELF 归档。
add_custom_command(TARGET firmware POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} -O binary
            $<TARGET_FILE:firmware>
            ${CMAKE_BINARY_DIR}/firmware.bin
    COMMAND ${CMAKE_SIZE} -A $<TARGET_FILE:firmware>
    VERBATIM
)
```

生产使用时还需提供交叉编译 toolchain file、编译器路径及版本锁定，并验证 CMake 生成的最终命令确实携带目标参数。若项目采用静态库，需将目标选项应用到相关库目标，而不只是最终固件目标。

## 11. 工业级实际案例分析

以下为典型工程模式，不表示特定厂商产品的实测数据。

### 案例一：Cortex-M4F 电机控制固件

**需求：** 实时控制周期稳定；支持浮点控制算法；Bootloader 与应用共用基础库。

**架构设计：**

- 统一指定 Cortex-M4、FPU 型号和浮点 ABI。
- 将中断入口、向量表和 RAM 中执行的关键代码明确放置。
- 对控制环用 GPIO / DWT 测量最坏执行时间，并纳入时序预算。
- Bootloader 与应用共享库以同一工具链配置构建。

**核心检查：**

```
arm-none-eabi-readelf -A control.o
arm-none-eabi-objdump -d -S firmware.elf
arm-none-eabi-nm --print-size --size-sort firmware.elf
```

**设计要点：** FPU 开启时机必须符合启动代码与 RTOS 上下文切换要求；算法有浮点并不自动代表硬浮点 ABI 正确。

### 案例二：多板卡产品平台

**需求：** 同一业务代码覆盖不同 Flash / SRAM 容量和外设配置。

**架构设计：**

```
应用公共组件
  ├── board_a 配置 + linker_a.ld
  ├── board_b 配置 + linker_b.ld
  └── board_c 配置 + linker_c.ld
```

公共业务代码不硬编码内存地址。每个板卡配置包含芯片型号、链接脚本、启动实现、分区表和库文件。

**设计要点：** 用 CMake target、配置文件或生成脚本保持内存布局单一来源；CI 为每个板卡执行干净构建、链接检查和尺寸预算。

### 案例三：Bootloader 与分区固件升级

**需求：** Bootloader、应用、参数区分别位于固定 Flash 分区；升级后可校验镜像。

**架构设计：**

- 每个镜像独立链接，入口地址和向量表位置明确。
- 通过链接器 `ASSERT()` 检查各分区尺寸上限。
- 产物生成阶段校验 ELF 段地址、镜像长度和散列值。
- 发布记录保存链接脚本版本、工具链版本和固件版本。

**设计要点：** `objcopy -O binary` 会去掉 ELF 中的地址与调试语义，打包工具必须基于 ELF 段地址或明确的分区定义构造升级包。

## 12. 高频问题深度答疑

### Q1：GCC 与 Clang 生成的代码哪个更快？

不存在普遍答案。结果取决于具体芯片、源代码、工具链版本、优化选项、运行库和存储等待状态。应使用产品真实工作负载比较周期数、Flash / RAM 占用和最坏路径时间，并保存完整构建配置。

### Q2：`-O3` 一定比 `-O2` 快吗？

不一定。`-O3` 可能通过内联、循环变换等提高吞吐，但会扩大代码体积。若 Flash 带宽、缓存或取指等待成为瓶颈，性能收益可能变小甚至变差。应以关键路径实测为准。

### Q3：为什么启用优化后变量在调试器中显示不出来？

优化器可以删除、合并或在寄存器中移动变量，其生命周期未必与源码行一致。需要时用 `-Og -g3` 调试，同时对发布配置进行独立测试；不要将“调试器变量可见”作为代码正确性的证明。

### Q4：`volatile` 是否能够解决所有 ISR 与主线程共享变量问题？

不能。`volatile` 通常用于约束对对象访问的优化，但它不保证复合操作原子性，也不提供完整并发同步语义。应按共享数据的宽度、CPU、编译器和 RTOS 使用原子操作、临界区或 RTOS 同步原语。

### Q5：什么时候启用 LTO？

当代码尺寸或跨模块优化有明确收益预期，且工具链、链接器插件、调试与构建缓存均验证通过时启用。应保留不启用 LTO 的可比较构建，针对启动代码、回调注册、第三方库和关键路径进行回归验证。

### Q6：为什么链接成功仍可能不能启动？

链接成功只说明链接器解析了它负责的符号和布局，不证明硬件启动契约正确。常见原因包括向量表位置错误、初始栈指针错误、`.data` / `.bss` 初始化错误、时钟配置错误、Bootloader 跳转未更新 MSP 或 FPU / TrustZone 初始化不正确。

## 13. 课程核心总结

- **工具链是一条 ABI 约束链**：编译器、汇编器、链接器、启动代码、运行库和第三方库必须协同。
- **先锁定目标与 ABI，再优化性能**：CPU、FPU 和浮点 ABI 必须在整个项目中一致。
- **链接脚本是内存架构的一部分**：它决定固件段放置和启动变量边界，不是构建系统的附属文件。
- **性能应通过真实硬件测量**：周期数、尺寸、最坏时间和栈水位均需量化。
- **发布产物要可追溯**：保留 ELF、map、构建命令、工具链版本和配置摘要。
- **常见通用选型**：无额外约束的 Cortex-M 项目，可从锁定版本的 GNU Arm 工具链开始；若项目有供应商 SDK、商业支持或合规约束，应优先遵守项目验证过的工具链基线。

## 14. 快速参考速查表

### 14.1 场景选型表

|目标|建议|
|---|---|
|新建通用 Cortex-M 开源项目|固定版本 GNU Arm 工具链，配置 CI 和 ABI 基线|
|接入供应商 SDK|使用供应商验证的编译参数、启动文件和库|
|多编译器迁移|从 ABI、链接脚本、运行库和启动代码开始逐项验证|
|排查固件变大|检查 map、`size -A`、符号大小和垃圾回收|
|排查执行变慢|测量真实路径周期数，检查反汇编、FPU、Flash 等待和中断干扰|
|发布 / 现场排障|同时归档 BIN / HEX、ELF、map 和构建元数据|

### 14.2 常用命令表

|目的|命令|
|---|---|
|输出尺寸|`arm-none-eabi-size -A firmware.elf`|
|符号及尺寸排序|`arm-none-eabi-nm --print-size --size-sort firmware.elf`|
|反汇编|`arm-none-eabi-objdump -d -S firmware.elf`|
|检查 ELF 段|`arm-none-eabi-readelf -S firmware.elf`|
|检查架构属性|`arm-none-eabi-readelf -A firmware.elf`|
|生成 BIN|`arm-none-eabi-objcopy -O binary firmware.elf firmware.bin`|
|生成 HEX|`arm-none-eabi-objcopy -O ihex firmware.elf firmware.hex`|
|保存链接布局|`-Wl,-Map=firmware.map`|

## 15. 学习效果自检

完成本课后，应能回答：

- [ ]  工具链中编译器、汇编器、链接器和运行库分别负责什么？
- [ ]  如何确认一个静态库与当前项目的 CPU、FPU 和浮点 ABI 一致？
- [ ]  为什么向量表需要 `KEEP()`？什么类型的节还需要显式保留？
- [ ]  如何解释 `.data` 的装载地址和运行地址？
- [ ]  如何从 ELF、map、BIN 之间追溯固件段和符号？
- [ ]  如何在真实硬件上测量函数周期数，并排除中断和编译器消除带来的干扰？
- [ ]  为什么 `volatile` 不等同于原子操作或线程同步？
- [ ]  如何确保 CI 构建与开发者本地构建使用同一工具链版本和参数？

## 16. 实践与进阶路径

### 阶段一：工具链与 ELF 检查

1. 使用固定版本 GCC 构建最小 Cortex-M 固件。
2. 查看 ELF 头、段、符号和反汇编。
3. 生成 map、BIN、HEX，并解释它们的差异。
4. 修改函数属性和编译参数，观察汇编及尺寸变化。

### 阶段二：启动代码与链接脚本

1. 阅读现有 startup 文件和链接脚本。
2. 对照 ELF 验证向量表、`.text`、`.data`、`.bss` 和栈的位置。
3. 故意删除向量表保留规则，验证 CI 或启动测试能否发现问题。
4. 增加 `ASSERT()`，防止镜像越过分区边界。

### 阶段三：性能与尺寸优化

1. 对同一输入数据构建 `-O2`、`-Os`、`-O3` 和 LTO 版本。
2. 记录代码尺寸、静态 RAM、关键路径周期数与变化百分比。
3. 检查热点反汇编，验证优化是否符合预期。
4. 对每项优化保留基线结果和硬件回归记录。

### 阶段四：工程化与 CI

1. 使用交叉编译 toolchain file 构建项目。
2. 在 CI 中锁定工具链容器或安装包及其校验和。
3. 自动检查编译告警、链接错误、尺寸预算、map 和产物哈希。
4. 将工具链升级作为专项变更，使用基准固件完成 ABI、尺寸、性能和硬件回归。

### 性能测试方法

- 固定芯片型号、时钟、Flash 等待周期、输入数据和工具链版本。
- 使用 DWT、硬件计时器或 GPIO 脉冲测量，并明确测量区间。
- 报告最小值、中位数、最大值及测试轮数，不只报告单次结果。
- 记录构建参数、ELF 和 map，保证数据可复现。
- 对中断、DMA、缓存和温度等可能影响结果的因素进行控制或记录。

### 进阶方向

- ELF、ABI、AAPCS 与重定位机制。
- 链接脚本、启动代码和多镜像布局设计。
- LTO、PGO 与代码尺寸分析。
- LLVM 工具链、静态分析和编译器诊断。
- 可复现构建、制品签名、软件供应链安全与工具链审计。