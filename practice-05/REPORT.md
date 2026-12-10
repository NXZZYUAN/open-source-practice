# 实践课5：Pi Agent 源码泛读与功能定位

| 项目 | 内容 |
| --- | --- |
| 姓名 / 拼音 | 袁晨昕 / Chenxin Yuan |
| 学号 | 202430224029 |
| 专业 / 年级 | 软件工程 2024 级 |
| 小组代码仓库 | https://github.com/sys-analysis-design-team/pi-hunnu-2026 |
| 源码基线提交 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| 实验模型 | `deepseek-flash`（DeepSeek V4.1 Flash） |
| 完成日期 | 2026-12-10 |

## A. 单轮交互与工具调用

### 1. 实验操作

在工作目录创建 `handoff.txt`，写入两行：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile p5-hx-2741
```

启动本地构建的 Pi，在新会话输入：

> 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

实际运行记录：

```text
PS D:\AI\Workspace\Projects\pi-hunnu-2026> node ./packages/coding-agent/dist/cli.js -p "请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。" --provider deepseek --model deepseek-flash
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
`handoff.txt` 内容如下：

    待办：补充 README 的启动说明
    启动命令：npm run demo -- --profile p5-hx-2741

- 待办：补充 README 的启动说明
- 启动命令：`npm run demo -- --profile p5-hx-2741`

需要我按这个待办修改 README 吗？
```

本次交互调用了 1 次 `read` 工具，日志顺序为「请求模型 → 工具结果加入上下文 → 再请求模型」，共 2 轮模型调用，与图 1 的时序一致。

### 2. 图 1：单轮工具调用的代码级时序图

```mermaid
sequenceDiagram
    participant U as 用户
    participant I as 交互与会话层<br/>interactive-mode.ts
    participant A as Agent 执行层<br/>agent.ts / agent-loop.ts
    participant M as 模型请求层<br/>ai 包 streamFunction
    participant T as read 工具<br/>core/tools/read.ts

    U->>I: 输入指令并回车
    I->>I: onSubmit(text) 处理输入
    I->>A: Agent.prompt(input)
    A->>M: streamAssistantResponse → streamFunction(model, llmContext)
    M-->>A: 流式事件：tool_call(read, handoff.txt)
    A->>A: executeToolCalls(currentContext, ...)
    A->>T: 调用 read 工具（默认 createReadStream 分块读取）
    T-->>A: 文件内容（工具结果消息）
    A->>A: currentContext.messages.push(result)
    A->>M: streamFunction（第 2 轮，带工具结果）
    M-->>A: 最终文本回复
    A->>I: emit message_update / message_end
    I-->>U: 渲染回复
```

图中标注均为实际函数或语句：

- 输入入口：交互模式下由 `interactive-mode.ts` 的 `this.defaultEditor.onSubmit` 触发；本次实验用 `-p`（`--print`）非交互模式，由 `cli/args.ts` 解析后直接调用 `Agent.prompt()`，两者最终进入同一循环
- 启动循环：`agent.ts` 的 `Agent.prompt()`
- 模型请求：`agent-loop.ts` 的 `streamAssistantResponse` 内 `streamFunction(config.model, llmContext, ...)`
- 工具执行：`agent-loop.ts` 的 `executeToolCalls(...)`，按配置走 `executeToolCallsSequential` 或 `executeToolCallsParallel`
- 工具结果回填：`for (const result of toolResults) { currentContext.messages.push(result); ... }`
- 显示回复：交互模式下由 `interactive-mode.ts` 对 `message_update` / `message_end` 的订阅处理；`-p` 模式下直接打印到标准输出

### 3. 文件读取方式的源码核对

`core/tools/read.ts` 的文本读取分两条路径：当调用范围可流式处理（`isStreamableRange` 成立，即默认的整文件或按行偏移读取）时使用 `ops.createReadStream`（`readLocalFileChunks`，基于 fs 打开的句柄分块读取）；否则回退到 `ops.readFile` 一次性整读。图片文件固定走 `readFile` 以 Buffer 形式载入。

## B. 恢复上次会话，继续写 README

### 1. 恢复原会话（`-c`）

退出 Pi 后，用 `node .\packages\coding-agent\dist\cli.js -c` 重新打开，确认能看到 A 阶段的聊天记录，然后输入：

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

实际记录：

```text
PS D:\AI\Workspace\Projects\pi-hunnu-2026> node ./packages/coding-agent/dist/cli.js -p -c "接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。" --provider deepseek --model deepseek-flash
[P4] Agent 即将请求模型
命令不缺失，交接单里已给出完整命令。以下是草案，可直接追加到 README 的启动章节：

## 启动

    npm run demo -- --profile p5-hx-2741

补充说明：

- 本次会话只掌握该命令本身，无法写明前置条件（安装依赖、环境变量、所需 Node 版本）或该命令的实际行为；这些需要额外信息后才能补全。
- 命令里的 profile 值 p5-hx-2741 是否需替换为读者自己的值，也无法确认，故草案中按原文照录，未加说明。

需要我把这段写入 README 吗？写入前请告知目标文件路径和插入位置。
```

关键观察：恢复后的会话只有 1 条「即将请求模型」日志、没有工具调用，模型却准确写出了 `npm run demo -- --profile p5-hx-2741` 这条只在 A 阶段通过 `read` 读到的命令，说明它使用了恢复出的会话历史。

### 2. 新建会话（`/new`）

用 `/new` 开始新会话，同一目录、同一模型，输入完全相同的话。

实际记录：

```text
PS D:\AI\Workspace\Projects\pi-hunnu-2026> node ./packages/coding-agent/dist/cli.js -p "接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。" --provider deepseek --model deepseek-flash
[P4] Agent 即将请求模型
本次会话里没有“上次的待办”或交接单内容，所以完整启动命令缺失，无法起草到 README。

具体缺的信息：
- 交接单里记录的完整启动命令（含可执行文件、参数、环境变量、工作目录）。
- README 里该写在哪一节，以及是否需要平台差异（Node 版本、`CHROMIUM_BIN` 之类）。

把交接单那段原文贴过来，我就按原样整理成 README 的启动说明段落，不改写命令。
```

关键观察：新会话同样只请求 1 次模型、没有工具调用，但模型明确回答「本次会话里没有上次的待办」，无法给出命令，与恢复会话形成对照。

### 3. 图 2：恢复旧会话与新建会话对照图

```mermaid
flowchart TB
    S[A 阶段结束：Pi 已读到并回答启动命令]
    S --> L0{退出后如何启动}
    L0 -->|恢复原会话 -c| L1[Pi 打开 A 阶段保存的会话文件]
    L1 --> L2[Pi 从文件中恢复历史消息]
    L2 --> L3[用户输入：起草 README 启动说明]
    L3 --> L4[请求模型时带上<br/>恢复出的历史消息 + 本次提问]
    L4 --> L5[回答包含完整启动命令<br/>且无需重新读文件]
    L0 -->|新建会话 /new| R1[创建聊天历史为空的新会话]
    R1 --> R2[用户输入完全相同的提问]
    R2 --> R3[请求模型时只带本次提问<br/>历史中没有 A 阶段的启动命令]
    R3 --> R4[回答缺少命令或需要重新读取]
```

## 结论

1. `-c` 恢复会话时，Pi 会打开当前目录最近一次会话文件，把 A 阶段的历史消息（包括 `read` 工具读到的 `handoff.txt` 内容）一起恢复，再与被恢复的历史一起发给模型，所以模型能直接写出完整启动命令，且不需要重新读文件。
2. `/new` 新会话的聊天历史为空，模型只看到本次提问，因此回答缺少命令，也没有调用工具去补读。
3. 这组对照说明：模型本身不保存记忆，所谓「记得上次」完全来自 Pi 把会话文件恢复后重新放进上下文；没有历史，同一条提问就得不到同样的答案。
4. 两次 B 阶段都只有 1 条「即将请求模型」日志、没有工具调用，说明回答差异只能来自恢复的历史消息，而不是工具再次读取文件。
