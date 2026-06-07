## 一、nanoAgent 全局架构
```bash
1. LLM客户端初始化
2. 工具定义（Tool Schema）
3. 工具实现（ToolFunctions）
4. Agent 循环（Core Loop）
```
> messages 是 Agent 的短期记忆。每一轮循环，它都会累积 LLM 的回复（包括它想调用什么工具）以及工具的执行结果。当这个列表在下一轮发送给 LLM 时，LLM 能看到完整的"行动-观察"历史，从而做出更合理的下一步决策。这就是 Agent 和简单对话的本质区别——Agent 维护了一条包含行动轨迹的上下文链。但请注意，这里的 messages 只在单次运行中存在。程序退出后，一切归零。Agent 下次运行时完全不记得上次做过什么。这个"失忆"问题，正是要解决的。

## 二、Agent 的三个本质要素：工具 + 循环只是地基
通过 nanoAgent 的 115 行代码，我们可以提炼出 Agent 的三个本质要素：

1. 感知（Perception）—— 通过工具获取外部信息（read_file、execute_bash 的输出）

2. 决策（Reasoning）—— LLM 根据任务目标和已有观察，决定下一步行动

3. 行动（Action）—— 通过工具作用于外部环境（write_file、execute_bash）

这三者在一个循环中不断迭代，直到 LLM 判断任务完成（不再调用工具）。这就是 Agent 最朴素、最本质的运行方式——**"思考 → 行动 → 观察"（ReAct）**范式。

无论是 OpenClaw、Claude Code、Cursor 还是 Devin，底层都遵循这个范式。当你在 OpenClaw 中看到它自动 grep 搜索代码、edit 修改文件、bash 跑测试时，背后就是这样一个循环在驱动。nanoAgent 用最少的代码，把这个范式展现得淋漓尽致。

## 三、Agent 循环的运行时序:
`python agent.py "统计当前目录下有多少个 Python 文件，并把结果写入 count.txt"`

1. 第一轮循环：
```bash
- 发送给 LLM 的 messages
- LLM 返回： 不是普通文本，而是一个 tool_call
- 代码执行： 调用 execute_bash("find . -name '*.py' | wc -l")，得到结果 "42\n"
- 追加到 messages
```
2. 第二轮循环
```bash
- 发送给 LLM 的 messages： 现在包含了完整历史（system + user + assistant的tool_call + tool结果）
- LLM 看到结果是 42，决定写入文件
- 代码执行： 调用 write_file("count.txt", "Python files: 42")

```
3. 第三轮循环
```bash
- LLM 看到文件写入成功，判断任务已完成，返回纯文本
- not message.tool_calls 为 True → 退出循环，返回结果。
```

4. 注意：LLM 是怎么"决定"调用工具的
这是最容易产生误解的地方。LLM 并没有真的在"执行代码"或"调用函数"。实际发生的是：
- 我们在 API 请求中传入了 tools 参数（工具说明书）
- 训练好的LLM，学会了在适当的时候输出一种特殊的结构化格式（tool_calls）
- 这个格式本质上就是一段 JSON，描述"我想调用哪个函数、传什么参数"
- 我们自己写的的代码解析这段 JSON，执行自己写的真正的工具函数，再把结果喂回给 LLM
- LLM 的职责：思考、决策、生成工具调用指令；代码的职责：解析指令、执行工具、返回结果
- tool_call_id 的作用：tool_call_id 是 OpenAI API 的要求，用于将**工具返回结果**与对应的**调用请求**关联起来。当 LLM 在一次回复中同时调用多个工具时（并行调用），这个 ID 确保每个结果能正确匹配到对应的调用。

5. 缺点
- 没有记忆。 每次运行都是一张白纸。昨天让它创建的文件，今天问它"你昨天干了什么"，它一脸茫然。
- 没有规划。 面对"重构整个项目"这样的复杂任务，它只能走一步看一步，容易迷失在细节中。
- 工具是硬编码的。 只有 3 个工具，想加新工具必须改代码。没有任何扩展机制。
- 没有行为约束。 它可以执行 rm -rf /，没有任何规则告诉它什么该做、什么不该做。

