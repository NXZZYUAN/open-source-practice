# 实践课8：Pi Agent 小组功能验收（第 8 组）

| 项目 | 内容 |
| --- | --- |
| 姓名 / 拼音 | 袁晨昕 / Chenxin Yuan |
| 学号 | 202430224029 |
| 专业 / 年级 | 软件工程 2024 级 |
| 组号 | 第 8 组（组长） |
| 小组仓库 | https://github.com/sys-analysis-design-team/pi-hunnu-2026 |
| 小组看板 | https://github.com/orgs/sys-analysis-design-team/projects/1 |
| 需求 Issue | https://github.com/sys-analysis-design-team/pi-hunnu-2026/issues/4 |
| 课程验收 Issue | https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/652 |
| 课程版基线提交 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| 小组交付版本 | `2fe65c43b31db9121a89624d769ef38ec431a489` |
| main 当前 HEAD | `07f2775e910e6899b036b08acb5cef81cda686ce`（仅追加 docs 截图与路径口径，`packages` 树与交付版一致） |
| 完成日期 | 2026-12-14 |

## 本人承担的任务

- 汇总小组实践 6–8 的需求与任务拆解，创建并维护需求 Issue #4 与任务 Issue #5–#7；
- 实现 `/changes` 扩展并按评审意见整改（见实践 7 报告）；
- 评审并合并运行说明相关 PR #9、#10，核对 `docs/08-运行说明.md` 与交付版本号；
- 推动非实现者 nexus610 在合并后的交付版本上完成复验；
- 汇总验收材料、在需求 Issue #4 写明验收结论并关闭，看板 #4–#7 全部移至 Done；
- 代表小组在课程仓库提交实践课 8 验收 Issue #652。

## 集成验收结果

验收对象：`2fe65c43b31db9121a89624d769ef38ec431a489`；验收人：非实现者 nexus610；验收记录：https://github.com/sys-analysis-design-team/pi-hunnu-2026/issues/6#issuecomment-7696080903

| 类别 | 操作 | 结果 |
| --- | --- | --- |
| 正常对照 | 原版与小组版输入相同 write/`/changes` 序列 | 原版把 `/changes` 当作普通消息并多 1 次模型调用；小组版由扩展直接处理、0 次模型调用，`demo.txt`（write）与 `./demo.txt`（edit）合并显示 `+4 -1（write×1，edit×1）` |
| 边界 | 新会话直接执行；树导航切回写入前节点后执行 | 均提示「本会话尚未修改文件」 |
| 回归 | 检查磁盘文件、`/session`、`/export`、自动化测试 | 文件内容 `CHANGED\nbeta\ngamma\n`，`/session` 与 `/export` 均与原版一致；自动化测试 10/10 通过 |

补充验证记录：

- 整改版 `0d49b32` 自动化对照：https://github.com/sys-analysis-design-team/pi-hunnu-2026/pull/8#issuecomment-7695788717
- 合并后早期版本 `f4e0933` 复验：https://github.com/sys-analysis-design-team/pi-hunnu-2026/issues/6#issuecomment-7696011632

## 交付物与关闭情况

- 功能实现：PR #8 https://github.com/sys-analysis-design-team/pi-hunnu-2026/pull/8
- 运行说明：`docs/08-运行说明.md`（PR #9 合并，PR #10 补充截图），https://github.com/sys-analysis-design-team/pi-hunnu-2026/blob/main/docs/08-%E8%BF%90%E8%A1%8C%E8%AF%B4%E6%98%8E.md
- 需求验收结论：#4 已关闭，https://github.com/sys-analysis-design-team/pi-hunnu-2026/issues/4#issuecomment-7696282567
- 验证 Issue #6 已关闭；看板 #4–#7 全部 Done。
- 课程验收 Issue：#652 https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/652

## 小组成员与贡献

| 组员 | 贡献 |
| --- | --- |
| 袁晨昕（NXZZYUAN，组长） | 需求汇总与任务拆解；`/changes` 扩展实现与评审整改；PR 评审合并、验收结论与材料汇总；课程 Issue 提交 |
| nexus610 | 验证用例设计与执行（正常/边界/回归，含原版对照与 10 项自动化测试）；PR #8 两轮评审意见 |
| orihamaru | 运行说明 `docs/08-运行说明.md` 及实测截图（PR #9、#10） |
