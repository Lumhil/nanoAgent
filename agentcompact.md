# agentcompact
## 一、先搞清楚问题：为什么 messages 会爆？
- 每一轮循环，messages 列表都会新增至少两条消息：
```bash
第 1 轮: messages += [LLM的回复, 工具的返回结果]
第 2 轮: messages += [LLM的回复, 工具的返回结果]
第 3 轮: messages += [LLM的回复, 工具的返回结果]
...
```
- 假设一个任务需要 Agent 调用 15 次工具（对于"找到所有 Python 文件、统计行数、排序、写入报告"这样的任务完全正常），messages 就会累积到 30+ 条，其中每条工具返回结果可能包含几百行的命令输出。

- 而任何 LLM 的 context window 都是有限的。不管是几万 tokens 还是几十万 tokens，只要 Agent 读几个大文件（每个几千行）、执行几次 grep 返回大量结果、再来几轮工具调用——窗口就会被迅速填满。尤其是本地部署的小模型，context window 往往只有几千 tokens，几轮循环就会触顶。
- 当 messages 超过 context window，API 直接报错：context_length_exceeded。Agent 挂了，任务半途而废。

## 二、能不能不压缩？
在看解决方案之前，先想想有没有其他出路：

方案 A：用更大 context window 的模型。 能缓解，但不能根治。窗口再大，Agent 读几个大文件、跑几次搜索也会填满。而且更大的窗口意味着更高的 token 费用、更慢的响应速度、以及 LLM 在超长文本中丢失重点的风险。

方案 B：限制最大循环次数。 第一篇中的 max_iterations=5 就是这个思路。但这只是把问题从"撑爆"变成了"做不完"——复杂任务就是需要很多轮。

方案 C：截断工具返回结果。 比如 bash 命令输出超过 1000 字符就截断。能减缓增长速度，但治标不治本，而且截断可能丢失关键信息。

方案 D：压缩旧的对话历史。 把早期的详细对话压缩成一段摘要，只保留要点。Agent 继续工作时，靠摘要"回忆"之前做了什么，靠最近几条消息保持当前操作的精确上下文。

方案 D 就是上下文压缩（Context Compaction）。它不需要换模型，不限制能力，不丢失关键信息——用 LLM 自己来总结自己的历史，然后轻装上阵继续干活。

## 三、压缩的原理：一张图看懂
```bash
压缩前的 messages（30 条，快爆了）:
┌────────┐
│ system │ ← 永远保留
├────────┤
│ user   │ ← 最初的任务
│ assist │ ← LLM 调用了 bash
│ tool   │ ← bash 输出了 200 行文件列表
│ assist │ ← LLM 调用了 read_file
│ tool   │ ← 文件内容 500 行            ─┐
│ assist │ ← LLM 决定统计行数            │
│ tool   │ ← 统计结果                    │ 这些旧消息
│ assist │ ← LLM 调用了 grep             │ 交给 LLM 做摘要
│ tool   │ ← grep 结果 300 行            │
│ ...    │ ← 更多历史                   ─┘
│ assist │ ← LLM 准备写文件             ─┐
│ tool   │ ← 写入成功                    │ 最近 6 条
│ assist │ ← LLM 调用 read 验证         │ 保留原样
│ tool   │ ← 文件内容                    │ （不压缩）
│ assist │ ← LLM 准备做最后总结         │
│ user   │ ← 当前操作                   ─┘
└────────┘

        ↓ compact_messages() ↓

压缩后的 messages（9 条，清爽了）:
┌────────┐
│ system │ ← 永远保留（不动）
├────────┤
│ user   │ ← "之前的对话摘要：找到了 42 个 Python 文件，
│        │    统计了行数，最长的是 utils.py (350行)..."
│ assist │ ← "明白了，我继续。"
├────────┤
│ assist │ ← LLM 准备写文件             ─┐
│ tool   │ ← 写入成功                    │ 最近 6 条
│ assist │ ← LLM 调用 read 验证         │ 完整保留
│ tool   │ ← 文件内容                    │
│ assist │ ← LLM 准备做最后总结         │
│ user   │ ← 当前操作                   ─┘
└────────┘
```
- 核心思想就一句话：记住要点，忘掉细节，保留现场。

## 四、代码实现：只有一个函数
- 整个压缩逻辑只有一个函数 compact_messages()，约 30 行：
```python
COMPACT_THRESHOLD = 20  # 超过 20 条就压缩
KEEP_RECENT = 6         # 保留最近 6 条不压缩

def compact_messages(messages):
    if len(messages) <= COMPACT_THRESHOLD:
        return messages  # 没超阈值，不压缩

    system_msg = messages[0]                   # system prompt 永远保留
    old_messages = messages[1:-KEEP_RECENT]     # 旧消息 → 要被压缩
    recent_messages = messages[-KEEP_RECENT:]   # 最近的消息 → 保留原样

    # 把旧消息拼成文本
    old_text = ""
    for msg in old_messages:
        role = msg.get("role", "unknown") if isinstance(msg, dict) else getattr(msg, "role", "unknown")
        content = msg.get("content", "") if isinstance(msg, dict) else getattr(msg, "content", "")
        if content:
            old_text += f"[{role}]: {content}\n"

    # 调用 LLM 生成摘要
    summary_response = client.chat.completions.create(
        model=MODEL,
        messages=[
            {"role": "system", "content": "Summarize the following conversation history. Keep all important facts, file paths, command results, and decisions. Be concise but don't lose critical details."},
            {"role": "user", "content": old_text}
        ]
    )
    summary = summary_response.choices[0].message.content

    # 重新组装
    return [
        system_msg,
        {"role": "user", "content": f"[Previous conversation summary]: {summary}"},
        {"role": "assistant", "content": "Understood. I have the context from our previous conversation. Let me continue."},
        *recent_messages
    ]
```
### 1. 分三刀
```python
system_msg = messages[0]                   # 第一刀：切出 system prompt
old_messages = messages[1:-KEEP_RECENT]     # 第二刀：切出旧消息（要压缩的）
recent_messages = messages[-KEEP_RECENT:]   # 第三刀：切出最近消息（要保留的）
```
> 为什么 system prompt 要单独保留？因为**它包含 Agent 的核心指令，压缩进摘要会丢失"你是谁、你能做什么"的基础设定**。

> 为什么最近 N 条不压缩？因为 Agent 当前正在进行的操作需要精确的上下文——比如上一条工具返回的文件内容、正在写入的文件路径。这些信息一旦被压缩成摘要，LLM 就无法精确引用了
### 2. 用 LLM 做摘要
```python

summary_response = client.chat.completions.create(
    model=MODEL,
    messages=[
        {"role": "system", "content": "Summarize... Keep all important facts..."},
        {"role": "user", "content": old_text}
    ]
)
```
> 这里有一个"套娃"——用 LLM 来压缩 LLM 的对话历史。这不是浪费吗？不是。因为这次 LLM 调用的唯一任务就是"总结"，不带工具，输出简短，token 开销远小于把完整历史塞进每次请求。
### 3. 在循环中调用
- Agent 核心循环里只加了一行：每轮循环开始前检查一次。没超阈值就原样返回（零开销），超了就压缩。简洁到几乎不存在。
```python

def run_agent(user_message, max_iterations=30):
    messages = [...]

    for i in range(max_iterations):
        messages = compact_messages(messages)  # ← 就这一行
        response = client.chat.completions.create(...)
        ...
```

## 五、压缩过程的实际观察
以下是测试中观察到的 messages 数量变化（阈值设为 10）：messages 数量像锯齿波一样：涨到阈值 → 压缩回去 → 继续涨 → 再压缩。永远不会超过阈值太多，Agent 可以无限工作下去。
```bash
轮次 1: messages = 2   (system + user)
轮次 2: messages = 4   (+ assistant + tool)
轮次 3: messages = 6
轮次 4: messages = 8
轮次 5: messages = 10
         ↓ 触发压缩！
轮次 6: messages = 9   (system + 摘要 + ack + 最近6条)
轮次 7: messages = 11
         ↓ 再次触发压缩！
轮次 8: messages = 9
轮次 9: 任务完成
```

## 六、压缩会丢信息吗？
会。但关键是丢的是细节，不是要点。

## 七、压缩方案的对比：nanoAgent vs 业界
![alt text](image/image9.png)

## 八、不足
一直在回答"Agent 能做什么"，有一个同样重要的问题我们还没回答："Agent 不能做什么？" 当 Agent 试图执行 rm -rf / 时，谁来踩刹车？