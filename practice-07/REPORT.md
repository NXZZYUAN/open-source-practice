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
| 完成日期 | 2026-12-10 |

## 分工

| 组员 | 任务 Issue | 负责内容 |
| --- | --- | --- |
| 袁晨昕（NXZZYUAN） | #5 | 实现 `/changes` 扩展命令 |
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

## 评审与合并

- 实现 PR：#8（`feat/changes-command` → `main`），由 nexus610 按验证用例复跑并留下评审意见后合并；
- 需求 Issue #4 在实践 8 集成验收通过后关闭。
