# 六模块架构

V0 设计稿，尚未实现。

```mermaid
flowchart TD
    CLI[CLI / 用户任务] --> Loop[Agent Loop]
    Loop --> Context[Context：组织消息与预算]
    Context --> Memory[Memory Adapter：按需召回]
    Memory <--> Service[外部记忆服务]
    Memory --> Context
    Context --> Loop
    Loop --> Model[Model Client]
    Model <--> API[LLM API]
    Model --> Loop
    Loop --> Tools[Tools：参数校验与执行]
    Tools <--> Repo[代码仓库 / 测试环境]
    Tools --> Loop
    Loop -.轮次事件.-> Trace[Trace]
    Trace -.追加.-> Logs[JSONL]
    Loop --> Result[回答与代码证据 / 结束状态]
```

## 责任边界

- Loop 决定执行策略和何时结束；Context 决定请求中有哪些内容。
- Model Client 负责模型协议；Memory Adapter 负责外部记忆协议。
- Tools 返回结果或错误，供下一轮模型观察；Trace 只记录，不决定动作。
- Memory 返回候选和来源；Agent 读取当前源码后作答。
- Memory 不可用时回退普通代码搜索；查询范围与来源版本必须可核对。
- 上下文裁剪保持工具调用与结果配对；召回内容按外部数据处理。

## 一轮执行

1. 接收任务，建立运行状态和预算。
2. 组织系统指令、用户问题、历史和可选记忆。
3. 请求模型，解析文本、工具调用及用量。
4. 若存在工具调用，校验后串行执行，并回填观察。
5. 判断继续、完成或预算耗尽等终态。
6. 将模型调用、工具执行和终态写入 trace。

## 分阶段范围

| 阶段 | 范围 | 验收 |
| --- | --- | --- |
| V0 | 模型、循环、搜索/读取、Context、Trace | 完成跨文件定位；覆盖失败、预算耗尽与证据不足 |
| V1 | 外部 Memory、预算、新鲜度与回退 | 可关闭增强；完成可复现对照实验 |
| V2 | 编辑、测试、增量同步 | 在可重置工作区修复简单问题并用测试验证 |

参考：[OpenCode 模型与工具示例](https://github.com/anomalyco/opencode/blob/563b0d0cc0e3482323d59f7a4dc88cab5eed034e/packages/ai/examples/tutorial.ts)。
