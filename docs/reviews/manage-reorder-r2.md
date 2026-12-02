# 复核记录 — manage-reorder r2（focused 修复复验）

- snapshot_id：`manage-reorder-r2-20261202`
- parent_snapshot_id：`manage-reorder-20261202`；module_base_snapshot_id：`null`
- base：`a31854c4b4098d3c48fcef234ba042701658e3eb`（v0.1.9）；target：`working-tree`
- module.diff：两文件，SHA256 `15718929…afee`；fix.diff：r1→r2，SHA256 `5127e26a…b868`
- review_input：`review-input/manage-reorder-r2-20261202/`
- reviewer_agent：`reviewer-manage-reorder-r2-20261202`（per-run，只读，隔离探针通过）
- review_profile：`focused`；review_lens：`none`
- rubric：`review-brief-v8`，sha256 `137ff34…0f7f`；shared_core_sha256：`df89c12…ce30`
- 机械门禁：PASS（fmt/clippy/test 201/201；5 个 e2e 场景）
- 追加证据（快照外，仅测试）：第 6 个 e2e“连续键盘移动 caret 跟随”通过；201 测试不含该 e2e。

## 三家结论

| 模型 | status | 原 9 项 | 新问题 |
|---|---|---|---|
| glm-5.3#max | PASS | 9/9 resolved | 无 |
| kimi-k3.1-pro#max | CHANGES_REQUIRED | 9/9 resolved | F-R2-01 minor（acceptance_violation=yes） |
| qwen4-max#max | PASS_WITH_QUESTIONS | 9/9 resolved | Q-R2-01（caret 跟随待确认） |

## r2 新问题

| 规范 ID | 模型 | 摘要 | 处置 |
|---|---|---|---|
| F-MANAGE-REORDER-R2-01 | kimi | r2 改用 `LB_GETCARETINDEX`，caret 可与唯一选中行分离（Ctrl+单击/零选择保留 caret），Ctrl+Up/Down 会移动未选中行 | r3 改为 `single_selected_index`（`LB_GETSELCOUNT==1` + `LB_GETSELITEMS`） |
| Q-MANAGE-REORDER-R2-01 | qwen | `select_list_row` 用 LB_SETSEL/LB_SETCURSEL 重选后，caret 是否跟随，连续 Ctrl+Down 可能作用旧索引 | 追加 e2e 场景 6：第一次移动后 caret=1，第二次 caret=2，顺序 B,A,C → B,C,A；已用证据关闭，无源码改动 |

glm 备注（未列为 finding）：快速连发 Ctrl+Down 时两条 `WM_APP_REORDER` 可能在 reload 前排队，旧索引按新 rows 解析；属 r1 PostMessage 架构遗留。r3 顺带加入 `LIST_MOVE_PENDING` 单飞守卫。

## 修复摘要（r3）

1. `single_selected_index`：仅唯一选中行可作为键盘移动源；0/多选忽略。
2. `LIST_MOVE_PENDING`：一次只允许一个键盘移动消息在途；父窗口处理入口清理，列表销毁复位；单测 `keyboard_move_slot_is_single_flight`。
3. 追加 e2e 场景 6，验证 caret 跟随与连续移动。

## 结论

r2 的 r1 九项全部 resolved；kimi 的 R2-01 为 minor 但 `acceptance_violation=yes`，必须闭环；qwen 的 Q-R2-01 已用追加 e2e 关闭。r2 不能作为最终门禁，进入 r3 focused 复验。