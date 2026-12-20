# 纯函数编排的 Agent，为什么最后迁到了 LangGraph

> 发布日期：2026-09-15
>
> 原文链接：https://github.com/Hccfly/langgraph-agent-migration
>
> 手写 V1 到 LangGraph V2 的迁移记录：哪些代码一行没改，哪些约束逼着我们重写编排层

## 背景

我做了一个 Agent 运行时项目，用来把 Tool Calling、ReAct、多 Agent 协作这些机制一个个实现清楚。V1 是纯手写的，V2 把编排层迁到了 LangGraph。

这篇文章记录迁移过程。但重点不是"LangGraph 有哪些 API"——那看文档就行。重点是：**V1 在什么情况下开始撑不住，以及为什么最后是被约束逼着改的，不是被框架吸引改的。**

先说结论，免得看到一半才发现不是你想的那样：**这次迁移不划算。** 如果只是做一个线性的工具调用循环，手写版更短、更快、也更好调试。真正让 V2 值回票价的，是另外几件事。

---

## V1：一个看起来已经很干净的实现

V1 的核心循环长这样（简化版）：

```python
def run_agent(user_input, session_id=None, max_iterations=10) -> str:
    state = load_session(session_id) if session_id else {"summary": "", "messages": []}
    convo = list(state["messages"]) + [{"role": "user", "content": user_input}]

    for i in range(max_iterations):
        resp = client.chat.completions.create(model=MODEL, messages=build(convo), tools=TOOLS)
        msg = resp.choices[0].message
        convo.append(msg.model_dump())

        if not msg.tool_calls:
            return msg.content          # 有最终答案，返回

        for call in msg.tool_calls:
            result = run_tool(call.function.name, json.loads(call.function.arguments))
            convo.append({"role": "tool", "tool_call_id": call.id, "content": result})

    return "达到最大轮次"
```

从工程审美的角度，这个实现有几个我挺满意的地方：

- **状态是纯函数式的**。整个编排过程没有共享可变对象，`convo` 是函数内的局部变量，进函数、出函数，调用方拿到一个字符串就完事了。想测试？传 `stream=False`，喂个 FakeClient，断言返回值。
- **依赖是显式的**。模型客户端、工具注册表、系统提示词都可以从外面传进来，所以完全离线就能跑评测——不需要网络，不需要 API Key。
- **控制流就是 Python**。`for` 循环、`if` 判断、`return` 退出，任何一个会 Python 的人五秒钟看懂。

我当时的判断是：这就够了，要什么框架。

**这个判断在单轮、线性、同步的场景下是对的。** 问题出在需求变了之后。

---

## 四个约束，把 V1 一个个顶到了墙角

随着功能往上加，需求从"能回答"变成了"能中断、能恢复、能并行、能观测"。四个约束分别踩在 V1 的同一个软肋上。

### 约束一：状态活在调用栈里

`convo` 是局部变量——这是它的优点，也是它的死穴。

局部变量只存在于**函数调用帧**里。想让 Agent 在中途停下来、过一会儿再从原地继续，就必须把调用栈冻住。Python 做不到这件事。

于是我要么把整个循环拆成一堆显式的步骤、把 `convo` 提成参数一层层往下传——那基本上就是在手写一个状态机了；要么放弃"中途暂停"这个需求。

V1 里不是没试过打补丁。为了支持多 Agent 并行，我写过一版拓扑分波：

```python
def _topological_waves(tasks, done):
    """按依赖关系把任务切成一批批的波次"""
```

它能跑，但它是个自由函数，波次进度同样只活在调用帧里。**中断即丢失。**

### 约束二：控制流藏在 Python 语法里

`for` + `if` + `return` 对人是清晰的，对程序是**不可见的**。

我没办法在不执行的情况下回答这些问题："从这个节点出发有哪几条路？""哪些路径一定终止？""循环上限在哪里生效？"

想画一张流程图？得人肉读代码再画。代码一改，图就过期。

### 约束三：并行要重写模型

V1 的多 Agent 是**串行取任务**的：算完一个再算下一个，`prev_results` 一路往后传。

要做到"依赖就绪的任务并发执行"，改动量比想象中大：

- 得引入线程池或者 `asyncio`，于是被迫决定——用哪种并发模型？边界在哪？
- 得保证状态合流时不互相覆盖。当时 `task_results` 是个普通 `dict`，两个分支同时写就是丢数据。
- 得处理部分失败：一个任务挂了，依赖它的下游要阻塞，但不依赖它的分支得继续跑。

这三件事每一件都不难，但**叠起来就是在重写一遍编排层**——而且是不带测试、没有文档、只有我一个人维护的那种重写。

### 约束四：进程重启就归零

这条最致命，因为它是产品级的硬要求。

用户批准一个敏感操作（比如写文件）之前，Agent 应该停下来等人。这个"停"意味着：进程可能要退出，几小时后用户回来点确认，Agent 从断点继续。

V1 没有任何持久化原语。`sessions/<id>.json` 存的是**对话消息**，不是**执行位置**。"执行到哪一步了"这个概念在 V1 里压根不存在。

---

## V2：把控制流和数据都变成显式的

迁移到 LangGraph 之后，同一个循环变成了这样：

```python
class AgentState(TypedDict):
    messages: Annotated[list[dict], operator.add]    # 追加语义
    pending_tool_calls: list[PendingToolCall]
    tool_cache: dict[str, str]
    iteration: int
    max_iterations: int
    answer: str
    stop_reason: str
    trace: Annotated[list[TraceEvent], operator.add]

def build_agent_graph(deps, checkpointer=None, observer=None):
    builder = StateGraph(AgentState)
    builder.add_node("model", model_node)
    builder.add_node("tools", tools_node)
    builder.add_node("force_stop", force_stop_node)

    builder.add_edge(START, "model")
    builder.add_conditional_edges("model", route_after_model,
                                  {"tools": "tools", "end": END, "stop": "force_stop"})
    builder.add_edge("tools", "model")      # 循环边
    builder.add_edge("force_stop", END)

    return builder.compile(checkpointer=checkpointer)
```

对照着看，四个约束是这么被解掉的：

| V1 的局部实现 | V2 的显式声明 | 解掉了什么 |
|---|---|---|
| `for` / `while` 循环 | `model -> tools -> model` 条件环 | 控制流变成图上的边，可以画出来、可以校验 |
| 局部变量 `convo` | `AgentState.messages` + 追加 Reducer | 状态是**可序列化数据**，不再绑在调用帧上 |
| 手写 `if msg.tool_calls` 分发 | `route_after_model` 条件边 | 分支是声明式的，穷举得出所有路径 |
| 局部去重字典 | `AgentState.tool_cache` | 去重结果跟着状态一起持久化 |
| 轮次到顶 `return` | `force_stop` 显式终止节点 | 终止原因成为可断言的字段 |

关键变化只有一条：**状态从"函数内部的东西"变成了"函数之间传递的数据"。** 这一条变了，其余四个约束才有解。

---

## 迁移之后，具体好在哪里

光说结构漂亮没用，说说实际拿到了什么。

### 1. 恢复：从最近的 superstep 继续

接上 SQLite checkpointer 和一个 `thread_id`，长任务就可以跨进程续跑：

```python
# 首次执行，敏感操作前 interrupt 暂停，进程可以退出
graph.invoke({"messages": [...]}, config={"configurable": {"thread_id": session_id}})

# 几小时后，全新进程，从断点继续
graph.invoke(Command(resume={"decisions": [...]}), config={"configurable": {"thread_id": session_id}})
```

要提醒的是：**checkpoint 保证的是"从最近一次成功提交的 superstep 恢复"，它不自动等于外部系统的 exactly-once。** 工具副作用已经完成、节点结果还没提交的那个窗口里崩溃，恢复后这次副作用会重来。生产环境的写操作得自己带业务幂等键。

### 2. 人工审批：副作用之前暂停

敏感工具调用前用 `interrupt` 暂停，支持 approve / reject / edit 三种决策。

这里有个反直觉的坑：**LangGraph 恢复 interrupt 时，会从节点开头重新进入。** 所以 interrupt 之前只能做无副作用的筛选和参数整理，真正的工具调用必须放在 interrupt 返回之后。这个约束不注意，审批一次就会执行两次。

### 3. 并行 DAG：Send + Reducer

多 Agent 从串行改成依赖驱动的并行，靠的是 `Send` 动态分发和 Reducer 合流：

```python
def dispatch_ready(state: MultiAgentState):
    if not state["ready_tasks"]:
        return "summarizer"
    # Send 独享输入：不把无关任务结果或父图整个状态交给分支
    return [Send("executor", {
                "task": task,
                "wave": state["wave"],
                "prior_results": {tid: state["task_results"][tid]
                                  for tid in task["depends_on"]},
            })
            for task in state["ready_tasks"]]
```

每个分支只拿到自己声明的直接前置结果，而不是父图的整个状态表——分支之间天然隔离，只返回自己那一份增量：

```python
# 两个并行分支各自的输出
{"task_results": {1: "60"}}
{"task_results": {2: "56"}}
# Reducer 合流后
{"task_results": {1: "60", 2: "56"}}
```

配合 `Annotated[dict, merge_task_maps]`，同一步多个分支写入不再互相覆盖——冲突 ID 直接抛错，而不是静默丢数据。

### 4. 可观测：图外观察，不污染状态

这个设计我花了点时间才想明白。运行遥测（节点耗时、状态增量、异常）**不应该进 checkpoint**——否则每次观测都会改变被观测的状态。

所以观测器放在图外面，通过节点包装器记录 span：

```python
def observe_node(observer, node, function):
    if observer is None:
        return function                    # 不传观察器时零运行期开销

    @wraps(function)
    def wrapped(state):
        span_id, started, started_ms = observer.node_start(node, state)
        try:
            delta = function(state)
        except Exception as exc:
            observer.node_error(node, span_id, started, started_ms, exc)
            raise
        observer.node_end(node, span_id, started, started_ms, delta)
        return delta

    return wrapped
```

可恢复的工具错误记为业务层的 `ok=false` 留在状态轨迹里；只有逃出节点边界的异常才算 `node_error`。两类失败的语义分开了，评测时才能分别断言。

### 5. 对比评测：两版用同一套题

迁移最容易自欺的地方是：**换了框架，同时也换了提示词、换了模型、换了场景，最后把差异算在框架头上。**

所以两版共用同一套评测器——同样的 8 个场景、同样的 FakeClient、同样的工具契约。在**实际的 SDK 请求边界和工具执行边界**做观测，而不是相信模型声称自己做了什么。

---

## 用数据说话（以及这些数据不能说明什么）

离线基准的结果：

| 版本 | 业务通过率 | 轨迹通过率 | 模型调用 | 工具请求/执行 |
|---|---:|---:|---:|---:|
| V1 手写 | 100% | 100% | 69 | 39 / 36 |
| V2 LangGraph | 100% | 100% | 69 | 39 / 36 |

8 个场景 × 2 个版本 × 3 次重复，共 48 次运行，全部满足预期。请求 39 次、实际执行 36 次，差额来自工具缓存命中去重。

**独立进程恢复实验**才是分出高下的地方：

| 版本 | 最终完成 | 恢复成功 | 重复工具执行 |
|---|---|---:|---:|
| V1 手写 | 是 | 0 / 1 | **2 次** |
| V2 LangGraph | 是 | 1 / 1 | **0 次** |

流程是：同一个三任务计划，task 1/2 完成后子进程退出 → 父进程检查台账确实只有这两次计算 → 用 `subprocess.run()` 启动一个全新的 Python 解释器。V1 从头重跑，V2 靠 `thread_id` 从 SQLite 继续。

结果很直白：**V1 最终也能完成，但把已经算完的两个任务又跑了一遍；V2 一次都没重跑。**

现在说这些数据**不能**说明什么，这部分比上面重要：

- 确定性 Mock 只能证明**控制流和恢复语义**，不能证明开放问题上的真实模型正确率。真实 API 的成功率、延迟、Token 成本，我一个都没测——离线模式下 FakeClient 没有真实 usage，我宁可留空也不去估一个数字。
- 延迟更别拿来比。V2 的本地中位耗时明显高于 V1，但那次统计把**每次建图的开销**也算进 V2 了，所以它既不能解读成"框架运行时更慢"，也不能当成真实 API 性能。
- 恢复实验每个版本只覆盖了一个中断位置，不能外推成"生产环境恢复成功率 0% / 100%"。
- 我在 V1 里也保留了 `stream=False` 时返回完整答案的纯函数模式，所以"V1 完全不可测"是错的——它可测，只是**不可恢复**。

---

## 所以迁移到底划不划算

我的结论是：**不划算，除非你确实需要那四件事。**

| 决策 | 选择 | 原因 | 代价 |
|---|---|---|---|
| 是否迁移 | 保留 V1，只把 V2 编排迁到 LangGraph | 能公平对比，也保留原理展示价值 | 两套编排要共用契约测试 |
| 并行模型 | `depends_on` + 就绪集 + `Send` + Reducer | 同层并发、跨层串行，失败可传播 | Planner 输出必须严格校验 DAG |
| 恢复粒度 | SQLite checkpoint + `thread_id` | 重启后从 superstep 继续 | 不承诺崩溃窗口内的 exactly-once |
| 人工审批 | 敏感节点内 `interrupt` | 审批发生在副作用之前 | 恢复时节点重进，副作用必须后置 |
| 可观测 | 图外 `RunObserver` + State 内业务轨迹 | 遥测不污染 checkpoint | 状态只存摘要，完整内容另存 |

**如果你在做的 Agent 是线性的、单轮的、不需要中途暂停的——手写就好。** 那套纯函数式的实现更短、更直白，调试时直接打 `print` 就能看状态，比读一张图快得多。框架带来的抽象成本是真实的。

**但只要你需要"中断后恢复"这一条**，状态就不得不变成显式的、可序列化的数据。这时候 LangGraph 提供的 checkpoint、interrupt、Send 就不是便利贴，而是把它做对的最短路径——自己手写一个等价物，工作量和风险都比用框架大。

我这次是被需求推着迁的，不是被框架吸引迁的。这两者的区别，在做技术选型的时候很重要。

---

## 参考

- [LangGraph 官方文档](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangGraph Send API](https://reference.langchain.com/python/langgraph/types/Send)
- [LangGraph Graph API 的 Map-Reduce 示例](https://docs.langchain.com/oss/python/langgraph/use-graph-api)
- 项目源码：[github.com/Hccfly/agent-lab](https://github.com/Hccfly/agent-lab)

---

*2026.09 · 胡楚晨 · Agent 运行时项目 V1→V2 迁移记录*
