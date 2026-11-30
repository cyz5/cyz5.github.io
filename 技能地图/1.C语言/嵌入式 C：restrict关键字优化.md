
`restrict` 是 C99 引入的类型限定符，用于建立**指针访问的别名约束**，帮助编译器减少重复加载、调整访存顺序，并在适合的处理器上实现向量化。

它也是一个需要调用者履行的契约：**违反约束通常不会触发编译器诊断，而会导致未定义行为。**

本课基于 **C11/C17**，围绕缓冲区处理、DSP 内核、驱动数据通路和接口设计展开。性能部分明确区分**可计算的数据量、预期汇编变化与必须在目标板上验证的运行时间**。

## 1. 学习目标

### 理解

- 理解指针别名如何限制编译器优化。
- 理解 `restrict` 的作用依赖于**实际访问、对象是否被修改、访问路径和块执行范围**。
- 区分 `restrict`、`const`、严格别名规则、原子操作和内存屏障。

### 掌握

- 正确声明 `restrict` 指针参数及数组参数。
- 判断源、目标缓冲区的实际访问范围是否满足契约。
- 设计区分“不重叠处理”和“原地处理”的 API。
- 使用优化报告和反汇编验证收益。

### 精通

- 分析循环相关性、重复加载、运行时别名检查与向量化。
- 识别指针复制、多级指针、子区间重叠和嵌套作用域中的陷阱。
- 区分编译器能够利用的别名信息与硬件真实的数据一致性。

### 能够设计

- 设计带有明确长度、重叠、对齐、所有权和生命周期契约的数据处理接口。
- 设计通用入口与受限计算内核分离的架构。
- 根据实际处理器、编译器和访存瓶颈决定是否引入 `restrict`。

## 2. 前置要求

### 知识要求

- C 指针、数组、对象生命周期和作用域。
- `const`、`volatile`、定宽整数及整数转换。
- 未定义行为、有效类型和严格别名的基本概念。
- MCU Cache、DMA、RTOS 并发基础。
- 流水线、访存依赖和 SIMD 基础。

### 技能要求

- 能确认缓冲区长度及实际访问区间。
- 能查看反汇编与编译器优化报告。
- 能搭建不被死代码消除的性能测试。
- 能根据所有权判断其他任务、ISR、DMA 是否同时访问数据。

## 3. 技术概述

### 3.1 指针别名为什么限制优化

两个指针可能访问同一个对象：

```
#include <stdint.h>

uint32_t observe_alias(uint32_t *a, uint32_t *b)
{
    *a = 1U;
    *b = 2U;

    return *a;
}
```

如果 `a == b`，返回值必须为 `2`；否则为 `1`。

因此，在缺少更多信息时，编译器不能直接把最后一次读取替换成常量 `1`。

加入合法的 `restrict` 契约：

```
uint32_t observe_noalias(uint32_t * restrict a,
                        uint32_t * restrict b)
{
    *a = 1U;
    *b = 2U;

    return *a;
}
```

对于满足契约的调用，编译器可以推导最后结果为 `1`，省去一次加载。

```
uint32_t x;
uint32_t y;

uint32_t result = observe_noalias(&x, &y); /* 合法 */

/* observe_noalias(&x, &x); */ /* 实际访问违反契约 */
```

### 3.2 核心语义

以函数块中的受限指针 `p` 为例：

> 在相关块的一次执行中，如果通过基于 `p` 的表达式访问了某对象，并且该对象在这次执行中被修改，那么对该对象的相关访问必须遵守这条受限访问路径的要求。

工程判断需要保留三个关键词：

1. **实际访问**：仅传入某个地址，不代表已经违反约束。
2. **对象被修改**：纯只读对象允许通过多个入口读取。
3. **访问路径**：从同一受限指针派生的指针可以共同访问目标。

对于常见的“写目标、读源”数组内核，可将接口契约明确写成：

**目标实际写入范围，不得与独立源路径实际读取的范围重叠。**

这是便于审查的工程规则，完整语言规则还涉及声明关联的块、派生表达式和受限指针赋值。

### 3.3 作用边界

`restrict` 不提供：

- 运行时重叠检查；
- 原子性或互斥；
- 内存屏障；
- Cache 一致性；
- 指针对齐保证；
- 数组长度保证；
- DMA 所有权管理。

## 4. 核心特性横向对比

|机制|表达的主要信息|对优化的帮助|不解决的问题|
|---|---|---|---|
|`const T *p`|不能经该路径直接修改目标|限制本路径写入|其他路径可能修改目标|
|`T * restrict p`|特定执行范围内的受限访问契约|消除部分别名依赖|越界、并发、对齐|
|`volatile T *p`|特殊可观察访问|限制部分优化|原子性、缓存一致性|
|严格别名规则|不同类型访问对象的合法性|基于类型排除部分别名|同类型指针是否重叠|
|对齐信息|地址满足某种对齐|改善加载、存储和 SIMD|别名与长度|
|锁或临界区|共享数据访问同步|通常增加同步成本|不自动提供 restrict 契约|
|所有权设计|谁能读写、何时交接|使优化契约可验证|仍需正确编码与同步|

### 不同处理方案的工程差异

|方案|重叠支持|优化空间|典型用途|
|---|---|---|---|
|普通指针循环|按函数实际语义决定|编译器可能保守|通用入口|
|`restrict` 内核|调用者必须满足契约|较大|DSP、图像、块处理|
|原地专用接口|明确支持同一缓冲区|易分析|增益、滤波、变换|
|`memcpy`|不允许源目标范围重叠|通常高度优化|非重叠字节复制|
|`memmove`|允许重叠|可能需方向选择或临时策略|通用移动|

**普通指针参数不意味着函数自动支持任意重叠。是否支持由算法和接口定义决定。**

## 5. 底层原理与功能特性深度解析

### 5.1 减少跨写入的重复加载

```
#include <stdint.h>

uint32_t write_then_read(uint32_t * restrict out,
                         uint32_t * restrict other)
{
    *out = 10U;
    *other = 20U;

    return *out;
}
```

满足契约时，`*other` 的写入不能改变通过 `out` 访问的对象。

典型优化结果是：

```
写 out = 10
写 other = 20
直接返回 10
```

收益来自**推导访存之间没有相关性**。限定符本身不产生运行时指令。

### 5.2 循环别名与循环携带依赖

```
#include <stddef.h>
#include <stdint.h>

void add_u32(uint32_t *dst,
             const uint32_t *src,
             size_t count)
{
    for (size_t i = 0U; i < count; ++i) {
        dst[i] += src[i];
    }
}
```

当：

```
add_u32(buffer + 1U, buffer, count);
```

后一轮读取可能受到前一轮写入影响。编译器不能随意把多轮迭代并行执行。

不重叠内核：

```
/*
 * 前提：
 * 1. 两个范围各有 count 个有效 uint32_t 元素；
 * 2. 两个范围不重叠；
 * 3. 不存在冲突的并发访问；
 * 4. 无符号加法按模 2^32 计算。
 */
void add_u32_noalias(uint32_t * restrict dst,
                     const uint32_t * restrict src,
                     size_t count)
{
    for (size_t i = 0U; i < count; ++i) {
        dst[i] += src[i];
    }
}
```

编译器可能：

- 展开循环；
- 提前加载后续元素；
- 重排不同迭代的访问；
- 使用 SIMD；
- 省去运行时别名检查。

是否实际发生，取决于目标和优化选项。

### 5.3 两个只读 restrict 输入可以重叠

```
uint32_t dot_u32(const uint32_t * restrict a,
                 const uint32_t * restrict b,
                 size_t count)
{
    uint32_t sum = 0U;

    for (size_t i = 0U; i < count; ++i) {
        sum += a[i] * b[i];
    }

    return sum;
}
```

如下调用可以合法：

```
uint32_t energy = dot_u32(samples, samples, sample_count);
```

前提是这些输入对象在相关执行期间没有被修改，并且不存在其他违规访问。

**`restrict` 不等于“所有参数地址必须不同”。纯只读数据可以共享。**

对于这个只有只读输入、局部累加器的例子，`restrict` 也可能没有性能收益。

### 5.4 派生指针可以共同访问

```
void clear_two_u32(uint32_t * restrict base)
{
    uint32_t *first = base;
    uint32_t *second = base + 1U;

    *first = 0U;
    *second = 0U;
}
```

`first`、`second` 的访问路径来自 `base`，这是正常用法。

派生形式包括：

```
base[i]
*(base + i)
```

以及通过正常指针运算、复制获得的普通指针。

**受限路径内允许多个派生指针，不要求函数内部只能出现一个指针变量。**

### 5.5 独立入口访问同一被修改对象

```
static uint32_t g_state;

void invalid_global_alias(uint32_t * restrict p)
{
    *p = 1U;
    g_state = 2U;
}

/* invalid_global_alias(&g_state); */
```

该调用中，对同一个被修改对象既通过受限路径访问，又通过独立全局名称访问，违反契约。

正确设计可统一访问路径：

```
void state_update(uint32_t * restrict p)
{
    *p = 1U;
    *p = 2U;
}
```

也可以移除 `restrict`，保留原本允许别名的语义。

### 5.6 `const restrict` 的特殊含义

```
void transform(uint32_t * restrict dst,
               const uint32_t * restrict src,
               size_t count);
```

这里 `src` 不只是“本函数不通过它写入”。

如果经 `src` 访问的对象在相关执行范围内被修改，就会涉及 const 限定受限访问的额外限制。因此，不能通过另一个独立写入口修改这些输入对象后，仍认为 `src` 的声明一定合法。

工程契约应直接写明：

**源数据在内核执行期间保持不变，目标范围与源实际访问范围不重叠。**

### 5.7 受限指针之间的赋值

同一块中的受限指针互相赋值存在额外约束，不能按普通指针复制随意使用。

避免这种写法：

```
void problematic_assignment(uint32_t * restrict p,
                             uint32_t * restrict q)
{
    p = q; /* 同层受限指针赋值陷阱 */
    *p = 1U;
}
```

需要临时别名时，使用普通派生指针：

```
void use_derived_pointer(uint32_t * restrict p)
{
    uint32_t *cursor = p;
    *cursor = 1U;
}
```

从外层受限指针初始化内层块中的受限指针，是标准规则允许的典型模式：

```
void process_nested(uint32_t * restrict p)
{
    {
        uint32_t * restrict inner = p;
        *inner = 1U;
    }

    *p = 2U;
}
```

在内层处理期间，仍应避免通过外层独立路径同时访问同一被修改对象。

**工程上优先把 `restrict` 放在边界清晰的内核参数上，减少复杂的受限指针重新赋值。**

### 5.8 数组参数中的 restrict

```
void scale_f32(size_t count,
               float dst[restrict],
               const float src[restrict],
               float gain);
```

参数调整后，表达的是受限指针参数。

还可写成：

```
void block16_scale(float dst[restrict static 16],
                   const float src[restrict static 16],
                   float gain)
{
    for (size_t i = 0U; i < 16U; ++i) {
        dst[i] = src[i] * gain;
    }
}
```

其中：

- `restrict`：访问路径契约；
- `static 16`：每个实参须提供至少 16 个元素的可访问数组范围。

这类参数不能再按“零长度时允许传 NULL”的接口设计来理解。

### 5.9 多级指针不能递归推断

```
void process_rows(uint8_t ** restrict rows);
```

这里的 `restrict` 不会自动证明：

- 每一行都不重叠；
- 每行数据均独占；
- 行数据与其他参数没有别名。

更适合高性能处理的接口通常是连续存储：

```
void image_process(uint8_t * restrict dst,
                   const uint8_t * restrict src,
                   size_t width,
                   size_t height,
                   size_t stride);
```

但仍须明确每行访问范围、步长合法性与整个源目标关系。

### 5.10 restrict 与严格别名规则

```
void update_same_type(uint32_t *a, uint32_t *b);
```

两者类型相同，编译器必须考虑可能别名。

严格别名规则主要依据访问类型；`restrict` 提供额外的访问路径信息。

两者不能相互修复：

- `restrict` 不能使非法类型重解释合法。
- `-fno-strict-aliasing` 不能使违反 restrict 的调用合法。
- `char *` 可以用于访问对象表示，也不意味着能够绕过 restrict 契约。

## 6. 性能量化分析

### 6.1 平台与数据可信度

本课没有目标板执行环境，**不提供虚构实测周期或加速比**。

建议使用两类实测平台：

|平台|关注点|
|---|---|
|Cortex-M4F，单精度 FPU、无 Neon|加载消除、循环调度、展开|
|Cortex-A53，支持 Neon|SIMD、运行时别名检查、带宽|

实际报告必须记录芯片、主频、编译器版本、目标参数、Cache、存储位置与数据对齐。

**Cortex-M4 的 DSP 指令不等同于 Neon 浮点 SIMD。**

### 6.2 内存开销

在常见 32 位指针 ABI 下：

|参数类型|指针存储尺寸|
|---|---|
|`float *`|4 B|
|`float * restrict`|4 B|
|`const float * restrict`|4 B|

`restrict` 不增加对象存储尺寸。生成代码大小可能增加、减少或不变，取决于优化结果。

### 6.3 重复加载消除的收益模型

对于第 5.1 节：

- 普通版本可能执行：**2 次存储 + 1 次加载**；
- 合法受限版本可能执行：**2 次存储，直接返回常量**。

若被消除加载的有效代价为 LL，被完全隐藏的部分为 HH，则收益近似：

ΔC≈L−HΔC≈L−H

不能将“少一条加载”直接等同于“固定少一个周期”。

### 6.4 块运算的数据量

对于：

```
dst[i] += src[i];
```

每元素通常涉及：

- 读取 `dst`：4 B；
- 读取 `src`：4 B；
- 写入 `dst`：4 B。

处理 **1024** 个元素的有效数据量：

D=1024×12=12288 BD=1024×12=12288 B

若实测有效带宽为 BB：

Tmemory≈12288BTmemory​≈B12288​

仅作计算示例，假设 B=100 MB/sB=100 MB/s：

Tmemory≈122.88 μsTmemory​≈122.88 μs

Cache 写分配、回写和总线事务可能使物理流量更大。

`restrict` 可以改善指令执行，却不能无限突破存储带宽。

### 6.5 运行时别名检查

编译器可能为普通指针版本生成两条路径：

```
检查源目标范围
├─ 不重叠：向量化循环
└─ 可能重叠：保守标量循环
```

`restrict` 可能消除该检查。

若每次检查成本为 CcheckCcheck​，调用频率为 RR：

Csaved/sec=Ccheck×RCsaved/sec​=Ccheck​×R

短块高频调用对检查开销更敏感；长块通常更受带宽和计算吞吐限制。

### 6.6 评价指标

Speedup=TbaselineTrestrictSpeedup=Trestrict​Tbaseline​​

同时记录：

- cycles/element；
- 代码尺寸；
- 最大执行周期；
- 是否生成 SIMD；
- 是否存在别名检查；
- 加载与存储条数；
- Cache 和总线条件。

**零收益也是有效结论。** 编译器可能已经通过内联、LTO 或范围分析获得足够信息。

## 7. 应用场景选型指南

### 7.1 决策流程图

```
函数是否访问指针指向的数据？
├─ 否：restrict 通常没有实际价值
└─ 是
   ├─ 数据是否全部只读？
   │  ├─ 是：允许只读别名，收益可能有限
   │  └─ 否：继续分析写入范围
   ├─ 写入对象是否可能通过独立入口访问？
   │  ├─ 是：不要直接添加 restrict
   │  │  ├─ 支持原地处理：设计单指针内核
   │  │  ├─ 支持任意重叠：专用算法或 memmove
   │  │  └─ 所有权可收敛：重新设计接口
   │  └─ 否：可建立受限访问契约
   ├─ 是否存在冲突的 ISR、线程或 DMA 访问？
   │  ├─ 是：先完成同步和所有权交接
   │  └─ 否：进入性能验证
   └─ 优化报告和目标板是否证明收益？
      ├─ 是：保留并记录契约
      └─ 否：评估接口复杂度与维护价值
```

### 7.2 场景选型

|场景|建议|理由|
|---|---|---|
|独立输入输出 DSP 内核|优先评估 restrict|访问模式稳定|
|原地增益调整|单指针接口|自然表达所有权|
|允许重叠的内存移动|`memmove`|重叠属于正常语义|
|DMA 已交付的完整数据块|可使用 restrict 内核|需先完成所有权与 Cache 处理|
|MMIO 控制寄存器|通常不依赖 restrict 优化|访问副作用与 volatile 更关键|
|完全只读校验|通常不是首要优化点|没有输出别名干扰|
|多级动态指针图|谨慎|契约复杂，难审查|

## 8. 工程最佳实践

### 8.1 将通用入口与内核分开

推荐架构：

```
应用请求
  ↓
检查长度、状态、所有权与缓冲区关系
  ↓
选择原地内核 / 非重叠内核 / 重叠算法
  ↓
执行高性能处理
```

不要在大型业务函数里大量添加受限指针，随后依赖调用者猜测约束。

### 8.2 选型决策矩阵

|条件|是否适合 restrict|必须补充|
|---|---|---|
|独占可写目标、只读独立源|是|范围与生命周期|
|两个只读源共享数据|可以|确认数据期间不被修改|
|源目标允许任意重叠|否|重叠算法|
|支持原地与非原地两种模式|分接口更清晰|路由策略|
|并发访问尚未解决|暂不适合|同步和所有权|
|内核受存储带宽限制|可能收益有限|实测|
|编译器已推导无别名|可能零收益|检查 LTO 与汇编|

### 8.3 工业级编码规范

- 在头文件中写清**实际访问范围不得重叠**。
- 明确 `count == 0` 时是否允许 NULL。
- 不把 restrict 当作对齐说明。
- 不用强制转换掩盖重叠问题。
- 禁止用 `restrict` 修饰非指针对象。
- 避免通过 typedef 隐藏重要的受限指针语义。
- C++ 工程使用编译器扩展时，通过统一宏封装；C++ 没有标准 C 的 `restrict` 关键字。
- 对同一接口的声明与定义保持一致，便于审查。
- 保留调试构建中的重叠检查或所有权断言。
- 在启用优化和 LTO 的配置下验证正确调用。

## 9. 常见错误与避坑指南

### 9.1 错误一：认为加 restrict 不改变调用约束

错误代码：

```
uint32_t data[8] = { 0 };

add_u32_noalias(data, data, 8U);
```

**根因：** 同一被修改对象经两个独立受限入口读写。

正确实现：

```
void double_u32_inplace(uint32_t *data, size_t count)
{
    for (size_t i = 0U; i < count; ++i) {
        data[i] += data[i];
    }
}
```

**风险影响：** 优化后结果异常；调试版本可能表现正常。

### 9.2 错误二：指针不同就认为不重叠

错误代码：

```
uint32_t data[16] = { 0 };

add_u32_noalias(data + 1U, data, 8U);
```

**根因：** 起始地址不同，访问区间仍然重叠。

正确实现：由接口拒绝这种请求，或使用明确定义重叠行为的算法。

若目的只是移动：

```
#include <string.h>

memmove(data + 1U, data, 8U * sizeof data[0]);
```

**风险影响：** 循环依赖被错误消除，向量版本与标量版本结果不同。

### 9.3 错误三：把 const 当成无别名保证

错误代码：

```
void incorrect_reasoning(uint32_t *dst,
                          const uint32_t *src)
{
    *dst = 7U;
    consume(*src);
}
```

若声称“`src` 为 const，因此不受 `dst` 写入影响”，推理错误。

正确做法：

- 允许别名：保留普通指针语义。
- 禁止别名：明确契约并采用 restrict。

**风险影响：** 手工缓存旧值、错误重排，改变原函数语义。

### 9.4 错误四：用地址大小比较实现通用重叠检查

错误代码：

```
bool overlaps(const uint8_t *a,
              const uint8_t *b,
              size_t size)
{
    return (a < b + size) && (b < a + size);
}
```

**根因：**

- 无关对象指针的关系比较不能当作通用可移植地址排序。
- `a + size` 可能已越过合法数组边界。
- 长度与地址加法可能溢出。

正确策略：

- 已知同一内存池：使用池内偏移和长度检查。
- 固定平坦地址平台：使用经过平台确认的整数地址模型。
- 不知道来源：通过所有权设计避免依赖通用地址排序。

同一内存池中的检查：

```
#include <stdbool.h>
#include <stddef.h>

bool pool_ranges_overlap(size_t a_offset,
                         size_t a_size,
                         size_t b_offset,
                         size_t b_size)
{
    if ((a_size == 0U) || (b_size == 0U)) {
        return false;
    }

    if (a_offset <= b_offset) {
        return (b_offset - a_offset) < a_size;
    }

    return (a_offset - b_offset) < b_size;
}
```

调用前必须确认两个范围都位于同一个有效内存池内。

**风险影响：** 检查本身发生未定义行为，或误判后进入受限内核。

### 9.5 错误五：认为 restrict 可以解决 DMA 并发

错误代码：

```
void process_dma_buffer(uint32_t * restrict data, size_t count)
{
    /* DMA 仍在写入 data */
    for (size_t i = 0U; i < count; ++i) {
        data[i] += 1U;
    }
}
```

**根因：** 别名契约不提供设备同步或数据一致性。

正确顺序：

```
确认 DMA 完成或完成区域交付
→ 执行平台要求的 Cache/屏障操作
→ CPU 获得该区域所有权
→ 调用处理内核
→ 完成下一次所有权交接
```

**风险影响：** 读到部分更新数据、覆盖 DMA 结果、出现缓存脏数据回写。

### 9.6 错误六：把未定义行为当成优化测试

错误代码：

```
/* 分别在 -O0 和 -O3 下比较这个违规调用 */
add_u32_noalias(data + 1U, data, 8U);
```

**根因：** 违规调用没有可用于比较的合法期望语义。

正确做法：

- 合法非重叠调用比较输出与参考算法。
- 重叠请求由入口检查并拒绝。
- 不依赖“某优化等级看起来正确”。

**风险影响：** 错误基准误导接口设计，故障随工具链升级出现。

## 10. 多机制组合使用方案

### 10.1 同一内存池中的检查入口与受限内核

下面框架适合固定池管理的 MCU 数据通路：

- 不动态分配；
- 使用池内偏移检查；
- 支持原地或完全不重叠处理；
- 拒绝部分重叠；
- 错误返回前不修改数据；
- 不提供并发访问，调用者须先取得所有权。

```
#include <stddef.h>
#include <stdint.h>

typedef enum {
    PROCESS_OK = 0,
    PROCESS_EINVAL,
    PROCESS_ERANGE,
    PROCESS_EOVERLAP
} process_status_t;

static void add_noalias(uint32_t * restrict dst,
                        const uint32_t * restrict src,
                        size_t count)
{
    for (size_t i = 0U; i < count; ++i) {
        dst[i] += src[i];
    }
}

static void double_inplace(uint32_t *data, size_t count)
{
    for (size_t i = 0U; i < count; ++i) {
        data[i] += data[i];
    }
}

process_status_t pool_add_u32(uint32_t *pool,
                             size_t pool_count,
                             size_t dst_offset,
                             size_t src_offset,
                             size_t count)
{
    if ((dst_offset > pool_count) ||
        (src_offset > pool_count)) {
        return PROCESS_ERANGE;
    }

    /* 使用减法避免 offset + count 溢出。 */
    if ((count > pool_count - dst_offset) ||
        (count > pool_count - src_offset)) {
        return PROCESS_ERANGE;
    }

    if (count == 0U) {
        return PROCESS_OK;
    }

    if (pool == NULL) {
        return PROCESS_EINVAL;
    }

    /*
     * 调用者保证：
     * pool 指向至少 pool_count 个有效 uint32_t 对象；
     * 处理期间没有冲突的并发访问。
     */
    if (dst_offset == src_offset) {
        double_inplace(pool + dst_offset, count);
        return PROCESS_OK;
    }

    const size_t gap = (dst_offset > src_offset)
                     ? dst_offset - src_offset
                     : src_offset - dst_offset;

    if (gap < count) {
        return PROCESS_EOVERLAP;
    }

    add_noalias(pool + dst_offset,
                pool + src_offset,
                count);

    return PROCESS_OK;
}
```

这里的安全性来自：

1. 池范围检查；
2. 明确的原地分支；
3. 非重叠验证；
4. 调用者保证的真实对象容量和所有权；
5. 内核中的合法 restrict 契约。

**仅靠 C 函数参数，无法验证调用者声称的底层对象容量是否真实。**

### 10.2 与 RTOS、DMA 的协作

```
DMA 完成中断
    ↓
发布缓冲区编号
    ↓
任务接收通知并取得所有权
    ↓
平台 DMA 接收同步
    ↓
入口验证范围与布局
    ↓
restrict 内核处理
    ↓
平台 DMA 发送同步
    ↓
提交输出缓冲区
```

RTOS 同步解决执行上下文交接；Cache API 解决非一致性缓存；restrict 为计算内核提供别名信息。

## 11. 工业级实际案例分析

以下是典型工业场景设计，不代表已在特定客户设备上实测。

### 11.1 传感器网关：ADC 数据校准

**需求：**

- ADC DMA 交付完整数据块；
- 转换为浮点工程量；
- 控制处理时延；
- 不修改原始采样。

架构：

```
DMA 原始采样块 → CPU 获取所有权 → 校准内核 → 输出工程量块
```

核心代码：

```
#include <stddef.h>
#include <stdint.h>

void adc_calibrate(float * restrict dst,
                   const uint16_t * restrict src,
                   size_t count,
                   float gain,
                   float offset)
{
    for (size_t i = 0U; i < count; ++i) {
        dst[i] = (float)src[i] * gain + offset;
    }
}
```

**设计要点：**

- 源、目标应为有效且不重叠的各自类型对象。
- 不将 `uint16_t` 接收缓冲区简单强转为 `float *` 复用。
- 不同类型的严格别名规则可能已提供部分信息，restrict 未必额外加速。
- 是否允许融合乘加、浮点舍入要求，应在算法契约中明确。
- DMA 完成和 Cache 同步必须先于读取。

### 11.2 工业视觉：灰度帧差分

**需求：**

- 两帧输入只读；
- 输出为绝对差；
- 支持输入为同一帧；
- 输出不能覆盖任何输入。

```
#include <stddef.h>
#include <stdint.h>

void image_absdiff(uint8_t * restrict dst,
                   const uint8_t * restrict a,
                   const uint8_t * restrict b,
                   size_t pixels)
{
    for (size_t i = 0U; i < pixels; ++i) {
        const uint8_t av = a[i];
        const uint8_t bv = b[i];

        dst[i] = (av >= bv)
               ? (uint8_t)(av - bv)
               : (uint8_t)(bv - av);
    }
}
```

**设计要点：**

- `a == b` 合法，输出应全零。
- 两个输入可以共享只读范围。
- `dst` 不得与实际读取的输入区域重叠。
- Neon、MVE 等平台可能向量化；具体取决于处理器和编译器。
- 有行步长时，不能把有效像素数和整个地址跨度混为一谈。

### 11.3 电机控制：块增益与原地更新

**需求：**

- 一部分数据从输入复制到输出并应用增益；
- 另一部分数据直接在原缓冲区更新；
- 不能让同一个接口隐含两套别名规则。

```
void gain_copy_f32(float * restrict dst,
                   const float * restrict src,
                   size_t count,
                   float gain)
{
    for (size_t i = 0U; i < count; ++i) {
        dst[i] = src[i] * gain;
    }
}

void gain_inplace_f32(float *data,
                      size_t count,
                      float gain)
{
    for (size_t i = 0U; i < count; ++i) {
        data[i] *= gain;
    }
}
```

**设计要点：**

- API 名称清楚区分原地和非重叠复制。
- 单指针原地内核不需要人为制造第二个受限入口。
- 对短控制块，调用开销与代码局部性可能比别名优化更重要。
- 测量最坏执行时间，避免只看大数组吞吐。

## 12. 高频问题深度答疑

### 12.1 restrict 是否意味着两个指针绝不能相等？

不意味着。

判断依据是实际访问：

- 零元素处理、没有访问目标：不能仅凭地址相等认定违规。
- 两个入口只读同一不被修改的对象：可以合法。
- 一个写、另一个读同一对象：通常违反相应受限契约。

### 12.2 同一大数组的两个子区间能传入吗？

可以，关键是实际访问范围。

```
uint32_t pool[128] = { 0 };

add_u32_noalias(pool + 64U, pool, 64U);
```

两个区间不重叠，属于常见合法用法。

**同一分配对象不等于所有子区间都不能用于 restrict 参数。**

### 12.3 开启 `-O3` 后还需要 restrict 吗？

优化等级不能替代信息。

`-O3` 可以启用更积极的优化，但无法无条件假设同类型指针不重叠。编译器可能通过：

- 内联；
- LTO；
- 调用点分析；
- 运行时范围检查；

获得同等信息。是否还需要 restrict，应查看最终生成代码。

### 12.4 restrict 能保证向量化吗？

不能。

向量化还可能受以下因素限制：

- 循环存在真正的数据依赖；
- 目标没有适用 SIMD；
- 成本模型认为数组太短；
- 对齐不足；
- 循环中有难以内联的函数；
- 浮点异常与运算顺序要求；
- volatile 访问；
- 控制流复杂。

restrict 只移除其中一类障碍。

### 12.5 为什么 sanitizer 没有报告违规？

常见 sanitizer 主要检测越界、生命周期或部分未定义行为，**通常不完整检查 restrict 契约**。

可采用：

- API 边界范围验证；
- 内存池所有权；
- 静态分析；
- 专项测试；
- 代码审查。

GCC 的 `-Wrestrict` 能发现部分明显问题，不代表能证明所有调用合法。

### 12.6 是否应该给所有指针都加 restrict？

不应该。

适合的位置是：

- 高价值计算内核；
- 明确不重叠的数据接口；
- 所有权可证明的短小函数。

通用容器、多级指针结构、支持重叠的算法、复杂业务流程，可能因契约过重增加风险而没有实际收益。

## 13. 课程核心总结

### 核心要点

1. **restrict 是访问契约，违反约束会导致未定义行为。**
2. 判断依据是对象是否被修改、实际访问范围和访问路径。
3. 只读输入可以互相别名。
4. 同一受限指针派生的普通指针可以共同访问。
5. const 不保证无别名。
6. restrict 不解决并发、DMA、Cache 或对齐。
7. 优先设计小型、清晰、可验证的计算内核。
8. 性能收益必须由优化报告、汇编和目标板数据证明。

### 性能排序

没有“带 restrict 一定更快”的固定排序。

对于合法非重叠调用：

- 普通版本已被充分优化：两者可能相同。
- 普通版本需要额外别名检查：受限版本可能减少分支。
- 普通版本被别名依赖阻止向量化：受限版本可能明显改善。
- 存储带宽已饱和：改善可能很有限。

### 通用选型结论

**先建立正确的数据所有权和范围契约，再用 restrict 向编译器表达可证明的事实。**

## 14. 快速参考速查表

### 场景选型表

|场景|建议|
|---|---|
|独立源目标块运算|使用 restrict 并声明非重叠|
|原地处理|单指针专用 API|
|两个输入只读且可能相同|可以使用 restrict，收益需评估|
|源目标部分重叠|不调用非重叠内核|
|字节复制，不重叠|`memcpy`|
|字节移动，可能重叠|`memmove`|
|DMA 仍在写入|先完成所有权交接|
|多线程共享写入|先解决同步|
|同一内存池不同区间|校验偏移范围后可调用|
|多级指针数组|不假定递归无别名|

### 特性对比表

|问题|restrict 是否保证|
|---|---|
|禁止实际违规别名访问|作为调用契约要求|
|自动检测范围重叠|否|
|自动生成 SIMD|否|
|指针对齐|否|
|缓冲区容量|否|
|原子读写|否|
|CPU/设备顺序|否|
|Cache 一致性|否|
|降低指针对象尺寸|否|
|为编译器提供别名信息|是|

### 常用声明

```
/* 指针对象的受限访问契约 */
uint32_t * restrict p;

/* 只读源 + 受限访问契约 */
const uint32_t * restrict src;

/* 数组参数形式 */
void process(size_t count,
             float dst[restrict],
             const float src[restrict]);

/* 至少 16 个可访问元素 */
void block(float dst[restrict static 16],
           const float src[restrict static 16]);
```

## 15. 学习效果自检

- [ ]  能解释别名为何导致重复加载或阻止向量化。
- [ ]  能说明 restrict 与 const 的区别。
- [ ]  能判断只读输入指针相同是否允许。
- [ ]  能根据实际访问区间判断子范围是否合法。
- [ ]  能区分普通派生指针与独立访问入口。
- [ ]  能识别同层受限指针赋值陷阱。
- [ ]  能解释数组参数中的 `restrict` 与 `static`。
- [ ]  能说明为何 restrict 不提供 DMA 同步。
- [ ]  能实现同一内存池内不溢出的范围检查。
- [ ]  能设计原地与非重叠处理两个接口。
- [ ]  能从汇编判断别名检查和加载是否被消除。
- [ ]  能接受并解释实测零收益。

## 16. 实践与进阶路径

### 16.1 梯度实战任务

|阶段|任务|验收标准|
|---|---|---|
|1|实现普通与受限 `write_then_read`|解释汇编差异|
|2|实现非重叠块加法|与参考实现结果一致|
|3|实现原地和非原地双接口|不允许违规交叉调用|
|4|实现内存池检查入口|零长度、边界、部分重叠均正确|
|5|对浮点循环分析向量化|明确成功或失败原因|
|6|接入 DMA 双缓冲|所有权与 Cache 流程完整|
|7|开启 LTO 重新测量|解释 restrict 的增量收益|

### 16.2 必要测试

对第 10 节入口至少覆盖：

- `count == 0`；
- 起点位于池尾且长度为零；
- 区间超出池范围；
- 完全相同区间；
- 首尾相接、不重叠；
- 相差一个元素的部分重叠；
- 最大合法长度；
- 无符号加法回绕；
- 错误返回前数据保持原值。

不要通过执行违规受限内核来测试“它会不会报错”。应测试入口是否正确阻止该调用。

### 16.3 性能测试方法

1. 使用运行期生成的输入。
2. 分别构建普通版和受限版，避免实现差异混入结果。
3. 第一轮禁止跨调用点内联，观察契约本身的作用。
4. 第二轮开启实际工程的内联与 LTO，观察最终收益。
5. 使用周期计数器计时，计时区间不打印日志。
6. 计时结束后校验输出，防止计算被删除。
7. 对不同块长、对齐、Cache 和总线竞争条件分别测量。
8. 同时保留代码尺寸、cycles/element 和最大周期。

GCC 可使用以下报告选项检查循环优化：

```
-fopt-info-vec-optimized
-fopt-info-vec-missed
```

Clang 可评估：

```
-Rpass=loop-vectorize
-Rpass-missed=loop-vectorize
-Rpass-analysis=loop-vectorize
```

实际目标参数应根据 MCU/SoC 和工具链配置，不能把桌面平台向量化结果直接当作 MCU 收益。

### 16.4 进阶学习方向

- C 标准中 `restrict` 的正式定义及基于指针表达式规则。
- 严格别名、有效类型和对象表示。
- GCC/LLVM 的别名分析与循环版本化。
- Neon、MVE、RISC-V Vector 的数据通路优化。
- DMA 零拷贝、缓冲池与所有权类型建模。
- 不可变输入、原地变换和多阶段流水线接口设计。
- WCET 分析与吞吐优化之间的权衡。