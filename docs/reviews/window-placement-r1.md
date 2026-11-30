# 复核记录 — window-placement r1

- snapshot_id：`window-placement-20261130`
- parent_snapshot_id：`null`；module_base_snapshot_id：`null`
- base：`b21c0606c81612142c7f555bf6afd92a315cb4d5`（v0.1.8）；target：`working-tree`
- module.diff：`src/manage.rs`、`src/settings_ui.rs`、`src/ui.rs`，SHA256 `b9ca60f6e6f4dad93d9bc46b781c225f0c94f85b6b4f668d953ac2f2734d2f1f`
- review_input：`review-input/window-placement-20261130/`
- reviewer_agent：`reviewer-window-placement-20261130`（per-run，只读）
- review_profile：`full`；review_lens：`full`（low risk，三家同一份 brief）
- rubric：`review-brief-v8`，sha256 `137ff344…0f7f`；shared_core_sha256：`bc40af00…7819`
- 机械门禁：PASS（fmt/clippy/test 197/197；定位实测）

## 三个模型结论

| 模型 | defect | quality | questions | status |
|---|---|---|---|---|
| glm-5.3#max | 1 major + 1 minor | 0 | 1 | CHANGES_REQUIRED |
| kimi-k3.1-pro#max | 1 major | 0 | 0 | CHANGES_REQUIRED |
| qwen4-max#max | 1 major | 0 | 1 | CHANGES_REQUIRED |

## 合并后的 finding

| id | 类型 | 严重度 | 摘要 | 来源 |
|---|---|---|---|---|
| F-WINDOWPLACE-R1-01 | defect | major | 管理窗口缺少显示后二次定位；异 DPI 首显的 WM_DPICHANGED 建议矩形、最小化还原的旧位置会覆盖光标锚点 | glm + kimi + qwen（同根因合并） |
| F-WINDOWPLACE-R1-02 | defect | minor | place_near_cursor 用最小化窗口的图标矩形计算宽高与 clamp | glm |
| Q-WINDOWPLACE-R1-01 | question | — | 记录称“删除 manage 私有 place_near_cursor 实现”，与实际 diff 不符 | glm + qwen |

## 处置

- 修复 F-01：管理窗口在 ShowWindow/SW_RESTORE 之后再定位一次。
- 修复 F-02：place_near_cursor 对 IsIconic 直接返回，恢复后再定位。
- 更正 Q-01 措辞。
- 新快照 `window-placement-r2-20261130` 做 focused 复验。