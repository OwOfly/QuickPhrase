# 复核记录 — manage-reorder r3（focused 修复复验，最终门禁）

- snapshot_id：`manage-reorder-r3-20261202`
- parent_snapshot_id：`manage-reorder-r2-20261202`；module_base_snapshot_id：`null`
- base：`a31854c4b4098d3c48fcef234ba042701658e3eb`（v0.1.9）；target：`working-tree`
- module.diff：两文件，SHA256 `94db4f2a…aa0e`；fix.diff：r2→r3，仅 `src/manage.rs`，SHA256 `226c5321…9dbc`
- review_input：`review-input/manage-reorder-r3-20261202/`
- reviewer_agent：`reviewer-manage-reorder-r3-20261202`（per-run，只读，隔离探针通过）
- review_profile：`focused`；review_lens：`none`
- rubric：`review-brief-v8`，sha256 `137ff34…0f7f`；shared_core_sha256：`9643d69…e808`
- 机械门禁：PASS（fmt/clippy/test 202/202；6 个 e2e 场景）

## 三家结论

| 模型 | F-R2-01 | Q-R2-01 | 单飞守卫 | R1 九项 | 新问题 | status |
|---|---|---|---|---|---|---|
| glm-5.3#max | resolved | resolved | verified | 无回归 | 无 | PASS |
| kimi-k3.1-pro#max | resolved | resolved | verified | 无回归 | 无 | PASS |
| qwen4-max#max | resolved | resolved | verified | 无回归 | 无 | PASS |

## 修复内容

1. `single_selected_index`：键盘移动只接受 `LB_GETSELCOUNT == 1` 且 `LB_GETSELITEMS(1)` 返回的唯一选中行；0 选择/多选/异常返回值均忽略，不再使用可能未选中的 caret。
2. `LIST_MOVE_PENDING` 单飞守卫：键盘移动 post 前占用；pending 期间自动重复丢弃；父窗口 `WM_APP_REORDER` 入口、PostMessage 失败、列表销毁复位；单测 `keyboard_move_slot_is_single_flight`。
3. 追加 e2e 场景 6：连续两次键盘语义移动后 caret=1→2、单选、顺序 B,A,C→B,C,A、revision +2。

## 问题生命周期

| ID | 来源 | 类型/严重度 | 终态 |
|---|---|---|---|
| F-MANAGE-REORDER-R2-01 | kimi r2 | defect minor，acceptance_violation=yes | r3 resolved（E2） |
| Q-MANAGE-REORDER-R2-01 | qwen r2 | question | r3 resolved（E3，e2e 场景 6） |
| F-MANAGE-REORDER-R1-01..07 | r1 三家 | defect/quality | r2 resolved；r3 三家确认无回归 |
| Q-MANAGE-REORDER-R1-01..02 | r1 kimi/qwen/glm | question | r2 resolved；r3 确认无回归 |

## 已知残余（不阻塞）

- 真实 Ctrl 键盘态与真实鼠标捕获未自动化；`GetKeyState`/捕获路径由代码审查 + 合成消息覆盖。单飞守卫与唯一选中源的语义有单测/静态证据。
- 自动滚动速度/手感、多显示器 DPI 切换未实测；brief 既定非目标。
- 拖拽进行中同时按 Ctrl+Down 可产生键盘与拖拽两次投递（qwen r3 notes，r1/r2 既有，非本轮引入/放大）；首条 reload 后第二条按旧索引解析，极端操作下可能多移动一行。恢复方式为再次拖拽；本版未加“拖拽中忽略键盘移动”的硬化。
- `spec.md` 测试证据仍写 r1 冻结时的 198/198，r3 实际 202/202（新增用例所致）；验收条款只要求通过，非缺陷。

## 最终门禁

- 构建/测试：`cargo fmt -- --check`、`cargo clippy --all-targets -- -D warnings`、`cargo test` 202/202 全通过。
- 端到端：6/6（normal、pinned end、scrollbar、Esc、search reload、keyboard caret）。
- 无未闭环 blocker/major；无 acceptance_violation；三家 focused PASS；无 question。
- 门禁绑定最新快照 `manage-reorder-r3-20261202`。

结论：r3 三家 PASS，9+2 项历史问题全部闭环，最终门禁通过。focused PASS 覆盖本轮修复范围；此前 r1 full + r2 focused 覆盖整体功能。