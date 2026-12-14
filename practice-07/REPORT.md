# 实践课7：Pi Agent 小组协作开发（第 8 组）

| 项目 | 内容 |
| --- | --- |
| 姓名 / 拼音 | 袁晨昕 / Chenxin Yuan |
| 学号 | 202430224029 |
| 专业 / 年级 | 软件工程 2024 级 |
| 组号 | 第 8 组 |
| 小组仓库 | https://github.com/sys-analysis-design-team/pi-hunnu-2026 |
| 需求 Issue | https://github.com/sys-analysis-design-team/pi-hunnu-2026/issues/4 |
| 我负责的任务 Issue | https://github.com/sys-analysis-design-team/pi-hunnu-2026/issues/5 |
| 功能实现 PR | https://github.com/sys-analysis-design-team/pi-hunnu-2026/pull/8 |
| 源码基线提交 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| 完成日期 | 2026-12-10（2026-12-14 整改并合并） |

## 分工

| 组员 | 任务 Issue | 负责内容 |
| --- | --- | --- |
| 袁晨昕（NXZZYUAN） | #5 | 实现 `/changes` 扩展命令，评审并合并文档 PR |
| nexus610 | #6 | 设计并执行验证用例（正常/边界/回归），评审实现 PR |
| orihamaru | #7 | 编写 `/changes` 扩展运行说明 |

## 功能实现（#5）

新增项目级扩展 `.pi/extensions/changes.ts`，注册 `/changes` 斜杠命令：读取当前会话记录，过滤执行成功的 `edit` / `write` 工具调用，按文件路径汇总新增/删除行数；空会话输出「本会话尚未修改文件」。仅通过扩展接口实现，不修改核心包。

统计口径：`write` 的 content 行数全部记为新增；`edit` 的 `newText` / `oldText` 行数分别记为新增 / 删除；执行失败的调用不计入。

## 验收记录

| 用例 | 操作 | 实际结果 | 截图 |
| --- | --- | --- | --- |
| 扩展加载 | 仓库根目录启动 Pi | `[Extensions]` 列表出现 `changes.ts` | [S0](screenshots/P7-S0-extension-loaded.png) |
| 正常使用 | write 三行文件 + edit 第一行，输入 `/changes` | `demo-changes.txt  +4 -1（write×1，edit×1）` | [S1](screenshots/P7-S1-write-edit-session.png) [S2](screenshots/P7-S2-changes-output.png) |
| 边界情况 | 新会话直接输入 `/changes` | `本会话尚未修改文件` | [S3](screenshots/P7-S3-changes-empty.png) |
| 回归验证 | `/session`、`/export`、edit/write 工具 | 均正常 | [S4](screenshots/P7-S4-regression-session.png) [S5](screenshots/P7-S5-regression-export.png) |

另做了 4 个单元级校验（write+edit / 空会话 / 失败调用忽略 / 旧式单次 edit），全部通过。

## 评审意见与整改

nexus610 在 PR #8 提出两条意见，整改提交 `0d49b3281e3d760b26168b70fe0818ef004e398d`：

1. **统计范围**：原实现用 `getEntries()` 会把切走的其他分支也计入；改为 `getBranch()`，只统计当前会话分支，输出中补充统计范围说明。
2. **等价路径重复计数**：`demo.txt` 与 `./demo.txt` 原会分别统计；改为按 `resolve(cwd, path)` 归并（Windows 下忽略大小写），显示沿用首次出现的写法，不同目录下的同名文件仍分别统计。

整改后验证：

- 单元级测试 5/5 通过（路径归并 +4 -1、不同目录同名分开、空分支提示、不调用 `getEntries()`、失败 edit 忽略）；
- 真实 RPC 端到端（`node cli.js --mode rpc` 执行 `/changes`）空会话与 write+edit 两种场景输出正确；
- nexus610 复验通过（评审与验证记录见 PR #8 评论）。

## 评审与合并

- 实现 PR #8（`feat/changes-command` → `main`）：整改后合并为 `f4e0933`；
- 运行说明 PR #9（`docs/08-运行说明.md`）：合并为 `2fe65c43`，为实践 8 验收使用的交付版本；
- 文档补充 PR #10（运行说明截图与路径显示口径）：合并为 `07f2775e`，main 当前 HEAD；
- 需求 Issue #4 在实践 8 集成验收通过后关闭。
