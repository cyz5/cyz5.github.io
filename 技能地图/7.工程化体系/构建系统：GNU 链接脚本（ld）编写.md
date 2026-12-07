
> 本课以 **GNU Arm Embedded 工具链、GNU `ld`、Cortex-M 裸机 / RTOS** 为主线。链接脚本通常以 `.ld` 结尾，用于描述输入节如何组成输出节，以及输出节应放置到哪些内存区域。
> 
> **GNU ld script 与 Arm Scatter File（SCT）不是同一种格式。** GCC 工程通常使用 GNU ld script；Arm `armlink` 工程通常使用 SCT。本文地址、内存容量和启动符号均为示例，必须按实际芯片、Bootloader 和 SDK 调整。

## 1. 学习目标

### 理解

- 理解输入节、输出节、`MEMORY`、`SECTIONS`、VMA 和 LMA 的关系。
- 理解链接脚本如何影响向量表、代码、常量、初始化数据、零初始化数据和栈堆布局。
- 理解链接脚本与启动代码、C/C++ 运行时、Bootloader 和烧录工具之间的接口契约。

### 掌握

- 掌握编写 Cortex-M 常见 Flash / RAM 链接脚本。
- 掌握使用 `KEEP()`、`AT>`、`NOLOAD`、`ASSERT()`、`LOADADDR()` 等机制。
- 掌握通过 map 文件、ELF 节表、符号表和反汇编检查链接布局。

### 精通

- 精通 `.data` 装载与复制、`.bss` 清零、构造函数数组和异常展开相关节的布局。
- 精通多镜像偏移、Bootloader 分区、DMA 专用区、NoInit 区和 RAM 执行代码的设计与验证。
- 精通链接规则匹配顺序、垃圾回收及其对向量表、注册表和弱符号的影响。

### 能够设计

- 能够设计可维护、可审计、适配多个板卡和构建配置的 GNU 链接脚本。
- 能够使链接脚本、启动代码、烧录地址和升级包布局保持一致。
- 能够在 CI 中自动检查段地址、区域容量、栈堆预算和镜像范围。

## 2. 前置要求

### 知识要求

- 熟悉 C / C++ 编译、目标文件、符号和链接过程。
- 了解 ELF、输入节、输出节、重定位和静态库。
- 了解 Cortex-M 向量表、复位流程、Flash、SRAM、栈和堆。
- 了解启动代码对 `.data`、`.bss` 和 C/C++ 运行时的初始化要求。

### 技能要求

- 能使用 `arm-none-eabi-gcc` 编译和链接 Cortex-M 工程。
- 能阅读 GNU ld map 文件，使用 `readelf`、`objdump`、`nm` 和 `size` 检查 ELF。
- 能从芯片资料确认 Flash / RAM 地址、容量和启动映射。
- 能检查启动代码中的链接符号，并在调试器中验证运行时地址。

## 3. 技术概述

### 3.1 GNU 链接脚本的作用

GNU ld script 通常通过两部分描述固件：

- `MEMORY`：定义链接器可使用的内存区域。
- `SECTIONS`：定义输出节、输入节匹配规则和内存放置方式。

常见流程：

```
编译得到目标文件
  ├── .text、.rodata
  ├── .data、.bss
  ├── 向量表、初始化数组
  └── 重定位和符号
        ↓
GNU ld script 组织输出节并分配地址
        ↓
ELF 固件
        ├── map：链接布局说明
        ├── AXF / ELF：带符号映像
        └── BIN / HEX：烧录或交付格式
```

### 3.2 输入节与输出节

- **输入节**由编译器和汇编器生成，例如目标文件中的 `.text.foo`、`.rodata`、`.data` 和 `.bss`。
- **输出节**由链接脚本组织，例如最终 ELF 中的 `.text`、`.data` 和 `.bss`。
- 规则 `*(.text*)` 表示从所有输入文件中匹配 `.text` 及其带后缀的节。
- 链接脚本还可定义符号，供启动代码或应用代码引用。

### 3.3 VMA 与 LMA

- **VMA（Virtual Memory Address）** ：程序运行时访问某个节所使用的地址。
- **LMA（Load Memory Address）** ：该节初始内容在镜像中的加载地址。

典型区别：

|内容|LMA|VMA|
|---|---|---|
|Flash 执行代码|Flash|Flash|
|`.data` 初始化镜像|Flash|SRAM|
|RAM 执行代码|Flash|SRAM|
|`.bss`|通常无初始装载内容|SRAM|

对于 `.data`，启动代码通常从 `LOADADDR(.data)` 指定的 Flash 地址复制到其运行时 SRAM 地址。

### 3.4 常见 GNU ld 技术分支

|方式|说明|
|---|---|
|手写 `.ld`|控制力强，适合产品工程与内存布局审计|
|厂商模板|通常包含芯片启动、运行库和调试器约定|
|CMake / 构建系统参数化生成|适合多板卡、多分区项目，但要保证生成结果可审计|
|链接器脚本生成工具|可减少重复配置；仍需检查最终生成的脚本和 map|

## 4. 核心特性横向对比

### 4.1 常见节属性

|节 / 属性|常见用途|启动处理|
|---|---|---|
|`.isr_vector`|Cortex-M 向量表|通常位于镜像起始位置或应用分区起点|
|`.text`|代码|通常从 Flash 执行|
|`.rodata`|只读常量|通常位于 Flash|
|`.data`|有初值的可写变量|从 Flash 复制到 SRAM|
|`.bss`|零初始化变量|启动时清零|
|`.noinit`|不由启动流程初始化的数据|必须单独管理和校验|
|`.preinit_array` / `.init_array`|C++ 静态构造等初始化入口|由 C 运行时调用|
|`.ARM.exidx` / `.ARM.extab`|Arm 异常展开 / 回溯信息|依工具链功能和配置保留|
|`NOLOAD`|不在文件中提供初始化内容的输出节|不代表运行时自动初始化|

### 4.2 关键链接机制

|机制|用途|常见风险|
|---|---|---|
|`MEMORY`|定义可用区域|区域地址和容量与芯片不符|
|`SECTIONS`|描述输出节布局|输入节遗漏或匹配顺序不当|
|`KEEP()`|避免节被 `--gc-sections` 回收|只保留了部分关键节|
|`AT>` / `AT()`|指定 LMA|启动代码使用错误的复制源|
|`NOLOAD`|输出节不保存普通初始内容|误认为它会自动清零或保留数据|
|`ASSERT()`|链接时检查约束|约束条件不完整或符号定义错误|
|`PROVIDE()`|仅在符号未被定义时提供默认值|隐式符号可能掩盖配置错误|

## 5. 底层原理与功能特性深度解析

### 5.1 一个 Cortex-M 基础链接脚本

下面是一个**示意性、可据此裁剪的 GNU ld script**。它假设应用从 Flash 起始位置启动，普通代码在 Flash 执行，RW / ZI 数据在 SRAM。芯片地址、长度、向量节名称、运行库需求和启动代码必须按项目调整。

```
ENTRY(Reset_Handler)

MEMORY
{
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 512K
    RAM   (xrw) : ORIGIN = 0x20000000, LENGTH = 128K
}

_estack = ORIGIN(RAM) + LENGTH(RAM);

/* 可由构建系统覆盖；单位为字节 */
_Min_Heap_Size  = 0x400;
_Min_Stack_Size = 0x800;

SECTIONS
{
    /*
     * 向量表通常必须位于芯片启动映射要求的位置。
     * 若启用 --gc-sections，KEEP 防止向量表被回收。
     */
    .isr_vector :
    {
        . = ALIGN(4);
        KEEP(*(.isr_vector))
        KEEP(*(.vectors))
        . = ALIGN(4);
    } > FLASH

    .text :
    {
        . = ALIGN(4);
        *(.text)
        *(.text.*)
        *(.glue_7)
        *(.glue_7t)
        *(.eh_frame*)
        KEEP(*(.init))
        KEEP(*(.fini))
        . = ALIGN(4);
    } > FLASH

    .rodata :
    {
        . = ALIGN(4);
        *(.rodata)
        *(.rodata.*)
        . = ALIGN(4);
    } > FLASH

    /*
     * Arm EABI 异常展开信息。
     * 若项目不使用相关功能，是否保留应按工具链和运行库配置确认。
     */
    .ARM.extab :
    {
        *(.ARM.extab* .gnu.linkonce.armextab.*)
    } > FLASH

    .ARM.exidx :
    {
        __exidx_start = .;
        *(.ARM.exidx* .gnu.linkonce.armexidx.*)
        __exidx_end = .;
    } > FLASH

    /*
     * C / C++ 运行时初始化数组。
     * 使用具体运行库时，需核对该运行库所需的边界符号与排序规则。
     */
    .preinit_array :
    {
        . = ALIGN(4);
        PROVIDE_HIDDEN(__preinit_array_start = .);
        KEEP(*(.preinit_array))
        PROVIDE_HIDDEN(__preinit_array_end = .);
        . = ALIGN(4);
    } > FLASH

    .init_array :
    {
        . = ALIGN(4);
        PROVIDE_HIDDEN(__init_array_start = .);
        KEEP(*(SORT_BY_INIT_PRIORITY(.init_array.*)))
        KEEP(*(.init_array))
        PROVIDE_HIDDEN(__init_array_end = .);
        . = ALIGN(4);
    } > FLASH

    .fini_array :
    {
        . = ALIGN(4);
        PROVIDE_HIDDEN(__fini_array_start = .);
        KEEP(*(SORT_BY_INIT_PRIORITY(.fini_array.*)))
        KEEP(*(.fini_array))
        PROVIDE_HIDDEN(__fini_array_end = .);
        . = ALIGN(4);
    } > FLASH

    /*
     * .data 的运行地址位于 RAM，加载镜像放在 FLASH。
     * 启动代码需从 _sidata 复制到 [_sdata, _edata)。
     */
    .data :
    {
        . = ALIGN(4);
        _sdata = .;
        *(.data)
        *(.data.*)
        . = ALIGN(4);
        _edata = .;
    } > RAM AT > FLASH

    _sidata = LOADADDR(.data);

    /*
     * ZI 数据不需要在镜像中保存初始化内容。
     * 启动代码需清零 [_sbss, _ebss)。
     */
    .bss (NOLOAD) :
    {
        . = ALIGN(4);
        _sbss = .;
        *(.bss)
        *(.bss.*)
        *(COMMON)
        . = ALIGN(4);
        _ebss = .;
    } > RAM

    /*
     * 示例 NoInit 区。只有明确需要不初始化的对象
     * 才应通过专用 section 放入此处。
     */
    .noinit (NOLOAD) :
    {
        . = ALIGN(4);
        _snoinit = .;
        *(.noinit)
        *(.noinit.*)
        . = ALIGN(4);
        _enoinit = .;
    } > RAM

    /*
     * 通过显式预留空间检查静态 RAM、堆和栈预算。
     * 这段代码不会代替 RTOS 的任务栈管理。
     */
    ._heap_stack_reservation (NOLOAD) :
    {
        . = ALIGN(8);
        _end = .;
        PROVIDE(end = .);
        . += _Min_Heap_Size;
        . = ALIGN(8);
        . += _Min_Stack_Size;
        . = ALIGN(8);
        _heap_stack_limit = .;
    } > RAM

    /* 链接时检查区域边界。 */
    ASSERT(_heap_stack_limit <= ORIGIN(RAM) + LENGTH(RAM),
           "RAM overflow: data, noinit, heap and stack reservation exceed RAM")

    ASSERT(SIZEOF(.isr_vector) > 0,
           "Missing interrupt vector table")
}
```

这个脚本是**工程起点，不是跨所有 SDK 的通用模板**。厂商运行库可能要求额外符号、专用输入节或不同初始化数组规则。

### 5.2 `.data` 的 LMA / VMA 关系

```
.data :
{
    _sdata = .;
    *(.data*)
    _edata = .;
} > RAM AT > FLASH

_sidata = LOADADDR(.data);
```

- `> RAM`：指定 `.data` 的 VMA 位于 RAM。
- `AT > FLASH`：指定 `.data` 初始镜像的 LMA 位于 FLASH。
- `LOADADDR(.data)`：得到该输出节的加载地址。
- `_sdata`、`_edata`：定义运行时复制目标范围。

启动代码要与这些符号对应。例如：

```
#include <stdint.h>

extern uint32_t _sidata;
extern uint32_t _sdata;
extern uint32_t _edata;
extern uint32_t _sbss;
extern uint32_t _ebss;

static void copy_data_and_zero_bss(void)
{
    uint32_t *src = &_sidata;
    uint32_t *dst = &_sdata;

    while (dst < &_edata) {
        *dst++ = *src++;
    }

    for (dst = &_sbss; dst < &_ebss; ++dst) {
        *dst = 0U;
    }
}
```

此实现假设：

- 区域边界按 `uint32_t` 对齐。
- `.data` / `.bss` 长度是 4 字节的整数倍。
- 符号定义与启动代码使用的类型和工具链 ABI 一致。

工程中还应核验字节级复制、边界对齐、运行库初始化、C++ 构造函数、时钟初始化和 FPU 初始化等要求。不要在使用完整 C 运行库时又重复实现一套与运行库冲突的初始化流程。

### 5.3 `.bss` 与 `NOLOAD`

```
.bss (NOLOAD) :
{
    *(.bss*)
    *(COMMON)
} > RAM
```

`NOLOAD` 表示该输出节不需要在普通加载文件中保存相应的初始化字节。它**不表示**：

- 运行时会自动清零。
- 上电后数据保留。
- 调试器或启动代码会自动处理该区域。

普通 `.bss` 应由启动流程清零。NoInit 区则要明确地避开该清零范围，并制定数据有效性校验策略。

### 5.4 `KEEP()` 与 `--gc-sections`

常见编译和链接选项：

```
-ffunction-sections -fdata-sections
-Wl,--gc-sections
```

这些选项让链接器可以按节粒度回收不可达内容。通过硬件或约定使用、但没有普通 C 符号引用的内容，需要显式保留：

```
.isr_vector :
{
    KEEP(*(.isr_vector))
} > FLASH
```

类似风险也可能出现在：

- 启动入口和中断向量表。
- C / C++ 注册表。
- 插件表、命令表、设备表。
- 仅由脚本或硬件查找的函数。
- 特殊初始化数组。

必须查看 map，验证 `KEEP()` 的节实际被收入最终镜像。

### 5.5 RAM 执行代码

C 代码可通过 section 属性放入专用输入节：

```
#define RAM_CODE __attribute__((section(".ram_code")))

RAM_CODE void fast_control_step(void)
{
    /* 实时关键代码 */
}
```

链接脚本示意：

```
.ram_code :
{
    . = ALIGN(4);
    _sram_code = .;
    *(.ram_code)
    *(.ram_code.*)
    . = ALIGN(4);
    _eram_code = .;
} > RAM AT > FLASH

_siram_code = LOADADDR(.ram_code);
```

启动代码还需从 `_siram_code` 复制到 `[_sram_code, _eram_code)`。此外需要检查：

- 调用前复制是否已经完成。
- 函数所需常量、文字池和被调函数是否也位于可访问区域。
- 中断可能提前触发时是否会调用尚未复制的函数。
- RAM 所在区域是否支持取指和所需权限。
- 如果使用 Cache / MPU，复制后是否需要同步或权限更新。

### 5.6 多区域、DMA 与 NoInit

示意性 `MEMORY` 配置：

```
MEMORY
{
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 512K
    RAM   (xrw) : ORIGIN = 0x20000000, LENGTH = 96K
    DMA_RAM (rw): ORIGIN = 0x20018000, LENGTH = 32K
}
```

DMA 输入节可单独放置：

```
.dma_buffer (NOLOAD) :
{
    . = ALIGN(32);
    _sdma = .;
    *(.dma_buffer)
    *(.dma_buffer.*)
    . = ALIGN(32);
    _edma = .;
} > DMA_RAM
```

代码侧：

```
#define DMA_BUFFER \
    __attribute__((section(".dma_buffer"), aligned(32)))

static DMA_BUFFER uint8_t adc_dma_buffer[2048];
```

注意：

- 不能根据地址名称推断 DMA 可达性，必须核对芯片总线矩阵和外设限制。
- 32 字节对齐仅为示例，应按缓存行和 DMA 要求配置。
- `NOLOAD` 不等于自动保留数据，也不自动处理 Cache。
- `RAM` 和 `DMA_RAM` 容量相加前，要确认其物理区域确实独立，而非重叠映射。

### 5.7 Bootloader 与应用偏移

应用通常不能继续链接到芯片 Flash 起始地址。应根据分区设置应用的链接起点，例如：

```
MEMORY
{
    FLASH (rx) : ORIGIN = 0x08008000, LENGTH = 480K
    RAM   (xrw): ORIGIN = 0x20000000, LENGTH = 128K
}
```

除此之外还需统一：

- 链接脚本中的 App 执行地址。
- Bootloader 实际烧写位置。
- App 向量表偏移。
- Bootloader 跳转时加载的 MSP 和 Reset Handler。
- 运行时 `VTOR` 配置。
- 升级包中各段地址和分区长度。

**BIN 文件不包含完整地址语义**，不能只凭 BIN 文件大小确认地址布局正确。

### 5.8 链接顺序与静态库

对于静态库，链接器通常按命令行顺序解析符号。使用库时要留意：

- 依赖库顺序可能影响未定义符号能否解析。
- `--start-group` / `--end-group` 可用于存在循环依赖的静态库组，但会增加链接工作量。
- 链接脚本决定的是节布局，不会自动解决库依赖顺序。
- `--whole-archive` 会强制拉入整个库，应谨慎使用并检查镜像尺寸。

## 6. 性能量化分析

### 6.1 链接脚本对性能的影响

链接脚本本身主要决定地址布局，性能影响来自：

- 代码执行的存储介质：Flash、SRAM 或 TCM。
- Flash 等待周期、指令 Cache / 加速器和总线结构。
- 数据位置与访问带宽。
- DMA 与 CPU 的总线竞争。
- 启动期间 RW 数据和 RAM 代码的复制量。

把代码放进 RAM 不一定更快；必须根据目标芯片和实际工作负载测量。

### 6.2 资源预算公式

区域剩余空间：

Sfree=Sregion−SusedSfree​=Sregion​−Sused​

静态 RAM 基本占用：

Sstatic=Sdata+Sbss+Snoinit+SotherSstatic​=Sdata​+Sbss​+Snoinit​+Sother​

产品 RAM 预算还需加上任务栈、中断栈、堆、DMA 区域和安全保留区，并留出增长余量。

代码和数据装载镜像需要额外考虑对齐和镜像打包开销：

Simage=SRO+SRW initializers+SRAM code image+SpaddingSimage​=SRO​+SRW initializers​+SRAM code image​+Spadding​

不同工具和文件格式的统计口径可能不同，应结合 ELF、BIN / HEX 和烧录分区一起核算。

### 6.3 链接后检查命令

```
arm-none-eabi-size -A build/firmware.elf
arm-none-eabi-readelf -S -l build/firmware.elf
arm-none-eabi-nm --print-size --size-sort build/firmware.elf
arm-none-eabi-objdump -h build/firmware.elf
arm-none-eabi-objdump -d -S build/firmware.elf
```

重点关注：

- `.text`、`.rodata`、`.data`、`.bss` 和专用节大小。
- ELF 节的 VMA、LMA、文件偏移和段映射。
- 启动符号的值是否符合链接脚本预期。
- map 中输入节的实际归属。
- 是否因 `--gc-sections` 丢失必要节。

### 6.4 实测性能方法

比较 Flash 执行与 RAM 执行时，固定：

- MCU、时钟、Flash wait-state、Cache / MPU 配置。
- 工具链版本、编译参数和输入数据。
- 中断与 DMA 负载。

在 Cortex-M 上可使用 DWT 周期计数器，或用 GPIO 脉冲和示波器交叉验证。周期到时间的换算：

t=NcyclesfCPUt=fCPU​Ncycles​​

应报告多轮测试的最小值、中位数和最大值，并同时记录代码尺寸、RAM 增量和启动复制时间。**没有指定芯片和测试负载时，不提供虚构的通用性能数字。**

## 7. 应用场景选型指南

### 7.1 纯文本决策流程图

```
开始
  │
  ├─ 工程是否使用 GNU ld？
  │      ├─ 否 → 使用当前链接器支持的脚本格式，不直接套用 GNU 语法
  │      └─ 是
  │
  ├─ 是否有 Bootloader / 多镜像分区？
  │      ├─ 是 → 先确定 App 基址、向量表偏移、镜像上限
  │      └─ 否 → 按芯片启动映射定义 FLASH / RAM
  │
  ├─ 是否需要 DMA、NoInit、RAM 执行或 TCM 专用区域？
  │      ├─ 是 → 为特殊输入节定义专用输出节和 MEMORY 区域
  │      └─ 否 → 使用标准 .text / .rodata / .data / .bss 布局
  │
  ├─ 启动代码是否处理了链接脚本定义的符号？
  │      ├─ 否 → 先修复运行时初始化契约
  │      └─ 是
  │
  └─ 链接后验证：
         map / ELF 地址 + 区域预算 + 启动测试 + 镜像打包测试
```

### 7.2 场景选型表

|场景|链接脚本策略|关键理由|
|---|---|---|
|常规 Cortex-M|Flash 放 RO，RAM 放 RW / ZI|适配常规启动模型|
|Bootloader + App|App 使用独立 Flash 起始地址|确保执行地址与烧录分区一致|
|RAM 执行代码|`.ram_code` 单独输出，`AT>` 指定 Flash LMA|明确装载和运行位置|
|DMA 缓冲区|专用 `MEMORY` 区与专用输出节|避免落入 DMA 不可达 SRAM|
|NoInit 数据|`.noinit (NOLOAD)` 独立输出节|避免被普通 `.bss` 清零逻辑覆盖|
|多 SRAM / TCM|多个 `MEMORY` 区域|依据访问能力和性能要求分配|

## 8. 工程最佳实践

### 8.1 设计原则

1. **先确认芯片内存图，再写 `MEMORY`。**
2. **把链接脚本符号视作启动代码接口**，改动符号时同步更新和验证启动实现。
3. **特殊区域先于通用规则处理**，DMA、RAM code、NoInit 等应显式放置。
4. **用 `ASSERT()` 做静态保护**，防止镜像或数据超过区域边界。
5. **保留 map 和 ELF**，不要只交付 BIN。
6. **将链接脚本纳入代码审查**，对地址、长度、LMA / VMA 和输入节规则进行审查。
7. **用真实镜像工具验证**，烧录偏移和 ELF 地址应与升级包打包规则一致。

### 8.2 选型决策矩阵

|需求|推荐方式|重点验证|
|---|---|---|
|普通固件|单个 FLASH 和 RAM 区域|`.data` 复制、`.bss` 清零|
|多镜像|多套链接配置或参数化脚本|镜像起点和分区上限|
|RAM 执行|`AT>` 指定加载地址|启动复制和依赖代码|
|DMA|独立 `MEMORY` + `.dma_buffer`|DMA 可达性、对齐、Cache|
|保留数据|`.noinit (NOLOAD)`|不被启动清零、数据校验|
|尺寸控制|`ASSERT()` + CI 解析 map|Flash / RAM 预算和增长趋势|

### 8.3 工业级编码规范

- 使用语义明确的符号，如 `_sdata`、`_edata`、`_sidata`，并在启动代码中统一引用。
- 不在多个脚本、烧录脚本和升级脚本中重复维护同一分区地址。
- 区分“区域地址空间”与“镜像实际装载内容”，不要用 RAM 容量推断 Flash 文件大小。
- 对 `.noinit` 数据明确其持久性边界和校验格式。
- 对向量表、构造函数数组、注册表和特殊入口使用合适的 `KEEP()` 规则。
- `--whole-archive`、`--allow-multiple-definition` 等高风险参数必须有明确理由和审查记录。
- 发布构建归档 ELF、map、链接脚本、工具链版本和完整链接命令。

## 9. 常见错误与避坑指南

### 错误一：链接脚本定义了 `.data`，但启动代码没有复制

**错误设计：**

```
.data :
{
    _sdata = .;
    *(.data*)
    _edata = .;
} > RAM AT > FLASH
```

启动代码却直接进入 `main()`。

**根因：** 链接器安排了 VMA / LMA，但不会自动保证自定义启动代码执行复制。

**正确实现：** 在复位流程中调用正确的运行库入口，或从 `LOADADDR(.data)` 对应符号复制到 `_sdata` 到 `_edata`。

**风险影响：** 全局变量初值错误，启动行为依赖 RAM 上电残值。

### 错误二：向量表被 `--gc-sections` 回收

**错误配置：**

```
.isr_vector :
{
    *(.isr_vector)
} > FLASH
```

但向量表没有常规代码引用。

**根因：** 节垃圾回收根据可达性移除未引用内容。

**正确实现：**

```
.isr_vector :
{
    KEEP(*(.isr_vector))
} > FLASH
```

并检查 map 与最终 ELF。

**风险影响：** 复位向量错误、异常入口缺失或固件无法启动。

### 错误三：把 `NOLOAD` 误解为自动清零或掉电保持

**错误理解：**

```
.noinit (NOLOAD) :
{
    *(.noinit*)
} > RAM
```

认为其中数据会自动清零，或一定能跨掉电保留。

**根因：** `NOLOAD` 控制装载文件内容，不自动定义启动初始化策略和硬件数据保持能力。

**正确实现：** 将普通 ZI 与 NoInit 分开；普通 ZI 由启动代码清零，NoInit 数据应做有效性检查并依据复位 / 电源条件处理。

**风险影响：** 随机残留数据被当作有效状态，导致不可预测启动。

### 错误四：`AT>` 与运行时复制源不一致

**错误配置：**

```
.data : { *(.data*) } > RAM AT > FLASH
```

启动代码使用一个硬编码 Flash 地址作为源地址。

**根因：** 链接器的实际 LMA 会受前置节大小和布局变化影响，硬编码地址不再可靠。

**正确实现：** 在链接脚本中导出 `LOADADDR(.data)` 符号，由启动代码引用；或采用经过验证的运行库初始化机制。

**风险影响：** 固件升级或节增长后复制源错误，导致变量初始化损坏。

### 错误五：App 链接地址与实际烧录偏移不一致

**错误设计：** 链接脚本使用 Flash 起始地址，但升级工具把镜像写到 Bootloader 后方。

**根因：** 链接 VMA、ELF 段地址、烧录地址和 Bootloader 跳转入口没有统一。

**正确实现：** 让 App 按实际分区基址链接；检查向量表、ELF 段地址、打包地址、MSP、Reset Handler 和 `VTOR`。

**风险影响：** 应用无法启动，或异常跳转到错误区域。

### 错误六：用 `*(*)` 过早吞掉所有输入节

**错误配置：**

```
.text :
{
    *(*)
} > FLASH
```

随后再定义 `.data`、DMA 或 NoInit 输出节。

**根因：** 通用通配规则先匹配大量输入节，后续专用规则无法按预期处理。

**正确实现：** 为关键输入节建立明确规则；使用广泛通配时要安排在合适位置，并审查 map 中所有未分类输入节。

**风险影响：** 数据落入错误区域，启动初始化失效，RAM / Flash 占用统计错误。

### 错误七：静态 RAM 加上任务栈后才发现超限

**错误做法：** 只检查 `.data + .bss`，忽略 NoInit、DMA、RTOS 栈和堆。

**根因：** 链接脚本和 RTOS 分别管理部分内存，预算未统一。

**正确实现：** 建立全局 RAM 预算，并对专用区、任务栈、主栈、堆和保留区统一核算；在链接时和运行时分别验证。

**风险影响：** 栈溢出、堆覆盖全局变量或现场随机崩溃。

## 10. 多机制组合使用方案

### 10.1 协同架构

```
板卡内存配置
  ├── FLASH / RAM / TCM / DMA 区域
  ├── Bootloader 与 App 分区
  └── 栈、堆和保留预算
        │
        ▼
GNU ld script
  ├── MEMORY 定义
  ├── SECTIONS 映射
  ├── 符号导出
  └── ASSERT 约束
        │
        ▼
编译器驱动 + GNU ld
  ├── ELF
  ├── map
  └── BIN / HEX
        │
        ├── 启动代码初始化
        ├── map / ELF CI 检查
        ├── 镜像打包和签名
        └── 硬件启动与性能回归
```

### 10.2 CMake 链接配置示例

```
set(LINKER_SCRIPT "${CMAKE_SOURCE_DIR}/ld/firmware.ld")

target_link_options(firmware PRIVATE
    "-T${LINKER_SCRIPT}"
    "-Wl,-Map=${CMAKE_BINARY_DIR}/firmware.map"
    "-Wl,--gc-sections"
)

target_compile_options(firmware PRIVATE
    -ffunction-sections
    -fdata-sections
)

set_property(TARGET firmware APPEND PROPERTY
    LINK_DEPENDS "${LINKER_SCRIPT}"
)
```

工程注意：

- 用编译器驱动执行最终链接，便于正确传递运行库和工具链参数。
- 将 `LINK_DEPENDS` 等依赖关系配置好，确保脚本变化触发重新链接。
- 通过 `compile_commands.json` 或构建日志确认完整参数。
- 不要只对最终固件目标设置脚本而漏掉库构建所需的 CPU / ABI 参数。

## 11. 工业级实际案例分析

### 案例一：Bootloader 与应用双镜像

**需求：** App 位于 Bootloader 之后，可独立升级。

**架构设计：**

```
Flash 低地址
+----------------------+
| Bootloader           |
+----------------------+
| App 向量表、代码和数据镜像 |
+----------------------+
| 元数据 / 参数区       |
+----------------------+
Flash 高地址
```

**设计要点：**

- App 链接脚本使用 App 分区的实际 `ORIGIN` 和长度。
- Bootloader 与 App 的向量表和跳转协议有明确接口。
- CI 检查 ELF 段地址未越过 App 分区上限。
- 打包工具根据 ELF 段地址或分区描述生成升级包，不能仅靠 BIN 文件大小判断地址。

### 案例二：ADC DMA 专用区

**需求：** DMA 缓冲区必须位于控制器可访问的 SRAM，并满足缓存对齐。

**架构设计：**

- 驱动使用 `.dma_buffer` 输入节。
- 链接脚本将其放进独立 `DMA_RAM` 区。
- CI 检查符号地址、长度和对齐。
- 驱动负责 cache clean / invalidate、内存屏障和缓冲区交接。

**设计要点：** 链接脚本只保证地址放置，不保证 DMA 访问能力，也不解决 CPU Cache 与 DMA 的一致性。

### 案例三：控制算法在 RAM 执行

**需求：** 控制热点受 Flash 等待状态影响，需要评估 RAM 执行。

**架构设计：**

- 函数放入 `.ram_code`。
- 输出节使用 `> RAM AT > FLASH`。
- 启动代码按链接符号复制代码。
- 复制完成后启用控制中断。
- 对比周期分布、启动时间、镜像大小和 SRAM 占用。

**设计要点：** 检查函数调用链、常量、文字池和中断依赖；只搬移函数本体不一定能消除 Flash 访问。

## 12. 高频问题深度答疑

### Q1：`> RAM AT > FLASH` 分别是什么意思？

`> RAM` 指定输出节的运行地址 VMA 在 RAM；`AT > FLASH` 指定初始装载内容的 LMA 位于 Flash。启动代码需要从 LMA 复制到 VMA，除非对应运行库已经执行了该初始化。

### Q2：`.bss` 为什么通常没有 Flash 初始镜像？

`.bss` 的语义是零初始化。与其在固件中保存大量零字节，通常由启动代码在启动时清零，所以它占运行时 RAM，但通常不需要等量的 Flash 文件内容。

### Q3：`NOLOAD` 会让数据掉电后保留吗？

不会。`NOLOAD` 表示该输出节不按普通文件内容装载；它不能保证 SRAM 在掉电后保持，也不能自动阻止启动代码清零。数据保持取决于硬件电源状态和启动流程。

### Q4：为什么链接成功仍无法启动？

链接成功只代表链接器接受了符号和布局，不代表复位映射、向量表、初始 MSP、RW 复制、ZI 清零、时钟或 Bootloader 跳转正确。必须检查启动路径和目标硬件行为。

### Q5：什么时候需要 `KEEP()`？

当某节没有普通符号引用，但仍会被硬件、运行时约定、脚本或外部代码使用时，需要评估 `KEEP()`。常见对象包括向量表、初始化数组和注册表。不要无差别保留所有节，否则可能导致镜像膨胀。

### Q6：链接脚本里的栈空间预留是否等于 RTOS 栈分配？

不等于。链接脚本可以预留地址空间，但 RTOS 任务栈往往由内核静态对象、堆或专用内存池管理。需要明确每种栈的实际来源、上下界、对齐和水位监测方式。

### Q7：怎样避免 GNU ld script 和启动代码的符号不同步？

将符号名称作为启动接口固定管理；在 CI 中检查符号存在和地址范围；修改脚本时执行启动测试和 map 审查。对关键符号使用链接时 `ASSERT()`，避免静默使用错误地址。

### Q8：是否应该把所有 RAM 都放进一个 `MEMORY` 区？

若所有 SRAM 的访问属性、DMA 可达性、Cache 策略和用途完全相同，单一区域可能足够。存在 TCM、DMA 专用 RAM、保持 RAM 或安全隔离需求时，应拆成多个区域，并明确各区域不能重叠或误用。

## 13. 课程核心总结

- **GNU ld script 决定输入节如何形成输出节，以及输出节的 VMA / LMA。**
- `.data` 通常需要从 Flash LMA 复制到 RAM VMA；`.bss` 通常由启动代码清零。
- `NOLOAD` 不代表自动清零，也不代表掉电保持。
- `KEEP()` 用于保留缺少普通引用但仍然重要的节。
- Bootloader 偏移必须同时反映在链接地址、烧录位置、向量表和跳转协议中。
- DMA、NoInit 和 RAM 执行布局还需要驱动、缓存策略和启动流程配合。
- **最终以 map、ELF 和目标硬件验证结果为准，不以链接脚本的文本意图为准。**

## 14. 快速参考速查表

### 14.1 场景选型表

|场景|链接脚本写法方向|核心检查|
|---|---|---|
|常规固件|Flash RO，RAM RW / ZI|数据复制与清零|
|App 偏移|修改 Flash `ORIGIN` / `LENGTH`|Bootloader、向量表、镜像地址|
|RAM 执行|输出节 `> RAM AT > FLASH`|复制源、目标和依赖|
|DMA 缓冲区|专用 MEMORY 与输出节|外设可达、Cache、对齐|
|NoInit 数据|`.noinit (NOLOAD)`|启动清零范围与数据校验|
|容量约束|`ASSERT()` + map 检查|Flash / RAM / 栈堆预算|

### 14.2 常见命令

|目的|命令|
|---|---|
|输出各节尺寸|`arm-none-eabi-size -A firmware.elf`|
|检查 ELF 节和段|`arm-none-eabi-readelf -S -l firmware.elf`|
|检查输出节地址|`arm-none-eabi-objdump -h firmware.elf`|
|查看符号地址和尺寸|`arm-none-eabi-nm --print-size --size-sort firmware.elf`|
|反汇编与源码混合查看|`arm-none-eabi-objdump -d -S firmware.elf`|
|输出 map 文件|`-Wl,-Map=firmware.map`|
|查看链接器交叉引用|`-Wl,--cref`|

## 15. 学习效果自检

- [ ]  能解释输入节与输出节的关系。
- [ ]  能说明 VMA 与 LMA 的区别。
- [ ]  能解释 `.data` 的复制源、目标和边界符号。
- [ ]  能说明 `.bss` 清零由谁完成。
- [ ]  能正确区分 `NOLOAD` 与 NoInit / 数据保持。
- [ ]  能判断哪些节需要 `KEEP()`。
- [ ]  能从 map 和 ELF 验证 Bootloader 偏移和 RAM 执行布局。
- [ ]  能设计 DMA 区域并检查硬件可达性、缓存和对齐。
- [ ]  能编写链接时内存边界检查和 CI 预算检查。

## 16. 实践与进阶路径

### 梯度实战任务

1. **基础布局**：为目标芯片建立 `MEMORY` 表，编写 Flash / RAM 基础脚本。
2. **启动接口**：导出 `.data`、`.bss` 边界符号，核对启动代码并进行冷启动测试。
3. **向量表与节回收**：启用 `--gc-sections`，确认向量表和初始化数组仍保留。
4. **Bootloader 偏移**：为 App 建立独立链接配置，检查 ELF 地址和升级包布局。
5. **DMA 专用区**：建立自定义输入节，自动验证符号地址、大小和对齐。
6. **RAM 执行代码**：配置 LMA / VMA，验证复制时机并实测周期与启动成本。
7. **CI 预算**：解析 map 或 ELF，自动拒绝区域超限、特殊节错位和镜像越界。

### 性能与布局测试方法

- 固定芯片、工具链、时钟、Flash wait-state、Cache / MPU 和测试负载。
- 对每个构建保存链接脚本、map、ELF、编译参数和工具链版本。
- 记录 Flash、静态 RAM、专用区域、启动复制时间、周期数和栈水位。
- 用 map、ELF、烧录文件和调试器地址交叉验证装载与运行地址。
- 对每次脚本改动执行冷启动、Bootloader 跳转、异常处理和 DMA 回归。

### 进阶方向

- GNU ld 的脚本表达式、符号、`MEMORY` 与 `SECTIONS` 高级用法。
- ELF program header、节到段映射、LMA / VMA 和重定位。
- 多镜像安全启动、A/B 升级和镜像打包。
- MPU、Cache、DMA 一致性和 TCM 分区。
- 链接 map 自动分析、代码尺寸预算和内存布局 CI。
- C++ 运行库初始化、异常展开与定制启动流程。