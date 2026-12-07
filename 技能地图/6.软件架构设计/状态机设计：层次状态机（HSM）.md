
## 1. 学习目标

|层级|本课能力产出|
|---|---|
|**理解**|理解层次状态机（Hierarchical State Machine，HSM）如何用父子状态共享行为，区分状态继承、事件传播与正交并发。|
|**掌握**|将重复的事件处理提升到父状态；定义状态进入、退出、内部转移和事件未处理语义。|
|**精通**|分析复合状态的进入/退出路径、最小公共祖先（LCA）、事件冒泡、历史状态、深层状态路径和活动状态集合。|
|**能够设计**|为设备生命周期、协议控制或故障恢复设计可执行、可测试、可审查的 HSM，并选择自研或成熟运行时实现。|

## 2. 前置要求

- **知识要求**：熟悉 UML 状态图、普通有限状态机、事件队列、RTOS 任务、超时与状态持久化。
- **技能要求**：能列出状态与转移，能根据需求识别重复行为，能测试事件顺序、非法事件和超时边界。
- **建议基础**：理解普通状态机的 entry、exit、内部转移和转移动作语义。

## 3. 技术概述

**层次状态机**是在普通有限状态机中引入父子状态，使多个子状态能继承父状态的行为。一个复合状态包含子状态；当事件在当前子状态没有匹配转移时，可按层级向父状态查找处理规则。

例如：

```
Operational
├── Idle
└── Active

Operational --shutdown--> Stopping
```

`Idle` 和 `Active` 都继承 `Operational` 对 `shutdown` 的处理，不必重复定义两条转移。

HSM 的核心价值：

- **消除重复转移**：共同事件处理放在父状态。
- **表达生命周期层次**：例如设备 `Operational` 下有 `Idle/Active`。
- **控制复杂度**：把一个大状态机组织为若干局部子状态机。
- **支持共享 entry/exit 行为**：例如复合状态进入时开启资源，退出时统一关闭资源。

HSM 不是普通状态机里简单加一个“父状态字段”。实现必须定义父状态事件传播、状态进入/退出顺序、父子间转移语义以及事件处理边界。

## 4. 核心特性横向对比

|方案|共享行为方式|状态表示|运行时复杂度|适用场景|主要风险|
|---|---|---|---|---|---|
|**扁平 FSM**|重复定义转移|单个当前状态|低|状态少、行为简单|重复转移随规模膨胀|
|**HSM**|父状态定义共享转移|活动状态路径|中|生命周期有自然层级|事件冒泡和 entry/exit 规则不清|
|**正交状态机**|多区域并行建模|多个并行活动状态|中到高|多个独立行为并行|跨区域同步与资源竞争|
|**多个协作 FSM**|通过事件或接口协作|每个机器独立状态|中|子系统生命周期独立|跨状态机协议复杂|
|**行为树**|组合节点与优先级选择|当前执行路径|依实现而异|任务选择、行为规划|不天然表达严格协议生命周期|

**HSM 与正交状态机不同**：HSM 表达“包含和继承”，正交区域表达“同时活动的多个状态区域”。一台设备的工作模式和电源模式若独立变化，可以用正交区域或两个协作 FSM；不能仅靠父子层级表达并发。

## 5. 底层原理与功能特性深度解析

### 5.1 状态树与活动状态配置

HSM 的结构通常是一棵状态树：

```
Root
├── Initializing
├── Operational
│   ├── Idle
│   └── Active
└── Fault
```

某一时刻通常存在一条从根到叶子的**活动路径**：

```
Root → Operational → Active
```

在简单单区域 HSM 中，运行时可以只保存当前叶子状态，再通过父状态关系得到路径。若存在正交区域，则需要保存多个活动叶子。

状态树应尽量反映行为复用和生命周期边界，而不是照搬软件模块目录。父状态过多、父子层级过深，会增加事件传播和退出路径的认知成本。

### 5.2 事件冒泡

事件从当前叶子状态开始查找：

```
Active 收到 event
├── Active 有转移？是 → 执行
└── 否
    └── 查找父状态 Operational
        ├── 有转移？是 → 执行
        └── 否 → 查找 Root 或标记未处理
```

必须明确以下策略：

- 父状态是否可以处理子状态未处理的事件。
- 子状态和父状态都存在同事件转移时，子状态是否优先。
- 守卫失败后，是继续向父状态查找，还是视为已消费但未转移。
- 未处理事件是忽略、记录、返回错误，还是交由外层事件处理器处理。

常见规则是：**先查子状态，再查父状态；某层有触发事件但守卫失败时，是否继续向上查找必须由实现规范明确**。不同 HSM 框架在细节上可能不同，不能假设语义一致。

### 5.3 转移的退出与进入顺序

对外部转移，从源状态到目标状态时，需要计算两者的共同祖先。典型步骤：

1. 找出当前活动叶子状态和目标状态的祖先链。
2. 求二者的最低共同祖先（LCA）。
3. 从活动叶子向上退出到 LCA 以下。
4. 执行转移动作。
5. 从 LCA 以下向下进入目标状态。
6. 若目标为复合状态，进入其默认初始子状态，直到到达叶子。

例如：

```
Operational → Stopping
```

源状态为 `Active`，目标为 `Stopping`，LCA 为 `Root` 或更高层时，退出路径应包含活动子状态和 `Operational`；再进入 `Stopping`。

**内部转移**不退出当前状态，也不重新执行该状态的 entry 动作。自转移通常是先退出再进入，可能重新初始化资源；两者不能混用。

### 5.4 HSM 示例图

```
@startuml
[*] --> Initializing

Initializing --> Operational.Idle : init_ok
Initializing --> Fault : init_failed

state Operational {
  [*] --> Idle

  Idle --> Active : work_available / start_work()
  Active --> Idle : work_complete / stop_work()

  Operational --> Stopping : shutdown_request / request_shutdown()
}

Stopping --> [*] : shutdown_complete
Fault --> Recovering : recover_request [hardware_ready]
Recovering --> Initializing : recovery_complete
Recovering --> Fault : recovery_failed
@enduml
```

该图中，`shutdown_request` 在 `Operational` 父状态处理，因此 `Idle` 和 `Active` 都共享该行为。实际 UML 工具可能对连接点、复合状态转移和初始伪状态提供不同图形语法，评审时应检查模型语义而不只看图形布局。

### 5.5 C 语言实现：父状态事件处理与逐层查找

以下示例展示一个受限 HSM：每个状态有父状态；转移在状态表中声明；事件从叶子向父状态查找。为清楚起见，该示例重点演示**事件冒泡**，不实现完整 UML 的 LCA 退出/进入路径和复合状态默认进入逻辑。

```
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

enum hsm_state {
    HSM_STATE_ROOT = 0,
    HSM_STATE_INITIALIZING,
    HSM_STATE_OPERATIONAL,
    HSM_STATE_IDLE,
    HSM_STATE_ACTIVE,
    HSM_STATE_STOPPING,
    HSM_STATE_FAULT,
    HSM_STATE_COUNT
};

enum hsm_event_type {
    HSM_EVENT_INIT_OK = 0,
    HSM_EVENT_INIT_FAILED,
    HSM_EVENT_WORK_AVAILABLE,
    HSM_EVENT_WORK_COMPLETE,
    HSM_EVENT_SHUTDOWN,
    HSM_EVENT_SHUTDOWN_COMPLETE,
    HSM_EVENT_COUNT
};

struct hsm_event {
    enum hsm_event_type type;
    uint32_t token;
};

struct hsm_context {
    enum hsm_state active_state;  /* 当前活动叶子 */
    uint32_t work_token;
};

typedef bool (*hsm_guard_fn)(const struct hsm_context *,
                             const struct hsm_event *);
typedef int (*hsm_action_fn)(struct hsm_context *,
                             const struct hsm_event *);

struct hsm_transition {
    enum hsm_state source;
    enum hsm_event_type event;
    hsm_guard_fn guard;
    hsm_action_fn action;
    enum hsm_state target;
};

static const enum hsm_state g_parent[HSM_STATE_COUNT] = {
    [HSM_STATE_ROOT] = HSM_STATE_ROOT,
    [HSM_STATE_INITIALIZING] = HSM_STATE_ROOT,
    [HSM_STATE_OPERATIONAL] = HSM_STATE_ROOT,
    [HSM_STATE_IDLE] = HSM_STATE_OPERATIONAL,
    [HSM_STATE_ACTIVE] = HSM_STATE_OPERATIONAL,
    [HSM_STATE_STOPPING] = HSM_STATE_ROOT,
    [HSM_STATE_FAULT] = HSM_STATE_ROOT
};

static bool guard_always_true(const struct hsm_context *ctx,
                              const struct hsm_event *event)
{
    (void)ctx;
    (void)event;
    return true;
}

static int action_start_work(struct hsm_context *ctx,
                             const struct hsm_event *event)
{
    ctx->work_token = event->token;
    return work_service_start(event->token);
}

static int action_stop_work(struct hsm_context *ctx,
                            const struct hsm_event *event)
{
    (void)event;
    return work_service_stop(ctx->work_token);
}

static int action_request_shutdown(struct hsm_context *ctx,
                                   const struct hsm_event *event)
{
    (void)ctx;
    (void)event;
    return platform_request_shutdown();
}

static const struct hsm_transition g_transitions[] = {
    {
        HSM_STATE_INITIALIZING, HSM_EVENT_INIT_OK,
        guard_always_true, NULL, HSM_STATE_IDLE
    },
    {
        HSM_STATE_INITIALIZING, HSM_EVENT_INIT_FAILED,
        guard_always_true, NULL, HSM_STATE_FAULT
    },
    {
        HSM_STATE_IDLE, HSM_EVENT_WORK_AVAILABLE,
        guard_always_true, action_start_work, HSM_STATE_ACTIVE
    },
    {
        HSM_STATE_ACTIVE, HSM_EVENT_WORK_COMPLETE,
        guard_always_true, action_stop_work, HSM_STATE_IDLE
    },
    {
        HSM_STATE_OPERATIONAL, HSM_EVENT_SHUTDOWN,
        guard_always_true, action_request_shutdown, HSM_STATE_STOPPING
    },
    {
        HSM_STATE_STOPPING, HSM_EVENT_SHUTDOWN_COMPLETE,
        guard_always_true, NULL, HSM_STATE_ROOT
    }
};

enum hsm_status {
    HSM_OK = 0,
    HSM_INVALID = -1,
    HSM_UNHANDLED = -2,
    HSM_ACTION_FAILED = -3,
    HSM_HIERARCHY_INVALID = -4
};

static bool valid_state(enum hsm_state state)
{
    return state >= HSM_STATE_ROOT && state < HSM_STATE_COUNT;
}

int hsm_dispatch(struct hsm_context *ctx,
                 const struct hsm_event *event)
{
    if (ctx == NULL || event == NULL ||
        !valid_state(ctx->active_state) ||
        event->type >= HSM_EVENT_COUNT) {
        return HSM_INVALID;
    }

    enum hsm_state state = ctx->active_state;

    for (size_t depth = 0U; depth < HSM_STATE_COUNT; ++depth) {
        for (size_t i = 0U;
             i < sizeof(g_transitions) / sizeof(g_transitions[0]);
             ++i) {
            const struct hsm_transition *tr = &g_transitions[i];

            if (tr->source != state || tr->event != event->type) {
                continue;
            }

            if (tr->guard != NULL && !tr->guard(ctx, event)) {
                continue; /* 项目语义：守卫失败后继续查找其他候选。 */
            }

            if (tr->action != NULL && tr->action(ctx, event) != 0) {
                return HSM_ACTION_FAILED;
            }

            ctx->active_state = tr->target;
            return HSM_OK;
        }

        if (state == HSM_STATE_ROOT) {
            break;
        }

        enum hsm_state parent = g_parent[state];
        if (!valid_state(parent) || parent == state) {
            return HSM_HIERARCHY_INVALID;
        }

        state = parent;
    }

    return HSM_UNHANDLED;
}
```

这个示例不应直接当作完整生产级 UML HSM 运行时：

- 它没有执行状态的 `exit` 和 `entry` 动作。
- 目标为复合状态时，没有进入默认子状态。
- `SHUTDOWN_COMPLETE` 的目标状态示例用了 `ROOT`，生产设计应定义明确的终止或停止状态。
- 父状态转移成功后，需要按完整 HSM 语义计算退出/进入路径，而不是只改一个叶子状态变量。
- `work_service_start()` 等平台函数应是短时命令提交，而非阻塞等待。
- 父状态数组应由生成器或静态校验检查，避免循环和无效父节点。

### 5.6 完整运行时的状态路径算法

生产 HSM 运行时通常需要维护状态的祖先路径：

```
source_path = [Root, Operational, Active]
target_path = [Root, Stopping]

LCA = Root

退出：Active → Operational
转移动作：执行
进入：Stopping
```

更一般地，退出源状态直至 LCA，进入目标状态时从 LCA 子节点逐层向下。若目标是复合状态，还需沿其默认初始转移继续进入叶子状态。

对同一复合状态内部的兄弟状态转移，例如 `Idle → Active`，LCA 是 `Operational`：

```
退出 Idle
执行转移动作
进入 Active
```

不会退出 `Operational`，因此父状态的资源通常不需重新初始化。

### 5.7 历史状态

复合状态历史用于“离开后回来时恢复到之前的子状态”。例如设备从 `Operational.Active` 暂时进入配置模式，返回时希望继续处于 `Active`，而不是总回到 `Idle`。

历史状态有浅历史和深历史等语义。它会带来额外状态存储及恢复规则，尤其要考虑：

- 历史状态是否跨重启持久化。
- 历史子状态所需资源是否仍有效。
- 故障恢复后是否允许恢复到危险或过期状态。
- 目标子状态无法恢复时的默认回退路径。

安全相关设备通常应谨慎恢复历史活动状态，不能默认“恢复到上次状态”就是安全行为。

## 6. 性能量化分析

### 6.1 分派复杂度

若状态树深度为 `D`，每个状态平均有 `K` 条候选转移，使用逐层线性查找时，查找比较上界近似为：

Clookup∝D×KClookup​∝D×K

若使用状态索引表或按事件索引，候选范围可以缩小，但会增加 ROM/Flash 表空间。对一般嵌入式生命周期状态机而言，动作和队列延迟通常远大于查找成本，优化应以实测为依据。

### 6.2 RAM 与 ROM

单区域 HSM 的最低运行时状态通常是一个活动叶子状态；层级路径可通过父关系恢复。保存完整路径会增加少量 RAM，但可减少重复查找。

RAMHSM≈sizeof(context)+D×sizeof(state_id)+RAMevent queueRAMHSM​≈sizeof(context)+D×sizeof(state_id)+RAMevent queue​

静态转移表和状态元数据通常位于 Flash：

ROMHSM≈T×sizeof(transition)+S×sizeof(state_metadata)ROMHSM​≈T×sizeof(transition)+S×sizeof(state_metadata)

其中 `T` 是转移数，`S` 是状态数。实际值取决于指针宽度、函数指针表示、对齐和链接优化，应使用目标编译器的 `sizeof`、map 文件和链接产物确认。

### 6.3 时间模型

端到端处理时间：

Tevent=Tqueue wait+Tlookup+Texit+Taction+Tentry+TscheduleTevent​=Tqueue wait​+Tlookup​+Texit​+Taction​+Tentry​+Tschedule​

层次结构会增加祖先查找和进入/退出路径处理；但若它减少了重复动作和错误分支，整体工程成本可能更低。HSM 的主要风险通常不是查找指令数，而是动作不受限、事件积压和跨状态机同步。

**计算示例，不是实测数据**：假设目标 MCU 为 120 MHz，HSM 最大向上查找 5 层，每层最多检查 6 个候选，每次候选比较约 8 个周期，则查表比较成本约为：

5×6×8/120 000 000=2 μs5×6×8/120000000=2 μs

这只是用于说明算法成本的估算，不是实测结果；实际要在目标平台、编译配置和最坏事件路径下测量。

### 6.4 性能测试方法

|指标|方法|关注点|
|---|---|---|
|最坏事件查找时间|DWT/硬件计数器包围分派函数|最深层级、最多候选转移|
|退出/进入耗时|分别对 entry/exit action 打点|复合状态跨层转移|
|事件排队延迟|事件携带单调时钟时间戳|P50、P99、最大观测值|
|RAM/ROM|map、`sizeof`、栈水位|活动路径、队列和静态表|
|长层级退化|构造最大允许层级状态|查找上界与路径数组边界|
|异常路径|注入动作失败、旧超时、未知事件|故障恢复耗时和状态正确性|

最大观测值不是严格 WCET。硬实时分析还需覆盖抢占、中断、临界区、总线等待和动作执行上界。

## 7. 应用场景选型指南

```
是否存在多组状态共享相同事件处理或生命周期动作？
├─ 否
│  └─ 扁平 FSM 通常更简单
└─ 是
   ├─ 共享行为可以自然放入父状态
   │  └─ 使用 HSM
   ├─ 多个子系统独立同时运行
   │  └─ 多个协作 FSM 或正交区域
   └─ 父子事件传播和退出路径变得难以理解
      └─ 拆分 HSM，明确子系统接口

是否必须恢复先前子状态？
├─ 否
│  └─ 使用默认初始子状态
└─ 是
   ├─ 返回前状态符合安全与业务要求
   │  └─ 使用浅/深历史状态，并定义持久化策略
   └─ 不一定安全
      └─ 使用显式恢复状态和安全校验

状态机是否硬实时？
├─ 是 → 单一事件所有者、固定内存、有界查找和短动作
└─ 否 → 可以使用成熟运行时，但仍设置队列和超时上界
```

|需求|推荐方案|理由|
|---|---|---|
|多个运行子状态共享关机逻辑|复合父状态处理 `shutdown`|避免各子状态重复转移|
|设备有明确启动、工作、停止生命周期|HSM|生命周期父状态可共享资源与安全策略|
|网络、电源和传感器状态同时变化|多个协作 FSM 或正交区域|它们是并行维度，不是单一层级|
|需要从临时维护模式返回原工作模式|历史状态或显式保存子状态|避免固定回到默认子状态|
|状态数量少且转移互不重复|扁平 FSM|HSM 会增加不必要语义|
|多个层级跨越多个团队或产品|成熟 HSM 框架/生成器|可统一事件传播与 entry/exit 语义|

## 8. 工程最佳实践

|设计原则|工程要求|
|---|---|
|**按共享行为组织父状态**|只有确有共同事件处理或生命周期时才抽象父状态。|
|**限制层级深度**|设定团队可理解的最大层级，复杂子系统拆成独立 HSM。|
|**事件传播规则显式化**|定义从叶子向父状态查找的顺序、守卫失败语义和未处理事件策略。|
|**转移语义一致**|明确内部转移、自转移、外部转移和 entry/exit 顺序。|
|**动作短小有界**|entry/exit/transition action 不执行无界 I/O、长延时或阻塞等待。|
|**父状态不越权**|父状态处理共同行为；不通过父状态动作隐式修改所有子状态的私有资源。|
|**复合状态默认路径明确**|进入复合状态时必须有唯一默认初始子状态，或明确要求调用者指定。|
|**历史状态加安全检查**|恢复历史子状态前验证资源、配置、故障和状态有效性。|
|**单一状态所有者**|一个状态机实例尽可能由单一任务串行驱动，减少同步复杂度。|
|**路径与深度有边界**|静态校验父关系无环，运行时查找和路径数组有最大深度保护。|
|**模型和代码一致**|对父子关系、事件传播和进入/退出路径进行自动测试或代码生成。|
|**状态可观测**|日志记录完整活动路径、事件来源和转移原因，而不只输出叶子状态名。|

## 9. 常见错误与避坑指南

|错误代码/做法|根因分析|正确实现|风险影响|
|---|---|---|---|
|子状态找不到转移就直接忽略事件|没有实现向父状态冒泡|按定义的查找策略逐层检查父状态，最终再报告未处理|父状态公共关机、故障处理永远不触发|
|同一事件在父、子状态都有转移，但未定义优先级|事件查找顺序隐含在数组排列或循环细节中|明确“最内层优先”或其他规则，并用单元测试固化|不同生成顺序导致运行行为改变|
|只更新 `active_state`，不执行 exit/entry 路径|将 HSM 简化成普通枚举状态，漏掉层次生命周期|计算 LCA，按顺序执行退出、转移动作、状态更新和进入|资源未释放、重复初始化、状态与外设不一致|
|目标是复合状态却没有默认子状态|进入父状态后无法确定活动叶子|声明唯一初始子状态，或由明确的入口转移选择子状态|HSM 进入不完整配置，后续事件无处处理|
|以为正交区域等于自动并行线程|混淆建模并发与运行时并发|明确执行任务、共享数据所有权与同步机制|竞态、重复处理和错误的实时性假设|
|父状态的 `exit` 动作释放仍被其他子状态使用的资源|父状态资源生命周期与子状态依赖不清|设计所有子状态共同遵守的生命周期契约，或调整资源拥有者|使用已释放资源、重连失败|
|任意恢复历史状态|历史状态可能来自旧配置或故障前不安全阶段|对历史子状态做合法性与安全条件校验，必要时回退默认状态|恢复到不安全或过期模式|
|父关系数组形成环|手工维护父关系，缺少静态验证|构建期检查根状态、父节点合法性和无环性|事件冒泡死循环或越界访问|

## 10. 多机制组合使用方案

### HSM + RTOS 单一事件循环 + 定时器 token + 状态追踪

```
ISR/驱动/业务模块
        │ 事件
        ▼
有界事件队列
        │
        ▼
HSM 所有者任务
  ├── 从叶子状态向父状态查找
  ├── 计算转移的 LCA
  ├── 执行 exit → transition action → entry
  ├── 管理状态超时和 token
  └── 向驱动所有者任务提交命令
        │
        └── 完成/失败事件再入队
```

组合设计要点：

- HSM 状态只由一个任务更新，避免多个任务同时改活动状态路径。
- 定时器回调只投递事件，不直接调用状态机的转移函数。
- 需要异步执行的硬件操作由驱动所有者任务完成，HSM 通过结果事件推进。
- 父状态可负责共同资源生命周期，但设备节点和驱动资源应有明确所有者。
- 转移日志记录完整路径，如 `Operational.Active -> Stopping`，并记录事件和事务 token。
- 队列满、未知事件、过期超时和动作提交失败均应有可观测计数。

### HSM 状态路径与 LCA 辅助逻辑

以下为路径算法的概念示例，假设状态树是单父节点、单区域，并且父关系经静态校验无环：

```
#define HSM_MAX_DEPTH 16U

struct state_path {
    enum hsm_state states[HSM_MAX_DEPTH];
    size_t length;
};

static int build_path(enum hsm_state leaf, struct state_path *path)
{
    if (path == NULL || !valid_state(leaf)) {
        return HSM_INVALID;
    }

    path->length = 0U;
    enum hsm_state state = leaf;

    for (size_t i = 0U; i < HSM_MAX_DEPTH; ++i) {
        path->states[path->length++] = state;

        if (state == HSM_STATE_ROOT) {
            /* 反转为 Root → ... → Leaf */
            for (size_t left = 0U, right = path->length - 1U;
                 left < right;
                 ++left, --right) {
                enum hsm_state tmp = path->states[left];
                path->states[left] = path->states[right];
                path->states[right] = tmp;
            }
            return HSM_OK;
        }

        if (!valid_state(g_parent[state]) || g_parent[state] == state) {
            return HSM_HIERARCHY_INVALID;
        }

        state = g_parent[state];
    }

    return HSM_HIERARCHY_INVALID; /* 超深或存在循环 */
}
```

实际转移执行还需对源路径和目标路径求 LCA，并定义 entry/exit 回调。若目标是复合状态，还要沿默认子状态补足进入路径。不要把此片段直接当作完整 UML 运行时。

## 11. 工业级实际案例分析

### 案例一：电池管理系统工作模式

**需求**：设备有上电初始化、正常运行、低功耗、充电、故障和关机流程。正常运行下还包含空闲与主动采样；关机、故障和部分安全动作由多个子模式共享。

**架构设计**：

```
Root
├── Initializing
├── Operational
│   ├── Idle
│   ├── Sampling
│   └── Charging
├── LowPower
├── Fault
└── ShuttingDown
```

**设计要点**：

- `Operational` 父状态处理共同的传感器健康检查和普通关机请求。
- 严重过压或过温关断不依赖普通事件队列，应由硬件保护链路或有明确上界的安全路径执行。
- 低功耗恢复时先校验电源、时钟和采样配置，再决定恢复到 `Idle` 还是 `Sampling`。
- 故障恢复应是显式状态路径，不通过直接写状态枚举跳过安全检查。
- 记录活动路径和故障原因，便于现场定位进入故障状态前的上下文。

### 案例二：通信协议控制器

**需求**：设备包含断开、连接、鉴权、已连接和退避状态；连接阶段与鉴权阶段共享取消、断链和设备关闭行为。

**架构设计**：

```
Session
├── Disconnected
├── Connecting
├── Authenticating
├── Online
└── Backoff
```

**设计要点**：

- `Session` 父状态处理 `shutdown`、`cancel` 等共同事件。
- 子状态优先处理特定事件；父状态提供兜底行为。
- 每个连接事务携带 generation，迟到的连接成功或超时事件被拒绝。
- 进入 `Online` 后不会重启父状态资源；`Connecting → Authenticating` 等兄弟状态转移只退出相应子状态。
- 若协议超时和应用超时不同，使用不同事件和定时器，不共用含义模糊的 `TIMEOUT`。

### 案例三：固件升级流程

**需求**：升级系统有下载、验证、写入和重启确认阶段；这些阶段共享取消、低存储空间处理和升级事务追踪。

**架构设计**：

```
Upgrade
├── Preparing
├── Downloading
├── Validating
├── Writing
├── PendingReboot
├── Confirming
└── Recovery
```

**设计要点**：

- `Upgrade` 父状态拥有升级事务 ID、总体超时和公共取消规则。
- 各子状态负责阶段专属超时和资源释放，避免父状态承担所有细节。
- 跨重启需要恢复的子状态使用稳定持久化 ID，不直接持久化生成的枚举序号。
- 恢复时校验镜像、分区和启动标记，再决定进入 `Confirming` 或 `Recovery`。
- `Writing` 中的 Flash 操作由专属服务执行，HSM 通过完成/失败事件推进。

## 12. 高频问题深度答疑

### 1. HSM 相比扁平 FSM 什么时候真正有价值？

当多个子状态共享相同事件处理、entry/exit 行为或安全规则，且这些共享关系能被清晰放在父状态时，HSM 才有明显价值。若状态少且没有重复行为，HSM 只会增加父子传播和转移路径的理解成本。

### 2. 父状态和子状态都能处理同一事件时，哪个优先？

常见语义是先检查当前最深的子状态，再向父状态冒泡，因而子状态有机会覆盖父状态行为。但这不是所有工具和自研实现都默认一致。应在项目规范中明确，并用测试锁定行为；安全关键事件最好避免含糊的覆盖关系。

### 3. 守卫失败后要不要继续向父状态查找？

存在不同合理语义：守卫失败后继续向父状态查找，或认为当前状态已消费该事件。继续查找可能让父状态兜底，但也可能意外绕过子状态限制。应按业务语义选择，并保证生成器、运行时和模型工具一致。

### 4. 父状态转移到外部状态时，应该退出哪些状态？

从当前活动叶子向上退出，直到与目标状态的最低共同祖先；目标路径从共同祖先的下一个子状态开始逐层进入。这样能保留共同祖先资源，不会无故退出再进入整个系统。具体 entry/exit 和转移动作顺序应符合项目选用的 UML 语义。

### 5. HSM 是否会降低运行时性能？

可能增加父状态查找和路径计算，但对于多数嵌入式状态机，查找开销通常远小于驱动 I/O 和状态动作。若有硬实时预算，需限制层级深度和候选转移数，并测量最坏路径。相比过度扁平化导致的复杂错误，少量确定的查找成本常是合理权衡。

### 6. 正交区域该用 HSM 还是多个状态机？

如果两个行为维度确实独立变化、可以各自维护自己的状态和事件，通常拆成两个协作状态机更易隔离；若共享同一生命周期和状态对象，正交区域可直观表达。关键是明确谁负责共享资源、跨区域事件怎样同步，以及故障是否级联。

## 13. 课程核心总结

- **HSM 通过父子状态共享行为，减少重复转移并表达生命周期层次。**
- 事件通常从活动叶子向父状态查找，但守卫失败、未处理事件和同事件优先级必须明确。
- 跨层转移要根据最低共同祖先计算退出与进入路径；仅修改当前状态变量并不完整。
- 正交区域代表逻辑并行，不自动提供线程安全或 OS 级并发。
- 历史状态可恢复之前的子状态，但恢复前必须验证安全性和资源有效性。
- 设计应控制层级深度、状态树复杂度和动作执行时间；复杂系统可拆分为多个协作状态机。

## 14. 快速参考速查表

|设计问题|建议|
|---|---|
|多个子状态共享事件处理|把公共转移放到父状态|
|同一事件父子状态都处理|明确最深状态优先规则并测试|
|子状态没有匹配事件|按定义的策略向父状态冒泡|
|守卫不成立|明确继续向上查找还是终止处理|
|兄弟状态间转移|退出源子状态，保留共同父状态|
|离开复合状态|退出活动叶子到 LCA 以下的各状态|
|进入复合状态|执行目标路径上的 entry，并进入默认初始子状态|
|同状态更新|使用内部转移，避免误触发 entry/exit|
|恢复此前子状态|使用历史状态或显式记录，并进行安全校验|
|多个独立行为同时运行|多个协作 FSM 或正交区域|
|父子层级形成循环|构建期拒绝，运行时设置最大深度防护|

|对比维度|扁平 FSM|HSM|
|---|---|---|
|状态关系|无层级|父子层级|
|公共事件行为|重复定义|可在父状态定义|
|转移执行|简单状态变更|需处理事件传播和路径|
|数据结构|一个状态值|活动路径或叶子状态 + 父关系|
|主要收益|简洁、易直接实现|复用共同行为，控制状态爆炸|
|主要风险|重复逻辑和转移膨胀|事件冒泡和 entry/exit 语义复杂|

## 15. 学习效果自检

- 能判断哪些行为适合放在父状态，哪些属于子状态专属行为。
- 能描述事件从活动叶子向父状态查找的过程。
- 能解释守卫失败后向上冒泡的两种语义及各自风险。
- 能基于源状态路径和目标状态路径计算最低共同祖先。
- 能正确区分内部转移、自转移和跨层外部转移。
- 能说明正交区域与 RTOS 并行任务之间的区别。
- 能为父关系循环、过深层级和复合状态缺失默认子状态设计检查。
- 能测试 entry/exit 动作、父状态公共转移、旧超时和未处理事件。

## 16. 实践与进阶路径

1. **建模实战**：将一个扁平连接状态机改造成 `Session` 父状态与多个子状态，比较转移数量和可读性。
2. **语义实战**：分别实现“守卫失败后继续冒泡”和“当前层消费事件”两种规则，用测试验证边界行为。
3. **路径实战**：实现单区域 HSM 的祖先链、LCA、exit/entry 顺序和默认子状态进入逻辑。
4. **实时实战**：测量最大层级、最大转移候选数下的分派时间，并限制进入/退出动作执行时间。
5. **恢复实战**：为升级流程增加历史状态或显式恢复状态，注入掉电和迟到事件，验证恢复安全性。
6. **工具实战**：将 HSM 模型与生成代码、转移覆盖报告和状态路径日志集成到 CI。
7. **进阶方向**：研究 UML 复合状态与历史伪状态、正交区域、HSM 运行时语义、模型检查，以及嵌入式安全状态机的形式化验证。