
## 1. 学习目标

|层级|本课能力产出|
|---|---|
|**理解**|理解 UML 状态图中的状态、转移、事件、守卫条件、动作、复合状态和正交区域；区分状态图与流程图。|
|**掌握**|从需求中识别状态、事件和合法转移，并使用规范的状态转移标签表达行为。|
|**精通**|建模层次状态、并发区域、历史状态、超时、异常恢复及状态机与 RTOS 任务的执行边界。|
|**能够设计**|为设备生命周期、通信协议、升级流程或故障管理设计可验证、可追踪、可由代码生成或手工实现的 UML 状态机。|

## 2. 前置要求

- **知识要求**：熟悉事件驱动设计、RTOS 任务和队列、定时器、异常处理、接口契约与故障恢复。
- **技能要求**：能将需求整理成状态表和转移表；能用 PlantUML、建模工具或 UML 工具绘制状态图；能编写状态转移单元测试。

## 3. 技术概述

**UML 状态图（State Machine Diagram）** 描述一个对象或系统在生命周期内，如何根据事件、条件和动作在不同状态之间转换。它关注“系统当前处于什么状态，以及在该状态下收到事件会发生什么”。

典型应用包括：

- 设备启动、连接、运行、待机和关机生命周期。
- 通信协议握手、重传、超时和断链恢复。
- 固件升级的下载、校验、写入、验证与回滚。
- 安全监控、故障锁存和恢复流程。
- 用户界面或控制器的模式切换。

### UML 状态机基本元素

|元素|含义|示例|
|---|---|---|
|**状态**|对象在一段时间内满足的条件或执行模式|`Disconnected`、`Connected`|
|**转移**|从一个状态到另一个状态的规则|`Disconnected → Connecting`|
|**触发事件**|触发转移的输入|`connect_request`、`timeout`|
|**守卫条件**|转移允许发生的布尔条件|`[credentials_valid]`|
|**效果动作**|转移成功时执行的动作|`/ start_handshake`|
|**进入动作**|进入状态时执行的动作|`entry / start_timer`|
|**退出动作**|离开状态时执行的动作|`exit / cancel_timer`|
|**初始伪状态**|选择状态机初始路径的标记|`[*] → Initializing`|
|**终止状态**|状态机生命周期结束|`Stopped → [*]`|
|**复合状态**|内部包含子状态的状态|`Operational` 包含 `Idle/Active`|
|**正交区域**|同一复合状态中并行运行的区域|通信状态与传感器状态并行|

常见转移标签记法：

```
事件 [守卫条件] / 效果动作
```

例如：

```
connect_request [credentials_valid] / start_handshake
```

**状态图不是流程图。** 流程图主要描述一段控制流程；状态图描述对象在不同稳定状态下对输入的响应。若模型中只有一条从开始走到结束的路径、没有清晰的持续状态，可能更适合活动图或流程图。

## 4. 核心特性横向对比

|建模方式|主要表达|优势|主要风险|适用场景|
|---|---|---|---|---|
|**枚举 + switch**|单层有限状态与事件处理|代码简单，资源可控|状态和转移增多后易散乱|小型、稳定、单层状态机|
|**UML 状态图**|状态、转移、层次、并发和动作|语义清晰，便于评审和验证|图过大、图代码不一致|生命周期和复杂协议建模|
|**状态模式（面向对象）**|每个状态封装行为|状态行为局部化，扩展方便|类数量、动态分派和对象管理开销|C++ 复杂业务对象|
|**事件表驱动状态机**|数据表描述转移规则|易检查、可自动生成|动作回调和守卫接口需严格设计|中型状态机、配置化或代码生成|
|**状态机代码生成**|模型生成实现代码|降低模型与代码偏差|工具链、生成器与可读性要求高|多版本协议、安全关键项目|
|**层次状态机（HSM）**|父子状态与继承转移|减少重复状态和转移|父状态行为与优先级可能不直观|具有共同生命周期行为的复杂设备|

选择不是“图还是代码”的二选一。工业项目通常以状态图作为可评审规格，再用表驱动、手写 switch 或代码生成实现，并通过转移测试保持一致。

## 5. 底层原理与功能特性深度解析

### 5.1 从需求中提取状态

状态不应只是动作名称。`Sending` 是持续阶段，通常是状态；`send_packet()` 是一次动作，不是状态。

可用以下问题识别状态：

1. 在该阶段系统能否持续停留一段时间？
2. 在此期间允许的事件是否与其他阶段不同？
3. 是否有进入该阶段时的初始化动作或超时？
4. 故障恢复时是否需要知道自己处于该阶段？

若答案大多为“否”，它可能只是动作，而不是状态。

以设备连接管理为例，可识别：

```
Disconnected → Connecting → Online
                    │
                    └→ Backoff → Connecting
Online → Disconnected
任意非停止状态 → Fault
Fault → Recovering → Disconnected
```

状态粒度需匹配可观测行为。例如，把所有连接过程合并为 `Busy` 会隐藏“正在握手”“正在等待退避”的超时与错误策略；拆成几十个微状态又会增加维护成本。

### 5.2 UML 状态图示例

下面用 PlantUML 展示单连接管理状态机：

```
@startuml
[*] --> Disconnected

Disconnected : entry / clear_session()
Disconnected --> Connecting : connect_request [credentials_valid] / start_connect_timer()
Disconnected --> Fault : connect_request [!credentials_valid] / report_invalid_config()

Connecting : do / perform_handshake()
Connecting --> Online : handshake_ok / cancel_connect_timer()
Connecting --> Backoff : connect_failed / schedule_retry()
Connecting --> Backoff : connect_timeout / schedule_retry()

Backoff : entry / start_backoff_timer()
Backoff --> Connecting : retry_timer_expired [retry_budget_remaining] / increment_retry()
Backoff --> Fault : retry_timer_expired [!retry_budget_remaining] / report_exhausted()

Online --> Disconnected : disconnect_request / close_session()
Online --> Disconnected : link_lost / clear_session()

Fault --> Recovering : recover_request [hardware_ready] / reset_link()
Recovering --> Disconnected : recovery_complete
Recovering --> Fault : recovery_failed / report_recovery_failure()

Disconnected --> [*] : shutdown_request
@enduml
```

建模评审时要确认：

- 每个触发事件是否可能发生在该状态。
- 超时事件是否与定时器的启动和取消一一对应。
- 守卫条件是否互斥，或是否定义转移优先级。
- 重试预算、退避时长和错误上报是否有明确边界。
- `do / perform_handshake()` 是持续行为还是阻塞函数；在 RTOS 中通常应改为异步步骤或单独任务。

### 5.3 事件、守卫与动作的执行顺序

常见事件处理语义是**运行到完成（run-to-completion）** ：

1. 状态机接收一个事件。
2. 在当前状态及其父状态中查找可用转移。
3. 检查触发事件和守卫条件。
4. 执行退出动作、转移动作和进入动作。
5. 完成本次事件处理后，再处理下一个事件。

不同 UML 工具或代码生成器对复合状态、内部转移及动作顺序的细节可能存在差异。项目应在状态机规范中明确采用的规则，不能依赖建模工具的隐含默认值。

**守卫条件应无副作用**：

```
[retry_count < RETRY_LIMIT]
```

适合作为守卫。以下写法不适合作为守卫：

```
[send_packet_and_increment_counter()]
```

后者既判断条件又产生副作用，若守卫被重复评估，行为可能变化。

动作应尽可能短且有界。状态机处于控制任务中时，进入动作不应执行无上界的网络调用、存储擦除或长时间阻塞。

### 5.4 内部转移与外部转移

- **外部转移**：离开源状态并进入目标状态，通常会执行退出和进入动作。
- **内部转移**：状态不变，只处理事件，不执行该状态的退出和重新进入。
- **自转移**：从某状态转出再回到自身，可能触发退出与进入动作。

例如，在 `Online` 中收到 `keepalive`：

- 内部转移适合更新活动时间，不重新初始化会话。
- 自转移可能导致 `entry / start_session()` 再次执行，产生意外重连或资源泄漏。

建模时要明确选择哪种转移，尤其要检查状态的 `entry` 和 `exit` 动作是否会重复执行。

### 5.5 复合状态与层次状态

复合状态用于表达共享行为。例如 `Operational` 包含 `Idle` 和 `Active`，而 `shutdown_request` 可以在父状态层处理，避免每个子状态都重复定义。

```
@startuml
[*] --> Initializing
Initializing --> Operational : init_ok
Initializing --> Fault : init_failed

state Operational {
  [*] --> Idle
  Idle --> Active : work_available
  Active --> Idle : work_complete
  Idle --> Fault : device_error
  Active --> Fault : device_error
}

Operational --> Stopping : shutdown_request
Stopping --> [*] : shutdown_complete
@enduml
```

层次状态可减少重复转移，但必须定义事件如何向父状态传播。若子状态没有匹配转移，事件是否交给父状态处理、是否丢弃，都应在项目使用的 UML 语义或实现规范中明确。

### 5.6 正交区域与并发状态

同一设备可能同时具有独立变化的通信状态、电源状态和传感器状态。UML 正交区域可以表达这些并行状态机。

```
@startuml
state Device {
  state Communication {
    [*] --> Disconnected
    Disconnected --> Connected : link_up
    Connected --> Disconnected : link_down
  }
  --
  state Power {
    [*] --> Normal
    Normal --> LowPower : battery_low
    LowPower --> Normal : battery_recovered
  }
}
@enduml
```

正交区域的图形表达不等于实现层面可以无锁并发修改共享数据。实现时需要明确：

- 每个区域是否由同一事件队列串行驱动，还是多个任务分别驱动。
- 跨区域事件的顺序和同步点。
- 共享资源由哪个区域或任务拥有。
- 一个区域进入故障时，其他区域是否继续运行。

如果区域间存在大量互相依赖，强行使用正交区域会制造复杂同步。可考虑拆成独立状态机，并通过明确定义的事件或服务接口协调。

### 5.7 事件与超时建模

超时不是“过了某段时间”这种模糊条件，应表示为可控制的事件或时间触发器：

```
Connecting 进入时启动 connect_timer
Connecting 收到握手成功时取消 connect_timer
Connecting 收到 connect_timeout 时进入 Backoff
```

在 RTOS 中常见实现：

- 使用软件定时器投递 `CONNECT_TIMEOUT` 事件。
- 使用任务绝对截止时间并在事件循环中检查。
- 使用专用状态超时字段，由单一事件循环计算剩余时间。

不要让多个路径无条件共用一个定时器而不校验代次。旧定时器回调可能在取消后迟到，建议用 **generation/token** 将超时事件关联到当前状态实例。

### 5.8 C 语言实现：事件表驱动单层状态机

以下实现采用固定表格、单一事件处理上下文和有界动作。守卫与动作分别调用，便于测试。

```
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

enum link_state {
    LINK_STATE_DISCONNECTED,
    LINK_STATE_CONNECTING,
    LINK_STATE_ONLINE,
    LINK_STATE_BACKOFF,
    LINK_STATE_FAULT,
    LINK_STATE_COUNT
};

enum link_event_type {
    LINK_EVENT_CONNECT_REQUEST,
    LINK_EVENT_HANDSHAKE_OK,
    LINK_EVENT_CONNECT_FAILED,
    LINK_EVENT_CONNECT_TIMEOUT,
    LINK_EVENT_RETRY_TIMEOUT,
    LINK_EVENT_LINK_LOST,
    LINK_EVENT_DISCONNECT_REQUEST,
    LINK_EVENT_RECOVER_REQUEST
};

struct link_event {
    enum link_event_type type;
    uint32_t token;
};

struct link_context {
    enum link_state state;
    uint8_t retry_count;
    uint8_t retry_limit;
    uint32_t active_token;
};

typedef bool (*guard_fn)(const struct link_context *,
                         const struct link_event *);
typedef void (*action_fn)(struct link_context *,
                          const struct link_event *);

struct link_transition {
    enum link_state source;
    enum link_event_type event;
    guard_fn guard;
    action_fn action;
    enum link_state destination;
};

static bool always_true(const struct link_context *ctx,
                        const struct link_event *event)
{
    (void)ctx;
    (void)event;
    return true;
}

static bool retry_available(const struct link_context *ctx,
                            const struct link_event *event)
{
    (void)event;
    return ctx->retry_count < ctx->retry_limit;
}

static bool token_matches(const struct link_context *ctx,
                          const struct link_event *event)
{
    return event->token == ctx->active_token;
}

static void action_start_connect(struct link_context *ctx,
                                 const struct link_event *event)
{
    (void)event;
    ctx->active_token++;
    link_timer_start(ctx->active_token);
    link_driver_start_connect(ctx->active_token);
}

static void action_clear_session(struct link_context *ctx,
                                 const struct link_event *event)
{
    (void)event;
    link_timer_cancel();
    link_driver_close();
}

static void action_schedule_retry(struct link_context *ctx,
                                  const struct link_event *event)
{
    (void)event;
    link_timer_cancel();
    ctx->retry_count++;
    link_timer_start_backoff(ctx->active_token);
}

static void action_reset_retries(struct link_context *ctx,
                                 const struct link_event *event)
{
    (void)event;
    ctx->retry_count = 0U;
    link_timer_cancel();
}

static const struct link_transition transitions[] = {
    {
        LINK_STATE_DISCONNECTED, LINK_EVENT_CONNECT_REQUEST,
        always_true, action_start_connect, LINK_STATE_CONNECTING
    },
    {
        LINK_STATE_CONNECTING, LINK_EVENT_HANDSHAKE_OK,
        token_matches, action_reset_retries, LINK_STATE_ONLINE
    },
    {
        LINK_STATE_CONNECTING, LINK_EVENT_CONNECT_FAILED,
        token_matches, action_schedule_retry, LINK_STATE_BACKOFF
    },
    {
        LINK_STATE_CONNECTING, LINK_EVENT_CONNECT_TIMEOUT,
        token_matches, action_schedule_retry, LINK_STATE_BACKOFF
    },
    {
        LINK_STATE_BACKOFF, LINK_EVENT_RETRY_TIMEOUT,
        retry_available, action_start_connect, LINK_STATE_CONNECTING
    },
    {
        LINK_STATE_ONLINE, LINK_EVENT_LINK_LOST,
        always_true, action_clear_session, LINK_STATE_DISCONNECTED
    },
    {
        LINK_STATE_ONLINE, LINK_EVENT_DISCONNECT_REQUEST,
        always_true, action_clear_session, LINK_STATE_DISCONNECTED
    }
};

int link_fsm_dispatch(struct link_context *ctx,
                      const struct link_event *event)
{
    if (ctx == NULL || event == NULL ||
        ctx->state >= LINK_STATE_COUNT) {
        return -1;
    }

    for (size_t i = 0U;
         i < sizeof(transitions) / sizeof(transitions[0]);
         ++i) {
        const struct link_transition *tr = &transitions[i];

        if (tr->source != ctx->state || tr->event != event->type) {
            continue;
        }

        if (tr->guard == NULL || !tr->guard(ctx, event)) {
            continue;
        }

        if (tr->action != NULL) {
            tr->action(ctx, event);
        }

        ctx->state = tr->destination;
        return 0;
    }

    return -2; /* 未匹配事件：由调用方记录或按策略处理。 */
}
```

该示例用于说明结构，不是完整生产代码。生产实现还要补充：

- 初始化函数、合法状态检查和并发访问保护。
- 未匹配事件的分类策略，区分无效输入、过期超时和当前状态不支持。
- `active_token` 的回绕处理，或使用不会歧义的序号策略。
- `action_start_connect()` 可能失败时如何处理。更稳妥的做法是让动作返回状态，再由状态机投递失败事件或直接进入故障状态。
- 动作不得阻塞等待连接完成；驱动完成应以事件反馈。
- 同一个事件若匹配多个守卫转移，要规定转移优先级，并确保守卫互斥。

## 6. 性能量化分析

### 6.1 查表与状态分支成本

状态机本身通常只需保存当前状态、事件数据和少量上下文。事件表线性搜索的最坏比较次数为 `N`：

Cdispatch≤N×Ccompare+Cguard+CactionCdispatch​≤N×Ccompare​+Cguard​+Caction​

若状态和事件数量较大，可用二维表、按状态索引的表或生成代码降低查找成本。优化前应先测量；在许多嵌入式场景中，I/O 动作时间远大于状态分派时间。

### 6.2 RAM 估算

状态机静态 RAM 近似由以下部分组成：

RAMFSM=sizeof(context)+sizeof(transition table)+RAMevent queue+RAMtimersRAMFSM​=sizeof(context)+sizeof(transition table)+RAMevent queue​+RAMtimers​

假设状态值和事件类型均为 32 位整数，状态表中每条转移包含两个枚举、两个函数指针和一个目标状态，实际大小受 ABI、对齐和指针宽度影响。应使用目标编译器的 `sizeof` 和 map 文件确认，不能仅按字段大小相加。

### 6.3 端到端时间预算

状态机处理事件的时间为：

Tevent=Tqueue wait+Tdispatch+Tguard+Taction+TschedulerTevent​=Tqueue wait​+Tdispatch​+Tguard​+Taction​+Tscheduler​

若进入动作里调用网络、文件系统或锁等待，`T_action` 可能无界，这会破坏事件循环的实时性。应将外部操作提交给拥有该资源的任务，完成后再以事件反馈。

**计算示例，不是实测数据**：假设目标 MCU 为 120 MHz，测得一次状态表扫描最多检查 20 条记录，每条比较路径平均 10 周期，则纯比较成本约为：

20×10/120 000 000≈1.67 μs20×10/120000000≈1.67 μs

这不是平台通用数据，也不包含守卫、动作、总线访问和抢占。项目应以目标板、目标优化等级和最坏事件路径实测。

### 6.4 测试与测量方法

|测量项目|方法|记录内容|
|---|---|---|
|分派开销|用硬件计数器包围 dispatch|状态、事件类型、匹配深度|
|最坏动作时间|对每个动作入口和出口打点|正常、错误、重试路径|
|事件等待时间|事件携带产生时间戳，处理时计算|P50、P99、最大观测值|
|队列占用|统计事件队列高水位|满队列、丢弃和拒绝数|
|超时正确性|注入边界附近的定时器事件|迟到超时、旧 token、取消竞态|
|状态覆盖|遍历状态—事件组合|合法转移、非法转移与守卫分支|

### 6.5 瓶颈分析与优化手段

- 若状态数量小，`switch` 通常简单且容易由编译器优化。
- 若事件表很大，按状态建立索引或使用生成代码，避免扫描整个表。
- 若动作耗时长，优先把动作异步化，而非优化状态查找。
- 若事件队列积压，先检查生产速率、动作耗时和优先级，再调整队列深度。
- 避免在高优先级路径使用动态内存、字符串匹配、运行时反射或不受控日志。
- 状态机对单次事件应保持短小且可预测；需要执行长流程时使用分阶段状态，而不是阻塞动作。

## 7. 应用场景选型指南

```
行为是否依赖“当前所处阶段”？
├─ 否
│  └─ 普通函数、数据流或策略逻辑可能更合适
└─ 是
   ├─ 状态少、转移稳定、行为简单
   │  └─ 枚举 + switch
   ├─ 有共享行为、层级和大量重复转移
   │  └─ UML 层次状态机（HSM）
   ├─ 规则适合静态表描述，且需批量验证
   │  └─ 事件表驱动状态机
   ├─ 多条生命周期真正并行
   │  └─ 正交区域或多个协作状态机
   └─ 状态机安全关键且模型需审核
      └─ UML 模型 + 生成代码/形式化检查 + 转移覆盖测试

是否存在硬实时路径？
├─ 是 → 保证状态处理和动作有界，外部 I/O 异步化
└─ 否 → 可采用任务队列、日志和较丰富的恢复流程

状态图是否已变成难以阅读的巨型图？
├─ 是 → 使用复合状态、子状态机或拆分协作对象
└─ 否 → 维持明确、可审查的局部模型
```

|典型场景|推荐建模方式|理由|
|---|---|---|
|设备启动和关机|层次状态机|各阶段具有不同动作、超时和错误恢复|
|网络连接管理|状态机 + 重试定时器|连接、退避和故障有明确状态语义|
|简单按键去抖|小型单层状态机|状态少，行为容易枚举测试|
|OTA 升级|状态机 + 持久化事务记录|需要恢复阶段、超时与回滚|
|高速控制算法|实时循环 + 局部状态机|保持控制周期确定，避免通用事件队列抖动|
|多个独立子系统并发|多个协作状态机|比一个包含所有状态的巨型机器更易维护|

## 8. 工程最佳实践

|设计原则|工程要求|
|---|---|
|**状态定义可观察**|状态表示可辨认的行为或稳定阶段，不用动作名称冒充状态。|
|**事件分类清晰**|区分外部事件、内部完成事件、超时事件和错误事件。|
|**守卫纯函数化**|守卫只读上下文，不产生副作用，不因重复评估改变结果。|
|**动作有界**|状态动作不执行无界阻塞；耗时 I/O 由专属服务异步完成。|
|**转移完整**|明确未匹配事件的策略，并覆盖非法、过期和重复事件。|
|**互斥守卫**|同一状态、同一事件下的多条转移守卫应互斥，或定义明确优先级。|
|**超时有代次**|超时携带 token、generation 或事务 ID，忽略取消后迟到的旧超时。|
|**状态改变原子化**|对外发布状态变化前，确保上下文更新完成；并发访问由单一事件循环或锁保护。|
|**区分状态与数据**|高频数值、计数器或测量值不应全部编码成状态，状态机只表达行为模式。|
|**模型与代码一致**|使用转移表测试、代码生成或模型审查防止图与实现漂移。|
|**日志不扰动实时性**|记录状态转移和事件摘要；高频路径使用缓冲日志而非同步格式化输出。|
|**安全关键动作独立**|硬件关断等动作不得依赖可能阻塞、积压或丢失的普通业务事件队列。|

## 9. 常见错误与避坑指南

|错误代码/建模方式|根因分析|正确实现|风险影响|
|---|---|---|---|
|`case STATE_CONNECTING: blocking_connect();`|将长时间阻塞操作放入事件处理路径|启动异步连接并返回；成功、失败或超时作为后续事件|事件循环卡死，其他故障和停止请求无法处理|
|超时回调只发送 `TIMEOUT`，没有关联 token|旧定时器在状态已变化后迟到，误伤新连接|超时事件携带 generation/token，只处理当前事务的超时|刚连接成功就被旧超时断开|
|用自转移处理当前状态内的普通更新|自转移可能执行退出和进入动作，重新初始化资源|使用内部转移或明确的内部动作|定时器重启、会话重建、资源泄漏|
|守卫中执行 `retry_count++`|守卫可能多次评估，且条件判断产生副作用|守卫只判断；副作用放在转移动作中|重试次数跳变、测试结果依赖调用次数|
|一个 `ERROR` 状态承载所有错误和恢复行为|不同故障所需的恢复动作、超时和权限不同|按恢复策略分故障子状态，或用错误类型数据驱动明确动作|错误覆盖、恢复逻辑过度泛化|
|未定义未知事件的处理|代码默认忽略所有未匹配事件|分类记录：状态不支持、无效输入、过期事件或版本不兼容|协议错误和状态机缺陷无法诊断|
|把并发区域画成并发线程|UML 并发状态区域表达逻辑正交，不等同于操作系统线程|明确执行模型、同步和资源所有者|共享数据竞态、错误的实时性假设|
|图中状态与代码枚举不断分叉|手工维护没有自动检查与转移测试|以状态图为规格，生成代码或自动比较转移表；做覆盖测试|文档失真，评审无法确认真实行为|

## 10. 多机制组合使用方案

### UML 状态机 + RTOS 事件队列 + 定时器 + 驱动所有者任务

```
外部输入 / ISR / 驱动完成
            │
            ▼
       有界事件队列
            │
            ▼
    状态机事件循环（单一所有者）
       ├── 检查当前状态与守卫
       ├── 执行短小、有界的状态动作
       ├── 更新状态与事务 token
       ├── 启动/取消软件定时器
       └── 向驱动任务提交命令
                     │
                     ▼
              驱动所有者任务
                     │ 完成/失败事件
                     └──────────────→ 事件队列
```

设计原则：

1. **单一状态所有者**：一个任务串行处理状态机事件，减少状态数据并发写入。
2. **驱动独占资源**：状态机提交命令，不直接从多个任务操作同一外设。
3. **定时器事件化**：定时器只投递事件，不在定时器回调中直接执行复杂状态转移。
4. **命令与结果分离**：`START_CONNECT` 是命令，`CONNECT_SUCCEEDED` 是结果事件。
5. **过期事件过滤**：连接事务、升级事务等带 generation 或 request ID。
6. **动作失败显式建模**：命令提交失败、设备执行失败、超时分别有清晰处理路径。

### 状态机测试框架示意

```
struct fsm_test_case {
    enum link_state initial_state;
    struct link_event event;
    uint8_t retry_count;
    enum link_state expected_state;
};

static const struct fsm_test_case test_cases[] = {
    {
        LINK_STATE_DISCONNECTED,
        { LINK_EVENT_CONNECT_REQUEST, 0U },
        0U,
        LINK_STATE_CONNECTING
    },
    {
        LINK_STATE_CONNECTING,
        { LINK_EVENT_HANDSHAKE_OK, 1U },
        0U,
        LINK_STATE_ONLINE
    },
    {
        LINK_STATE_CONNECTING,
        { LINK_EVENT_CONNECT_TIMEOUT, 99U },
        0U,
        LINK_STATE_CONNECTING /* 旧 token，应拒绝转移 */
    }
};
```

测试中应注入假的时钟、定时器、驱动和日志接口，验证**状态、动作调用次数、定时器状态和输出命令**，而不只检查最终枚举。测试钩子可替换示例中的硬件函数，以避免单元测试触碰真实设备。

## 11. 工业级实际案例分析

### 案例一：设备联网与断线恢复

**需求**：设备上电后读取配置、建立网络、完成认证；断线后按退避策略重连；配置错误需等待人工修复。

**架构设计**：

```
Initializing
  → Disconnected
  → Connecting
  → Authenticating
  → Online
  → Backoff
  → Connecting
  → Fault
```

**设计要点**：

- 将网络连接和认证分成不同状态，因为超时、凭据错误和链路错误的恢复策略不同。
- 每次重连生成事务 token，迟到的认证结果或超时不能覆盖新的会话。
- `Online` 中收到重复链路事件应具备幂等性。
- 网络操作在网络驱动或网络库任务中执行，状态机只发起命令并接收结果。
- 记录状态转移原因、连接尝试数和最后成功时间，便于现场诊断。

### 案例二：工业设备固件升级

**需求**：升级需经过下载、哈希校验、签名验证、分区写入、镜像校验、切换启动项和启动确认；掉电后可恢复或回滚。

**架构设计**：

```
Idle
 → Downloading
 → VerifyingHash
 → VerifyingSignature
 → WritingImage
 → VerifyingImage
 → PendingReboot
 → ConfirmingBoot
 → Complete

任一失败 → Recovery / Rollback / Fault
```

**设计要点**：

- 每个阶段都有明确输入、成功事件、失败事件、超时和可重试策略。
- 当前升级事务 ID 随事件传递，拒绝上一轮升级的迟到事件。
- 对需跨重启恢复的阶段，状态持久化采用版本化、校验和及原子更新。
- “写入完成”不等于“升级成功”；启动确认需等待新镜像执行健康检查。
- 签名验证和启动回滚应由可信启动链保障，不能仅依赖普通业务状态机。

### 案例三：传感器健康监控与故障恢复

**需求**：设备监控传感器初始化、正常采样、短时异常、连续失效和恢复过程。业务需要区分临时丢样与硬件故障。

**架构设计**：

```
Uninitialized
 → Initializing
 → Healthy
 → Degraded
 → Fault
 → Recovering
 → Healthy
```

**设计要点**：

- 使用连续失败计数、最后有效样本时间和错误类别作为状态转移输入。
- 守卫条件保持纯函数化，计数更新放到事件处理动作中。
- `Degraded` 可继续提供带质量标志的数据，`Fault` 则应明确是否输出默认值、停止控制或切换冗余传感器。
- 恢复动作需限制重试频率，避免总线复位风暴。
- 对安全相关传感器，失效处理应由安全需求定义，不能只依赖一般性“恢复成功”逻辑。

## 12. 高频问题深度答疑

### 1. 怎样判断一个概念是状态还是动作？

状态是系统可停留的行为阶段，并且期间允许的输入或行为与其他阶段不同；动作是进入、离开或处理事件时执行的一次操作。例如 `Connecting` 是状态，`send_handshake()` 是动作。用动作名堆出很多“状态”会让图难以表达真实生命周期。

### 2. 状态机应由一个任务处理吗？

若状态共享多、事件顺序重要，单一事件循环通常最容易保证确定性和一致性。并行状态机可以分别由不同任务驱动，但需要定义同步、资源所有权、事件顺序和跨状态机事务。UML 的并发区域本身不提供线程安全。

### 3. 队列中的事件迟到或过期怎么办？

事件可带事务 ID、序号或 generation。处理前验证它是否仍属于当前状态实例；不属于时记录为过期事件并忽略或采取补偿动作。时间戳可用于判断数据年龄，但不能替代事务身份和因果顺序。

### 4. 一个状态是否可以有多个相同事件的转移？

可以，但守卫条件必须互斥，或者规定优先级和求值顺序。若两个守卫同时为真，结果依赖实现遍历顺序，会产生模型歧义。应在模型校验或单元测试中验证守卫覆盖和互斥性。

### 5. 什么时候需要层次状态机？

多个子状态共享相同事件处理、退出行为或安全约束时，复合状态可减少重复。例如多个运行子状态都支持 `shutdown_request`。若父子状态的事件传播规则难以理解，或频繁跨层跳转，应拆成协作状态机或重新划分状态边界。

### 6. UML 状态图能保证代码正确吗？

不能。它能提高行为表达和评审质量，但最终正确性依赖模型与代码一致、转移测试覆盖、并发与时序分析，以及目标板故障注入。模型检查可发现部分死锁、不可达状态和矛盾守卫，但不会自动证明未建模的硬件行为正确。

## 13. 课程核心总结

- **UML 状态图描述对象如何在事件驱动下从一种持续状态转到另一种状态。**
- 状态、事件、守卫和动作要有明确语义；守卫应纯函数化，动作应有界。
- 复合状态可消除重复；正交区域表达逻辑并行，不代表实现自动线程安全。
- 超时要作为可追踪事件建模，并通过 token 或 generation 防止旧定时器事件误触发。
- 状态机适合有阶段和生命周期的行为，不应取代所有函数调用、数据流和控制算法。
- 工业实现应通过单一状态所有者、转移表测试、事件追踪和故障注入保持模型与代码一致。

## 14. 快速参考速查表

|设计问题|推荐做法|
|---|---|
|状态还是动作？|能持续存在且影响可接受行为的是状态；一次性执行的是动作|
|转移标签如何写？|`事件 [守卫] / 动作`|
|守卫是否有副作用？|不允许；副作用放入转移动作|
|长时间硬件操作放在哪里？|由拥有设备的任务异步执行，完成后投递结果事件|
|如何防旧超时？|使用 token、generation 或事务 ID|
|多状态共享关机逻辑？|使用复合状态或父状态转移|
|多个独立生命周期并行？|正交区域或多个协作状态机，并明确同步|
|未匹配事件如何处理？|分类记录：不支持、过期、非法或版本不兼容|
|状态机何时需要持久化？|状态跨重启影响事务恢复或安全决策时|
|如何避免模型与代码偏离？|代码生成、转移表驱动、自动测试和模型审查|

|方案|适合规模|优势|风险|
|---|---|---|---|
|`switch` 状态机|小型单层机器|简洁、易调试|逻辑散落、转移遗漏|
|转移表|中型、规则较规整|易遍历、易覆盖测试|守卫优先级和动作接口需设计|
|HSM|有层次与共同行为|减少重复状态转移|事件传播和跨层转移复杂|
|状态模式|C++ 对象行为差异大|状态行为封装|类数量、动态分派成本|
|代码生成|多版本或安全要求高|模型与实现可自动关联|工具链和生成代码审查成本|

## 15. 学习效果自检

- 能从设备需求中识别稳定状态、触发事件、守卫和动作。
- 能解释为什么 `Connecting` 是状态而 `start_connect()` 是动作。
- 能画出超时、失败、重试、恢复和关机路径。
- 能区分内部转移、自转移和外部转移，并说明 entry/exit 动作差异。
- 能解释 UML 正交区域与 RTOS 并行任务的区别。
- 能为旧超时和迟到响应设计 token 或事务 ID 检查。
- 能验证每个状态—事件组合属于合法转移、明确忽略或显式报错。
- 能测量状态机分派、动作执行、队列等待和端到端延迟。

## 16. 实践与进阶路径

1. **建模实战**：为一段设备连接需求绘制 UML 状态图，列出每个状态的 entry/exit 动作、超时和非法事件策略。
2. **转移表实战**：将图转换成 C 事件表，实现守卫、动作和未匹配事件处理。
3. **边界测试**：测试每个状态的每类事件，包括守卫真/假、重复事件、错误事件和旧 token。
4. **定时器实战**：实现启动、取消和迟到超时处理，验证计时器回调与状态机事件队列之间的竞态。
5. **恢复实战**：为固件升级或网络重连设计跨重启恢复状态，并注入掉电、断链和服务重启。
6. **进阶方向**：研究 UML 复合状态与历史状态、状态机模型检查、代码生成、事件溯源、基于状态转移覆盖的测试，以及安全关键系统的形式化验证。