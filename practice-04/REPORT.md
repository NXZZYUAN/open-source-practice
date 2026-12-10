# 实践课4：Pi Agent 的模型调用与运行流程

| 项目 | 内容 |
| --- | --- |
| 姓名 / 拼音 | 袁晨昕 / Chenxin Yuan |
| 学号 | 202430224029 |
| 专业 / 年级 | 软件工程 2024 级 |
| 小组代码仓库 | https://github.com/sys-analysis-design-team/pi-hunnu-2026 |
| 源码基线提交 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| 实验模型 | `deepseek-flash`（DeepSeek V4.1 Flash） |
| 完成日期 | 2026-12-10 |

本次实验在实践 3 已构建成功的小组仓库源码上，给 Agent 循环插入两行 `[P4]` 日志，重新编译后对比「直接问答」和「读取文件」两段会话，观察模型请求的时机与工具结果进入下一轮对话的过程。

## 一、源码修改（S1、S2）

修改文件：`packages/agent/src/agent-loop.ts`。小组版本（`c3cc916`）的语句行号与教师演示版一致，均为原文第 284 行和第 412 行。

### 1. 模型调用前打印日志

在 `const response = await streamFunction(config.model, llmContext, {` 上方插入一行。每次 Agent 准备把当前上下文交给模型调用函数时执行。

```ts
console.error("[P4] Agent 即将请求模型"); // 新增
const response = await streamFunction(config.model, llmContext, {
```

![S1 模型调用前的日志与下方 streamFunction 调用](screenshots/S1-p4-log-before-model.png)

### 2. 工具结果加入上下文后打印日志

在 `for` 循环内、`currentContext.messages.push(result);` 下方插入一行。每写入一条工具结果就打印一次。

```ts
for (const result of toolResults) {
	currentContext.messages.push(result);
	console.error("[P4] 工具结果已加入上下文"); // 新增
	newMessages.push(result);
}
```

![S2 for 循环中的 push 与新日志](screenshots/S2-p4-log-toolresult.png)

## 二、重新编译与启动（S3、S4）

### 1. 重新构建

在项目根目录执行 `npm run build`，构建结束后返回命令提示符，`$LASTEXITCODE` 为 0。命令历史与构建结尾分别截图为 S3a、S3b。

![S3a 命令历史：npm run build 与 $LASTEXITCODE](screenshots/S3a-p4-build-cmd.png)

![S3b 构建结束：bundle 生成完成、$LASTEXITCODE 输出 0](screenshots/S3b-p4-build-done.png)

### 2. 启动编译产物

在项目根目录执行 `node ./packages/coding-agent/dist/cli.js`（等价于 `node .\packages\coding-agent\dist\cli.js`，Windows 下 Node 同时接受正斜杠），成功进入 Pi 交互界面。启动命令与界面分别截图为 S4a、S4b。

![S4a 启动命令](screenshots/S4a-p4-launch-cmd.png)

![S4b Pi 交互界面与状态栏](screenshots/S4b-p4-ui.png)

## 三、对比两次运行（S5、S6）

在项目根目录创建 `practice4.txt`，写入实验代号：

```text
P4-FLASH-9K3
```

两次会话均为新会话，使用同一模型 `deepseek-flash`。

### 会话 A：直接问答（S5）

输入指令：

> 请直接用一句话解释什么是 Git 分支。

实际记录：

```text
PS D:\AI\Workspace\Projects\pi-hunnu-2026> node ./packages/coding-agent/dist/cli.js -p "请直接用一句话解释什么是 Git 分支。" --provider deepseek --model deepseek-flash
[P4] Agent 即将请求模型
Git 分支就是一个指向某次提交的可移动指针，让你从主线分出一条独立的开发线路，互不影响地修改和提交。
PS D:\AI\Workspace\Projects\pi-hunnu-2026>
```

![S5 会话 A：输入、回复与一条请求模型日志](screenshots/S5-p4-session-a.png)

结论：会话 A 没有调用任何工具，只出现 1 条「即将请求模型」日志，即**只进行了 1 轮模型调用**，模型直接给出回答。

### 会话 B：读取文件（S6）

输入指令：

> 请用 read 工具读取当前目录的 `practice4.txt`，并告诉我文件中的实验代号。

实际记录：

```text
PS D:\AI\Workspace\Projects\pi-hunnu-2026> node ./packages/coding-agent/dist/cli.js -p "请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。" --provider deepseek --model deepseek-flash
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
practice4.txt 只有一行内容：
实验代号是 **P4-FLASH-9K3**
PS D:\AI\Workspace\Projects\pi-hunnu-2026>
```

![S6 会话 B：read 文件、日志顺序与实验代号](screenshots/S6-p4-session-b.png)

结论：会话 B 出现 2 条「即将请求模型」和 1 条「工具结果已加入上下文」，顺序为「请求模型 → 工具结果加入上下文 → 再请求模型」。即**进行了 2 轮模型调用**：

1. 第 1 轮模型返回一次 `read` 工具调用；
2. Agent 执行工具，把文件内容作为工具结果消息写入上下文；
3. 第 2 轮模型请求带着这条工具结果再次调用模型，模型据此回答出实验代号。

两次会话对比：

| 会话 | 是否调用工具 | 「即将请求模型」条数 | 「工具结果已加入上下文」条数 | 模型调用轮数 |
| --- | --- | --- | --- | --- |
| A 直接问答 | 否 | 1 | 0 | 1 |
| B 读取文件 | 是（read × 1） | 2 | 1 | 2 |

## 四、运行流程分析

结合日志回答两个问题：

**谁实际读了文件？** 是 `read` 工具在本地执行层读取的，不是模型。源码中文件读取发生在 `agent-loop.ts` 的 `executeToolCalls(...)`（工具执行）阶段，模型只负责在第 1 轮回复中发出「调用 read」的指令，本身接触不到文件系统。

**下一轮模型请求多带了什么？** 多带了一条工具结果消息（`currentContext.messages.push(result)`），其中包含 `practice4.txt` 的完整内容。第 2 轮请求的上下文中因此出现了文件内容，模型据此回答出实验代号。

完整调用链如下图：

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as coding-agent 交互层
    participant A as agent 执行层
    participant AI as ai 请求层
    participant M as 远程模型服务
    participant T as read 工具

    U->>C: 输入指令
    C->>A: Agent.prompt()
    A->>AI: streamFunction（第 1 轮）
    AI->>M: 请求（上下文 + 工具定义）
    M-->>AI: 返回 read 工具调用
    AI-->>A: 工具调用事件
    A->>T: 执行 read(practice4.txt)
    T-->>A: 文件内容
    A->>A: 工具结果写入上下文
    A->>AI: streamFunction（第 2 轮，多带工具结果）
    AI->>M: 请求（上下文 + 工具结果）
    M-->>AI: 最终回复
    AI-->>A: 助手消息
    A-->>C: 消息事件
    C-->>U: 显示回复
```

对应的日志插入点含义：

- `[P4] Agent 即将请求模型` 位于 `streamAssistantResponse` 中 `streamFunction` 调用之前，记录每一次「把上下文交给模型」的动作；
- `[P4] 工具结果已加入上下文` 位于工具结果写入 `currentContext.messages` 之后，记录每一次「工具结果进入会话历史」的动作。

两行日志之间夹着的，正是 Pi Agent 循环的关键环节：**模型 → 工具调用 → 工具执行 → 结果回填上下文 → 再请求模型**。会话 A 没有工具调用，所以只出现第一类日志；会话 B 完整走了一遍工具调用回路，所以两类日志交替出现。

## 五、结论

1. 模型调用由 Agent 循环驱动，每轮交互至少请求一次模型；工具调用会额外产生一轮模型请求。
2. 文件读取由本地 `read` 工具执行，模型只能看到工具回填到上下文中的结果。
3. 工具结果是下一轮模型请求上下文的一部分，这就是 Pi 能用本地文件内容回答问题的原因。
