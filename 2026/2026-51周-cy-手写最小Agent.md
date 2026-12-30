# 手写一个最小 Agent

Agent（智能体）听起来复杂，核心其实就一个循环：**模型下指令 → 代码执行工具 → 结果回填 → 再判断**，直到模型给出最终答案。

![Agent 循环](../img/agent-循环流程.jpg)

> 图源：腾讯云开发者社区《Agent ToolCall 循环怎么定制》

## 一句话原理

模型只会「决定调哪个工具、传什么参数」，**真正执行工具的是你的代码**；执行完把结果回填给模型，模型再决定下一步。这就是 Agent 和普通「一问一答」的本质区别。

## 核心代码

```python
# 最小 Agent 的核心就是一个循环（示意代码）
messages = [{"role": "system", "content": "你是助手，可用工具：get_weather、calculator"},
            {"role": "user", "content": "北京今天天气怎么样？"}]

for _ in range(max_steps):                          # 护栏①：最大步数，防死循环
    resp = llm.invoke(messages)
    if not resp.tool_calls:                         # 模型给最终答案 → 结束
        return resp.content
    for call in resp.tool_calls:                    # 模型要调工具
        result = execute_tool(call.name, call.args) # ② 代码执行工具
        messages.append({"role": "tool", "content": result})  # ③ 结果回填，进入下一轮
```

## 三个护栏

真实场景里模型可能「卡住」，所以循环必须设护栏：

1. **最大步数**：`range(max_steps)` 兜底，防止死循环（一般设 8~15 步）。
2. **异常回填**：工具执行用 `try/except` 包住，报错信息回喂给模型让它自我纠正，而不是直接崩。
3. **重复检测**（进阶）：同一工具 + 同一参数反复出现就打断，避免原地打转。

## 总结

- Agent = 一个「选工具 → 执行 → 回填 → 再选」的循环。
- 模型只下指令，真正执行工具的是代码。
- 循环必须设护栏：最大步数 + 异常回填 + 重复检测。
