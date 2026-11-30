
本课以 **C11/C17、典型 MCU/RTOS 工程**为基础，重点讨论 `const` 的类型语义、接口契约、存储布局、优化边界及其与 DMA、MMIO、并发机制的协作。

**核心判断：`const` 限制的是通过特定类型的左值修改对象。对象是否真正不可修改、位于什么存储器、能否被其他执行上下文改变，需要分别判断。**

## 1. 学习目标

### 理解

- 区分**对象定义为 const**与**通过指向 const 的指针访问对象**。
- 理解 `const`、常量表达式、Flash 存储、硬件写保护之间的区别。
- 理解 `const` 与别名、链接属性、编译器优化之间的关系。

### 掌握

- 正确声明复杂指针、结构体成员、数组参数和函数指针表。
- 设计具有明确读写权限的驱动接口。
- 处理 `const` 与 `volatile`、`restrict`、DMA、RTOS 同步机制的组合。

### 精通

- 通过 ELF、链接脚本、启动代码和反汇编，判断 const 对象的实际布局与访问成本。
- 识别强制转换去掉 const、多级指针转换、异步接口生命周期等隐蔽缺陷。

### 能够设计

- 设计 Flash 常量配置与 RAM 运行状态分离的驱动架构。
- 设计具备边界检查、所有权说明和生命周期约束的只读数据接口。
- 设计支持 MPU 保护、版本校验和并发更新的配置发布机制。

## 2. 前置要求

### 知识要求

- C 对象、左值、存储期、作用域、链接属性。
- 指针、数组退化、结构体及函数指针。
- MCU 地址空间、Flash、SRAM、Cache 和 DMA 基础。
- ELF 常见段：`.text`、`.rodata`、`.data`、`.bss`。
- 启动代码中的数据复制和零初始化流程。

### 技能要求

- 能阅读链接脚本和 map 文件。
- 能使用 `objdump`、`readelf`、`nm` 或工具链等效工具。
- 能检查编译器诊断和优化后汇编。
- 能区分编译期约束、运行时保护和硬件访问权限。

## 3. 技术概述

### 3.1 四个容易混淆的概念

```
#include <stdint.h>

const uint32_t limit = 100U;
```

这个声明可以从四个层面分析：

|层面|可以得出的结论|不能直接得出的结论|
|---|---|---|
|类型系统|`limit` 是 const 限定对象，不能合法地修改|不代表它是 C 整数常量表达式|
|存储布局|工具链可能将其放入只读节|C 标准不保证它位于 Flash|
|优化|编译器可能传播其初始值|不保证对象一定没有存储空间|
|硬件保护|无直接保证|不代表 MPU、MMU 或总线禁止写入|

**语言不可修改、编译器可推导、链接到只读区、硬件禁止写入，是四件不同的事。**

### 3.2 const 对象与只读访问视图

```
uint32_t mutable_value = 10U;
const uint32_t immutable_value = 20U;

const uint32_t *view = &mutable_value;
```

- `immutable_value`：对象本身定义为 const。
- `view`：不能通过 `*view` 修改目标，但目标 `mutable_value` 仍可通过其他合法路径修改。

```
mutable_value = 30U; /* 合法，view 随后可以读到 30 */
```

因此，`const T *` 更准确的解释是：

> **通过此指针访问时，不允许直接修改目标对象。**

它不自动建立全局不可变性，也不提供并发一致性。

### 3.3 主要工程用途

1. 限制接口对输入数据的修改权限。
2. 将配置、协议表、查找表与运行状态分离。
3. 提升类型检查能力。
4. 配合链接脚本降低 SRAM 占用。
5. 建立稳定的只读配置与行为描述表。

## 4. 核心特性横向对比

|写法|是否创建对象|类型检查|能否用于 C 整数常量表达式|存储位置|典型用途|
|---|---|---|---|---|---|
|`#define N 16`|否|宏本身无对象类型|展开后满足条件即可|无独立存储要求|条件编译、预处理常量|
|`enum { N = 16 };`|否|枚举常量具有语言规定的类型|是|无独立存储要求|数组长度、状态编号|
|`const uint32_t n = 16U;`|是|是|**在 C11/C17 中不是**|由实现和链接决定|带类型只读对象|
|`static const uint8_t table[]`|是|是|数组对象本身不是|常见为只读节|查找表、固定协议数据|
|`const T *p`|指针对象|是|否|目标可能位于 RAM 或 Flash|只读访问接口|
|`T * const p`|指针对象|是|否|由存储期和链接决定|固定指针绑定|
|`const volatile T *p`|指针对象|是|否|常用于设备映射|软件只读、硬件可变状态|
|MPU 只读区域|无对应 C 对象声明要求|不提供 C 类型检查|不适用|由硬件配置|运行时写保护|

**C 与 C++ 在常量表达式、文件作用域 const 默认链接属性等方面存在差异，不要直接移植结论。**

## 5. 底层原理与功能特性深度解析

### 5.1 对象定义为 const：写入属于未定义行为

```
#include <stdint.h>

static const uint32_t g_limit = 100U;

void invalid_update(void)
{
    uint32_t *p = (uint32_t *)&g_limit;
    *p = 200U; /* 未定义行为 */
}
```

强制转换只改变表达式类型，**不会改变对象最初定义时的 const 属性**。

运行结果可能包括：

- Flash 写入无效或触发总线异常；
- RAM 中的物理内容变化，但优化后的代码仍使用旧常量；
- 编译器依据未定义行为作出其他优化。

不能通过“当前板子能写进去”证明这种代码正确。

相反，下面的对象最初并不是 const：

```
#include <stdint.h>

void update_mutable_object(void)
{
    uint32_t value = 10U;
    const uint32_t *view = &value;

    /*
     * 语言层面：目标本来就是可修改对象，
     * 恢复到兼容的可写指针后修改不因 const 本身而成为 UB。
     * 工程上仍建议直接使用原有可写指针。
     */
    uint32_t *writer = (uint32_t *)view;
    *writer = 20U;
}
```

**是否允许修改，最终要追溯目标对象的定义，而不是只看当前指针的类型。**

### 5.2 指针限定符：分别约束指针和目标

```
#include <stdint.h>

void pointer_qualifiers(void)
{
    uint32_t a = 1U;
    uint32_t b = 2U;

    const uint32_t *p1 = &a;
    p1 = &b;       /* 合法：指针可改 */
    /* *p1 = 3U; */ /* 非法：不能经此路径写目标 */

    uint32_t * const p2 = &a;
    *p2 = 3U;      /* 合法：目标可改 */
    /* p2 = &b; */ /* 非法：指针不可重新绑定 */

    const uint32_t * const p3 = &a;
    /* p3 = &b; */  /* 非法 */
    /* *p3 = 4U; */ /* 非法 */
}
```

工程建议：

- 输入缓冲区：`const uint8_t *data`。
- 输出缓冲区：`uint8_t *data`。
- 固定只读表指针：`const table_t * const table`。
- 普通函数形参很少需要在声明中强调顶层 const。

### 5.3 函数参数的顶层 const 不构成调用方契约

```
int parse_value(const char * const text);
```

这里：

- `const char`：约束通过 `text` 修改字符，属于接口的重要信息。
- 指针本身的 `const`：仅限制函数定义中对参数副本重新赋值。

以下两个函数声明的参数类型在函数类型兼容性判断中等价：

```
int parse_value(const char *text);
int parse_value(const char * const text);
```

常用风格：

```
/* 头文件 */
int parse_value(const char *text);

/* 源文件：若团队需要，可限制局部参数重新绑定 */
int parse_value(const char * const text)
{
    /* 示例：真实解析逻辑应检查格式与数值范围 */
    return (text != NULL) ? 0 : -1;
}
```

同理，`void f(const uint32_t value)` 不能限制调用者变量；参数是值拷贝。

### 5.4 结构体 const 是浅层的

```
#include <stddef.h>
#include <stdint.h>

typedef struct {
    uint8_t *buffer;
    size_t capacity;
} mutable_buffer_t;

void modify_through_member(const mutable_buffer_t *view)
{
    if ((view != NULL) &&
        (view->buffer != NULL) &&
        (view->capacity > 0U)) {
        view->buffer[0] = 0x5AU; /* 合法 */
    }
}
```

`view` 所指结构体不能通过该路径修改，但 `buffer` 指向的对象没有自动变成 const。

需要只读视图时，应单独建模：

```
typedef struct {
    const uint8_t *data;
    size_t size;
} byte_view_t;
```

**C 没有自动递归的深 const；指针成员的目标权限必须逐层表达。**

### 5.5 为什么 `T **` 不能隐式转为 `const T **`

下面的转换不安全：

```
int *p = NULL;

/* 违反类型约束，需要编译器诊断 */
const int **pp = &p;
```

如果允许它，就可能通过 `pp` 把一个真正 const 对象的地址写进 `p`，之后再通过 `p` 修改该对象。

正确处理通常是重新设计输出接口：

```
#include <stddef.h>
#include <stdint.h>
#include <stdbool.h>

static const uint8_t g_signature[] = { 0xA5U, 0x5AU };

bool signature_get(const uint8_t **out_data, size_t *out_size)
{
    if ((out_data == NULL) || (out_size == NULL)) {
        return false;
    }

    *out_data = g_signature;
    *out_size = sizeof g_signature;
    return true;
}

void signature_use(void)
{
    const uint8_t *data = NULL;
    size_t size = 0U;

    if (!signature_get(&data, &size)) {
        return;
    }

    /* data 为只读借用视图，有效期覆盖整个程序运行期 */
}
```

**单级指针允许增加目标限定符，不代表多级指针可以机械地照搬。**

### 5.6 `const` 不是 C11/C17 的整数常量表达式

```
#include <stdint.h>

static const uint32_t g_channels = 8U;

/* 文件作用域：C11/C17 中不能据此定义固定长度数组 */
/* static uint8_t samples[g_channels]; */

enum {
    CHANNEL_COUNT = 8
};

static uint8_t samples[CHANNEL_COUNT];
```

同样：

```
/* case g_channels: */ /* 不是合法的整数常量表达式 */
```

在块作用域中，使用 const 变量作为数组长度可能形成 VLA，是否支持还取决于工具链。

对于 MCU 项目：

- 固定数组长度优先使用枚举常量或合适的宏。
- 避免因误用 const 意外引入 VLA 和动态栈占用。
- C23 新增机制需单独评估，不能直接用于 C11/C17 工程。

### 5.7 文件作用域 const 在 C 中默认具有外部链接

头文件：

```
#ifndef DEVICE_LIMITS_H
#define DEVICE_LIMITS_H

#include <stdint.h>

extern const uint32_t g_device_max_rate;

#endif
```

源文件：

```
#include "device_limits.h"

const uint32_t g_device_max_rate = 1000000U;
```

只在本源文件使用时：

```
static const uint32_t g_retry_limit = 3U;
```

不要在公共头文件直接定义：

```
/* 多个翻译单元包含时，可能产生多重定义 */
const uint32_t g_device_max_rate = 1000000U;
```

头文件中的 `static const` 虽可避免外部符号冲突，但可能为多个翻译单元创建不同对象；实际是否合并或删除取决于优化和链接。

### 5.8 `const volatile`：软件只读，硬件可变

```
#include <stdint.h>

typedef struct {
    const volatile uint32_t STATUS;
    volatile uint32_t CONTROL;
} device_regs_t;

static inline uint32_t device_status_read(const device_regs_t *regs)
{
    return regs->STATUS;
}
```

- `const`：阻止软件通过该成员写入状态寄存器。
- `volatile`：要求按实现约定执行相应访问，不能把它当普通不变内存。

实际使用仍须验证：

- 结构体偏移；
- 访问宽度与对齐；
- 读副作用；
- 设备内存属性；
- 屏障要求。

**`const volatile` 允许读到不同的值，二者没有矛盾。**

### 5.9 `const` 与 `restrict`：读写权限和别名契约不同

```
#include <stddef.h>
#include <stdint.h>

void samples_copy(uint16_t * restrict dst,
                  const uint16_t * restrict src,
                  size_t count)
{
    for (size_t i = 0U; i < count; ++i) {
        dst[i] = src[i];
    }
}
```

接口前提：

- 两个范围均包含至少 `count` 个有效元素；
- 本次访问涉及的源、目标区域不重叠；
- 不存在冲突的并发访问。

`const` 表达源数据访问权限；`restrict` 提供特定执行范围内的别名约束。违反 `restrict` 契约可能导致未定义行为。

**不能因为源指针是 const，就推断它不会与目标缓冲区重叠。**

### 5.10 const 与优化：可读并不意味着可缓存

```
int observe_change(const int *view, int *writer)
{
    int before = *view;
    *writer = 7;
    return *view - before;
}
```

`view` 和 `writer` 可以指向同一个普通 `int` 对象。编译器不能仅凭 `const int *` 就认定第二次读取结果不变。

优化能力来自：

- 对象自身确实定义为 const；
- 初始化值可见；
- 别名和逃逸分析；
- LTO；
- 存储与硬件访问属性。

## 6. 性能量化分析

### 6.1 测量声明与分析基线

这里没有连接目标板，因此**不将估算结果标为实测数据**。

以下以一个明确的测试配置说明量化方法：

- Cortex-M4，主频 **100 MHz**；
- 32 位指针；
- GCC，`-O2`；
- 固定表长 **1024**；
- 元素类型为 `uint16_t`；
- Flash/SRAM 访问时间与启动复制速度由实测填入。

### 6.2 SRAM 与镜像占用

```
uint16_t writable_table[1024] = { 1U, 2U, 3U };
static const uint16_t readonly_table[1024] = { 1U, 2U, 3U };
```

假设对象被保留，并采用常见的 Flash 执行布局：

|对象|SRAM 占用|Flash 中的数据占用|启动复制|
|---|---|---|---|
|非零初始化可写表，位于 `.data`|**2048 B**|通常约 **2048 B** 初始镜像|通常需要|
|只读表，直接位于 Flash|**0 B**|**2048 B**|不需要|
|只读表，运行地址位于 SRAM|**2048 B**|通常 **2048 B** 装载镜像|通常需要|

不计节对齐、压缩、链接优化及元数据。

若系统 SRAM 为 64 KiB，第一种切换到第二种的 SRAM 节省比例：

204864×1024×100%=3.125%64×10242048​×100%=3.125%

收益来自**布局改变**，并非 const 关键字固有的存储规则。

### 6.3 启动时间收益

如果实测启动复制吞吐为 BcopyBcopy​：

Tcopy≈NBcopyTcopy​≈Bcopy​N​

例如，仅作计算演示，假设吞吐为 **20 MB/s**：

T=204820×106=102.4 μsT=20×1062048​=102.4 μs

将该表直接留在 Flash，可省去这部分复制工作；固定开销另计。

### 6.4 热路径查表成本

设：

- 每次处理进行 KK 次查表；
- Flash 比 SRAM 每次有效读取多 ΔCΔC 周期；
- 主频为 ff。

则：

ΔT≈KΔCfΔT≈fKΔC​

假设 K=1024K=1024、ΔC=2ΔC=2、f=100 MHzf=100 MHz：

ΔT≈20.48 μsΔT≈20.48 μs

这是**条件模型**。实际结果受 Flash 加速器、Cache、总线竞争、指令与数据取指冲突影响，必须测量。

### 6.5 const 指针不会增加对象尺寸

在 32 位指针 ABI 下：

|类型|典型尺寸|
|---|---|
|`uint8_t *`|4 B|
|`const uint8_t *`|4 B|
|`uint8_t * const`|4 B|
|`const uint8_t * const`|4 B|

限定符通常没有额外运行时表示。

### 6.6 实测方法

1. 固定工具链、优化选项、主频、Cache 和 Flash 等待周期。
2. 分别测试 Flash 表与 SRAM 表。
3. 从运行时输入生成索引，防止整个计算被常量折叠。
4. 将结果送入可观察输出，避免死代码删除。
5. 使用周期计数器测量并扣除计时框架开销。
6. 检查反汇编，确认实际存在目标加载指令。
7. 分别记录冷 Cache、热 Cache、DMA 并发和中断干扰条件。

**不要为了保留基准代码而把整张表改成 volatile，这会改变被测访问语义。**

## 7. 应用场景选型指南

### 7.1 纯文本决策流程图

```
需要表达什么约束？
├─ 编译期整数常量
│  ├─ 需要预处理器参与：宏
│  └─ 数组长度、case、固定编号：枚举常量或合适的宏
├─ 接口只读取输入
│  └─ const T *，并说明长度、有效期和并发修改规则
├─ 对象初始化后不应修改
│  ├─ 编译期固定：const 对象
│  └─ 运行时初始化：私有可写存储 + const 访问接口
├─ 指针绑定不应改变
│  └─ T * const
├─ 软件不能写、硬件可能改变
│  └─ const volatile T
└─ 必须阻止所有写入
   ├─ C 类型约束：const
   ├─ CPU 运行时保护：MPU/MMU
   └─ DMA/其他总线主设备：检查其独立访问保护
```

### 7.2 典型场景

|需求|方案|理由|
|---|---|---|
|CRC 固定查找表|`static const` + 布局验证|减少可写状态，可能节省 SRAM|
|编译期缓冲区长度|枚举常量|满足整数常量表达式要求|
|报文解析输入|`const uint8_t *` + 长度|防止解析器直接改写输入|
|高频控制查表|const 数据 + SRAM/TCM 布局评估|兼顾不可变接口与确定性延迟|
|启动后固定的校准参数|私有 RAM + const getter + 发布协议|数据来源在运行时，不能直接修改真正 const 对象|
|只读状态寄存器|`const volatile`|限制写入并保留硬件读取语义|
|安全配置页|const 接口 + MPU + 完整性校验|类型约束、写保护、损坏检测分别覆盖|

## 8. 工程最佳实践

### 8.1 设计原则

**将配置、状态、缓冲区所有权分开。**

```
#include <stddef.h>
#include <stdint.h>

typedef struct {
    uint32_t baud_rate;
    uint16_t mtu;
    uint8_t retry_limit;
} link_config_t;

typedef struct {
    const link_config_t *config;
    uint32_t tx_count;
    uint32_t error_count;
} link_t;
```

`config` 不因被引用就获得永久生命周期；它必须在 `link_t` 使用期间持续有效。

### 8.2 选型决策矩阵

|设计需求|类型层方案|必须补充的机制|
|---|---|---|
|防止函数直接修改输入|`const T *`|边界检查、生命周期说明|
|固定配置、可变状态|const 配置指针 + 可写状态|初始化校验|
|运行时构建只读配置|私有可写对象 + const getter|发布时机、同步、写权限收敛|
|防止任意 CPU 写入|const + 只读区域|MPU/MMU 配置|
|异步 DMA 发送|`const void *` 接口|DMA 可达性、Cache、完成前生命周期|
|多线程共享不可变快照|const 视图|安全发布、版本回收或锁|

### 8.3 工业级编码规范

- 输入指针默认考虑 `const`，输出指针保持可写。
- 禁止无说明地移除 const。
- 公共常量使用 **头文件 `extern const`、单个源文件定义**。
- 不返回自动存储期对象的地址。
- 只读表使用无符号、定宽类型表达硬件格式。
- 头文件中避免放置大型 `static const` 表。
- 给借用指针写明有效期、并发规则与所有权。
- 使用工具链支持的限定符诊断；GCC 可评估 `-Wcast-qual`、`-Wwrite-strings`。
- 位于特殊段的对象必须核对加载地址、运行地址及启动处理。
- 不把 const 当作密码、密钥或固件内容的保密机制。

## 9. 常见错误与避坑指南

### 9.1 错误一：强制去掉 const 修改真正 const 对象

错误代码：

```
static const uint32_t rate = 1000U;

void set_rate(uint32_t value)
{
    *(uint32_t *)&rate = value;
}
```

**根因：** 对象定义为 const，强制转换不能改变其属性。

正确实现：

```
static uint32_t g_rate = 1000U;

bool rate_set(uint32_t value)
{
    if ((value < 100U) || (value > 1000000U)) {
        return false;
    }

    g_rate = value;
    return true;
}
```

这里假设单线程访问；并发更新需增加同步。

**风险影响：** 未定义行为、总线异常、优化后结果不一致。

### 9.2 错误二：认为 const 结构体会保护指针目标

错误代码：

```
typedef struct {
    uint8_t *data;
} packet_t;

void inspect(const packet_t *packet)
{
    packet->data[0] = 0U; /* 类型系统允许 */
}
```

**根因：** const 不递归传播到指针成员指向的对象。

正确实现：

```
typedef struct {
    const uint8_t *data;
    size_t size;
} packet_view_t;

bool packet_first(const packet_view_t *packet, uint8_t *out)
{
    if ((packet == NULL) || (out == NULL) ||
        (packet->data == NULL) || (packet->size == 0U)) {
        return false;
    }

    *out = packet->data[0];
    return true;
}
```

**风险影响：** 接收缓冲区被意外改写、协议校验失败。

### 9.3 错误三：在 C 中用 const 对象定义固定数组长度

错误代码：

```
const unsigned count = 16U;
static uint8_t buffer[count];
```

**根因：** C11/C17 的 const 对象不是整数常量表达式。

正确实现：

```
enum {
    BUFFER_SIZE = 16
};

static uint8_t buffer[BUFFER_SIZE];
```

**风险影响：** 编译失败，或块作用域下形成非预期 VLA，增加栈风险。

### 9.4 错误四：在公共头文件定义外部常量

错误代码：

```
/* settings.h */
const uint32_t max_rate = 1000000U;
```

**根因：** C 文件作用域的该定义默认具有外部链接。

正确实现：

```
/* settings.h */
extern const uint32_t max_rate;

/* settings.c */
const uint32_t max_rate = 1000000U;
```

**风险影响：** 多重定义、构建行为依赖工具链或构建配置。

### 9.5 错误五：返回局部只读数组的地址

错误代码：

```
const uint8_t *header_get(void)
{
    const uint8_t header[] = { 0xAAU, 0x55U };
    return header;
}
```

**根因：** const 不改变自动存储期，函数返回后对象生命周期结束。

正确实现：

```
static const uint8_t g_header[] = { 0xAAU, 0x55U };

bool header_get(const uint8_t **data, size_t *size)
{
    if ((data == NULL) || (size == NULL)) {
        return false;
    }

    *data = g_header;
    *size = sizeof g_header;
    return true;
}
```

**风险影响：** 悬空指针、随机报文内容、难以复现的故障。

### 9.6 错误六：异步接口接受 const，因此调用后就能修改或释放

错误代码：

```
void send_message(void)
{
    uint8_t local[] = { 1U, 2U, 3U };

    dma_send_async(local, sizeof local);
    /* 函数返回，但 DMA 可能尚未读取完毕 */
}
```

**根因：** `const void *` 只约束接口的访问权限，不代表驱动已经复制数据。

正确实现：明确选择以下一种契约。

- 同步发送：返回时不再使用缓冲区。
- 复制型异步发送：驱动复制到自己拥有的存储。
- 借用型异步发送：完成回调前，调用者保持缓冲区有效且内容不变。

复制型接口示例：

```
/*
 * 成功返回前已复制数据，调用者之后可修改或释放源缓冲区。
 * 驱动内部必须保证容量、并发和队列满处理。
 */
int tx_submit_copy(const uint8_t *data, size_t size);
```

**风险影响：** DMA 读取失效栈、发送内容被覆盖、数据泄漏。

## 10. 多机制组合使用方案

### 10.1 配置、行为、状态分离架构

```
固定配置：static const config
           │
           ▼
驱动实例：const config * + 可写运行状态
           │
           ├─ const 操作表：固定行为入口
           ├─ const 输入视图：限制写权限
           ├─ 临界区/互斥量：保护并发状态
           └─ 平台后端：处理 MMIO、DMA、Cache 与超时
```

### 10.2 完整同步驱动框架

下面框架使用调用者提供的静态或自动存储，不动态分配资源。并发访问由调用方串行化。

后端 `write` 必须满足：**返回前停止使用输入缓冲区，并执行有限超时**。

```
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

typedef enum {
    PORT_OK = 0,
    PORT_EINVAL,
    PORT_ESTATE,
    PORT_ETIMEOUT,
    PORT_EIO
} port_status_t;

typedef port_status_t (*port_write_fn)(
    void *context,
    const uint8_t *data,
    size_t size,
    uint32_t timeout_ms);

typedef struct {
    port_write_fn write;
} port_ops_t;

typedef struct {
    const port_ops_t *ops;
    void *context;
    size_t max_frame_size;
    uint32_t timeout_ms;
} port_config_t;

typedef struct {
    const port_config_t *config;
    uint32_t completed_frames;
    uint32_t failed_frames;
    bool initialized;
} port_t;

static void counter_increment_saturated(uint32_t *value)
{
    if (*value < UINT32_MAX) {
        ++(*value);
    }
}

port_status_t port_init(port_t *port,
                        const port_config_t *config)
{
    if (port == NULL) {
        return PORT_EINVAL;
    }

    /* 契约：不能对正在运行或被并发使用的实例调用 init。 */
    *port = (port_t){ 0 };

    if ((config == NULL) ||
        (config->ops == NULL) ||
        (config->ops->write == NULL) ||
        (config->max_frame_size == 0U) ||
        (config->timeout_ms == 0U)) {
        return PORT_EINVAL;
    }

    /*
     * config、ops 和 context 的生命周期必须覆盖驱动使用期。
     * config 与 ops 在此期间不得被其他访问路径修改。
     */
    port->config = config;
    port->initialized = true;

    return PORT_OK;
}

port_status_t port_write(port_t *port,
                         const uint8_t *data,
                         size_t size)
{
    if (port == NULL) {
        return PORT_EINVAL;
    }

    if (!port->initialized) {
        return PORT_ESTATE;
    }

    if (((data == NULL) && (size != 0U)) ||
        (size > port->config->max_frame_size)) {
        return PORT_EINVAL;
    }

    if (size == 0U) {
        return PORT_OK;
    }

    port_status_t status = port->config->ops->write(
        port->config->context,
        data,
        size,
        port->config->timeout_ms);

    if (status == PORT_OK) {
        counter_increment_saturated(&port->completed_frames);
    } else {
        counter_increment_saturated(&port->failed_frames);
    }

    return status;
}

port_status_t port_deinit(port_t *port)
{
    if (port == NULL) {
        return PORT_EINVAL;
    }

    /*
     * 后端资源归调用者所有，此处只解除绑定。
     * 调用前必须保证没有正在执行的 port_write。
     */
    *port = (port_t){ 0 };
    return PORT_OK;
}
```

这套框架中的 const 分别承担：

|位置|作用|
|---|---|
|`const uint8_t *data`|后端不能经此指针直接改写发送数据|
|`const port_ops_t *ops`|驱动不能经此路径修改操作表|
|`const port_config_t *config`|驱动不能经此路径修改配置|
|`void *context`|后端运行状态仍然可变|

**只读配置不等于整个实例线程安全。** 统计字段、外设状态和 `context` 仍需明确并发策略。

## 11. 工业级实际案例分析

以下是具有真实工程约束的典型工业场景设计，不声称来自某个已验证的客户项目。

### 11.1 电机控制：标定查找表与实时访问

**需求：**

- 每次控制周期查询固定校准表；
- 降低 SRAM 占用；
- 满足控制环最坏执行时间。

**架构设计：**

- 表本身定义为 `static const`。
- 默认留在 Flash。
- 如果实测 Flash 争用导致超时，再评估 SRAM/TCM 运行布局。
- 配置与实时运行状态分离。

核心代码：

```
#include <stddef.h>
#include <stdint.h>
#include <stdbool.h>

static const uint16_t g_current_limit_ma[] = {
    1200U, 1150U, 1080U, 980U
};

bool current_limit_get(size_t temperature_band, uint16_t *out_ma)
{
    const size_t count =
        sizeof g_current_limit_ma / sizeof g_current_limit_ma[0];

    if ((out_ma == NULL) || (temperature_band >= count)) {
        return false;
    }

    *out_ma = g_current_limit_ma[temperature_band];
    return true;
}
```

**设计要点：**

- 查表超界不能返回未定义数据。
- 超出标定温度范围后的降额或停机，由上层安全策略决定。
- 将 const 表移到 RAM 应通过链接与启动复制完成，不能写入真正 const 对象进行“初始化”。
- LUT 的内存位置按最坏时延选，不只看平均值。

### 11.2 工业通信：零拷贝解析器

**需求：**

- 不修改接收帧；
- 不动态分配；
- 解析后返回负载视图；
- 处理恶意或损坏的长度字段。

设帧格式为：2 字节大端负载长度，后跟负载。

```
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

typedef struct {
    const uint8_t *data;
    size_t size;
} payload_view_t;

bool frame_parse(const uint8_t *frame,
                 size_t frame_size,
                 payload_view_t *out)
{
    if (out == NULL) {
        return false;
    }

    *out = (payload_view_t){ 0 };

    if ((frame == NULL) || (frame_size < 2U)) {
        return false;
    }

    const size_t payload_size =
        ((size_t)frame[0] << 8U) | (size_t)frame[1];

    /* 先减后比较，避免长度相加的溢出问题。 */
    if (payload_size != (frame_size - 2U)) {
        return false;
    }

    out->data = frame + 2U;
    out->size = payload_size;
    return true;
}
```

**设计要点：**

- `out` 是可写结果；`out->data` 指向只读借用数据。
- 视图不会延长接收缓冲区生命周期。
- DMA 重新使用缓冲区前，消费者必须结束使用或复制数据。
- const 不能阻止 DMA 或另一个线程覆盖原始帧。

### 11.3 安全控制器：启动校准后发布只读配置

**需求：**

- 参数来自 EEPROM；
- 启动时校验；
- 系统进入运行态后不再修改；
- 多模块读取同一份配置。

```
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

typedef struct {
    uint32_t sample_rate_hz;
    uint16_t current_limit_ma;
} calibration_t;

static calibration_t g_calibration;
static bool g_calibration_ready;

bool calibration_boot_init(const calibration_t *candidate)
{
    /*
     * 仅允许在启动阶段、调度器和相关中断启动前调用。
     * 本函数不提供运行期并发更新能力。
     */
    if (g_calibration_ready ||
        (candidate == NULL) ||
        (candidate->sample_rate_hz < 100U) ||
        (candidate->sample_rate_hz > 20000U) ||
        (candidate->current_limit_ma == 0U) ||
        (candidate->current_limit_ma > 10000U)) {
        return false;
    }

    g_calibration = *candidate;
    g_calibration_ready = true;
    return true;
}

const calibration_t *calibration_get(void)
{
    return g_calibration_ready ? &g_calibration : NULL;
}
```

**设计要点：**

- 后台存储是可写对象，因为初始化来自运行时。
- getter 返回 const 访问视图，限制使用模块的直接修改。
- 若要运行期更新，必须设计同步与旧版本回收。
- 若要硬件保护，应把数据放到独立 MPU 区域，初始化完成后设为只读。
- MCU 的 CPU MPU 通常不能据此推断 DMA 也受到同样保护。

## 12. 高频问题深度答疑

### 12.1 const 一定放在 Flash 吗？

**不一定。**

C 标准没有 Flash 概念。常见工具链将静态存储期 const 对象放入 `.rodata`，但该节运行在哪个地址由链接脚本决定。

此外：

- 自动存储期 const 对象可能在栈上；
- 优化后可能没有独立存储；
- 取地址或外部可见性可能要求实际对象存在；
- RAM 执行系统可能将只读数据一起搬入 RAM。

必须结合 **ELF 节、VMA/LMA、map 文件和启动代码**判断。

### 12.2 const 能让函数变成纯函数吗？

不能。

```
int calculate(const int *input);
```

函数仍可能：

- 修改全局变量；
- 访问外设；
- 分配资源；
- 修改其他指针指向的对象；
- 通过别名修改 `input` 所指的普通对象。

`const` 只表达局部类型权限，不等于无副作用。

### 12.3 const 配置如何在运行时更新？

不要修改真正 const 对象。

可选方案：

|方案|适合场景|代价|
|---|---|---|
|互斥锁保护单份可写配置|更新低频、读写都可阻塞|锁开销和优先级问题|
|原子标量字段|独立参数|多字段一致性需要额外设计|
|不可变新版本 + 安全发布|读多写少|生命周期与回收复杂|
|启动初始化后固定|运行期不更新|灵活性受限|

发布 const 指针并不自动安全。若采用 C11 原子指针，release/acquire 可以建立发布顺序，但**不会自动回收旧对象，也不会防止旧版本过早复用**。

### 12.4 `const char *` 和字符串字面量有什么关系？

在 C 中，字符串字面量的类型是字符数组，但尝试修改它是未定义行为。

```
const char *name = "motor"; /* 推荐：只读访问 */

/* 类型在 C 中可能被接受，但写入字面量非法 */
char *bad = "motor";
/* bad[0] = 'M'; */ /* 未定义行为 */

char editable[] = "motor";
editable[0] = 'M';          /* 合法：独立可写数组 */
```

因此应避免把字符串字面量暴露成可写接口。

### 12.5 DMA 能直接发送 const 数据吗？

取决于 DMA 能否访问其实际存储位置。

要确认：

- Flash、TCM、外部存储是否处于 DMA 可达地址空间；
- 对齐和传输宽度；
- Cache 一致性；
- 数据在完成前的生命周期；
- Flash 编程/擦除期间能否被 DMA 读取。

`const` 本身不提供这些能力。

如果旧驱动以 `uint8_t *` 接受纯发送数据，应优先修正驱动接口。只能包装时，要核实它确实不写入，并把必要的转换限制在适配层。

### 12.6 为什么操作表常用 `static const`？

```
typedef struct {
    int (*start)(void *context);
    int (*stop)(void *context);
} device_ops_t;

static const device_ops_t g_ops = {
    .start = backend_start,
    .stop = backend_stop
};
```

好处：

- 初始化完整；
- 通过正常类型访问无法改写回调成员；
- 常见布局下可放入只读区；
- 消除运行时逐项填表过程。

但这不是完整控制流保护。越界写、错误链接布局或缺失硬件保护仍可能破坏表或相关对象。

## 13. 课程核心总结

### 13.1 核心要点

1. **真正 const 对象不可修改，强制去限定符后写入仍是未定义行为。**
2. **`const T *` 提供只读访问路径，不保证目标全局不可变。**
3. **const 不递归保护指针成员指向的对象。**
4. **C11/C17 的 const 对象不是整数常量表达式。**
5. **const 不保证 Flash 布局，也不提供 MPU 写保护。**
6. **const 不提供线程同步、DMA 一致性或生命周期管理。**
7. **配置、状态、所有权和同步应分别建模。**

### 13.2 性能排序的适用边界

不能建立“const 一定更快”的通用排序。

在地址、访问属性和优化结果相同的情况下：

**经 `T *` 与 `const T *` 读取，可能生成完全相同的机器指令。**

对于具体查表场景：

- 被常量折叠的表达式：可能不发生数据加载。
- 实际加载：由存储位置、Cache、总线和访问模式决定。
- `restrict` 带来的收益：取决于别名分析和循环优化。
- Flash 表与 SRAM 表：必须以目标平台实测决定。

### 13.3 通用选型结论

- 固定数据：const 对象。
- 只读输入：`const T *`。
- 编译期整数：枚举常量或宏。
- 运行时初始化后只读：私有可写存储 + const 接口。
- 真正运行时防写：硬件保护。
- 并发和 DMA：独立设计同步、一致性与所有权。

## 14. 快速参考速查表

### 14.1 场景选型表

|场景|推荐写法或机制|
|---|---|
|本文件固定查找表|`static const T table[]`|
|跨源文件共享常量|`extern const` 声明 + 单处定义|
|固定数组长度|`enum { COUNT = ... };`|
|输入字节缓冲区|`const uint8_t *data, size_t size`|
|输出缓冲区|`uint8_t *data, size_t capacity`|
|固定指针绑定|`T * const p`|
|固定只读目标绑定|`const T * const p`|
|只读硬件寄存器|`const volatile T`|
|不重叠复制输入|`const T * restrict src`，并明确契约|
|运行期配置快照|const 视图 + 安全发布和回收|
|异步 DMA 输入|const 接口 + 完成前有效且不变|
|启动后硬件防写|独立区域 + MPU/MMU|

### 14.2 特性对比表

|能力|`const`|`volatile`|`restrict`|原子/锁|MPU/MMU|
|---|---|---|---|---|---|
|限制经该类型路径写入|是|否|否|否|按权限限制 CPU 访问|
|表达特殊可观察访问|否|是|否|按机制规定|否|
|提供别名契约|否|否|是|否|否|
|提供并发同步|否|否|否|是|否|
|自动管理对象生命周期|否|否|否|否|否|
|自动保证 DMA 一致性|否|否|否|否|否|
|保证存放 Flash|否|否|否|否|否|

## 15. 学习效果自检

- [ ]  能区分“对象定义为 const”和“通过 const 指针访问”。
- [ ]  能正确解释四种常见指针限定符组合。
- [ ]  能解释为什么 `const T *` 不代表目标不会变化。
- [ ]  能说明为什么 `T **` 不能直接转换为 `const T **`。
- [ ]  能识别结构体中的浅层 const。
- [ ]  能说明 C11/C17 中 const 与整数常量表达式的区别。
- [ ]  能正确组织跨翻译单元的 const 声明和定义。
- [ ]  能从 map 和 ELF 中确认只读表的加载地址与运行地址。
- [ ]  能设计只读借用视图的生命周期契约。
- [ ]  能识别异步 DMA 对 const 数据的存储和一致性要求。
- [ ]  能解释 const、原子、MPU 各自解决的问题。
- [ ]  能根据反汇编判断一次所谓的“const 优化”是否真实发生。

## 16. 实践与进阶路径

### 16.1 梯度实战任务

|阶段|任务|验收标准|
|---|---|---|
|1：类型与接口|重构一个解析器，输入全部采用只读视图|无去 const 转换；所有长度检查完整|
|2：链接与布局|构建 2 KiB 可写表与只读表|说明 SRAM、Flash、VMA/LMA 和启动复制差异|
|3：生命周期|实现同步发送和借用型异步发送|接口明确何时允许修改或释放源缓冲区|
|4：性能|对比 Flash、SRAM、TCM 查表|记录周期分布、反汇编及存储配置|
|5：架构|实现配置、操作表与状态分离的驱动|不动态修改操作表；错误路径完整|
|6：保护|启动初始化配置后开启 MPU 只读保护|正常读取成功；测试写入进入预期故障处理|
|7：并发|设计运行期配置更新机制|无半更新快照；旧版本生命周期明确|

### 16.2 性能测试方法

- 对相同算法只改变一个因素：限定符、布局或别名契约。
- 分别记录代码尺寸、SRAM、Flash、启动时间和运行周期。
- 对热路径关注**最大执行时间与高分位延迟**。
- 让测试输入来自运行期，防止被整体折叠。
- 使用反汇编确认循环、加载和间接调用是否仍然存在。
- 评估启用 LTO 前后，外部常量传播与只读表保留情况。
- 将 DMA 并发、Flash 擦写和 Cache 冷启动纳入实际系统测试。

### 16.3 进阶学习方向

- **C 类型系统**：限定符传播、兼容类型、多级指针。
- **优化与别名**：有效类型、严格别名、`restrict`、LTO。
- **链接与启动**：VMA/LMA、专用只读节、RAM/TCM 重定位。
- **并发配置**：release/acquire、不可变快照、对象回收。
- **硬件保护**：MPU/MMU、特权隔离、DMA 总线访问控制。
- **安全架构**：只读函数表、完整性校验、控制流保护。
- **标准演进**：C23 `constexpr` 与现有嵌入式工具链支持情况。