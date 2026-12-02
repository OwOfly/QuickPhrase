# 复核记录 — manage-reorder r1（管理列表手动排序，full）

- snapshot_id：`manage-reorder-20261202`
- parent_snapshot_id：`null`；module_base_snapshot_id：`null`
- base：`a31854c4b4098d3c48fcef234ba042701658e3eb`（v0.1.9）；target：`working-tree`
- module.diff：两文件，SHA256 `af5e4f781556e8872c63e469733d5b24859ee4da247d337f74d7d73a00072ff0`
- review_input：`review-input/manage-reorder-20261202/`
- reviewer_agent：`reviewer-manage-reorder-20261202`（per-run，只读，隔离探针通过：live repo denied，无 edit/shell/grep）
- review_profile：`full`；review_lens：`full`（medium 风险，三家同 brief）
- rubric：`review-brief-v8`，sha256 `137ff34…0f7f`；shared_core_sha256：`abc1c92…882a`
- spec/acceptance sha256：`bad6e86…f19f`
- 机械门禁：PASS（fmt/clippy/test 198/198；便携副本 3 行拖拽 e2e，revision 90→91）
- 风险：medium；security_sensitive：no

## 三家结论

| 模型 | status | defect | quality | questions |
|---|---|---|---|---|
| glm-5.3#max | CHANGES_REQUIRED | 3 major / 2 minor | 1 minor | 1 |
| kimi-k3.1-pro#max | CHANGES_REQUIRED | 3 major / 1 minor | 0 | 1 |
| qwen4-max#max | CHANGES_REQUIRED | 3 major / 2 minor | 0 | 2 |

## 合并去重后的 r1 问题

| 规范 ID | 类型/严重度 | 摘要 | 发现模型（本地 ID） | 终态 |
|---|---|---|---|---|
| F-MANAGE-REORDER-R1-01 | defect major | `Ctrl+Up` 令 boundary=index，命中 no-op，功能完全失效 | glm F-01、kimi F-01、qwen F-02 | r2 修复 |
| F-MANAGE-REORDER-R1-02 | defect major | 置顶组尾 `end+1` 解析为普通组首行锚点，报 `pinned_mismatch` | glm F-02、qwen F-03 | r2 修复 |
| F-MANAGE-REORDER-R1-03 | defect major | overlay 滚动条滑道被行拖拽子类劫持，拖动 thumb 可变相重排写盘 | glm F-03、kimi F-03、qwen F-01 | r2 修复 |
| F-MANAGE-REORDER-R1-04 | defect major | 搜索 200 ms 防抖重载不清 drag，旧索引按新 rows 解析 | kimi F-02、qwen Q-01 | r2 修复 |
| F-MANAGE-REORDER-R1-05 | defect minor | 取消拖拽不清插入线，可能残留 2 px 横线；boundary=0 首绘缺失 | glm F-04、qwen F-04 | r2 修复 |
| F-MANAGE-REORDER-R1-06 | defect minor | 阈值前捕获/焦点取消不清 pressed；无按键悬停可进入幽灵拖拽 | glm F-05、kimi F-04、qwen F-05 | r2 修复 |
| F-MANAGE-REORDER-R1-07 | quality minor | 手动排序比较器与组边界算法在视图/存储双份编码 | glm F-06 | r2 修复 |
| Q-MANAGE-REORDER-R1-01 | question | Esc 是否可靠取消自定义拖拽未证实 | kimi Q-01、qwen Q-02 | r2 显式处理并 e2e |
| Q-MANAGE-REORDER-R1-02 | question | `LB_GETCURSEL` 在 `LBS_EXTENDEDSEL` 列表的可用性 | glm Q-01 | r2 改 `LB_GETCARETINDEX` |

说明：qwen 将搜索重载列为 question（不确定 comctl32 是否释放捕获），kimi 列为 major defect；代码路径本身可证，且影响为错误行持久化，r2 按 defect 修复。glm/kimi/qwen 均指出 `blast-radius.md` 的 “New symbols” 子命令因引号解析失败无输出；r2 改为主席直接扫描并重新生成。

## 修复摘要（r2）

1. `keyboard_boundary`：Up=`index-1`，Down=`(index+2).min(end+1)`，组首/组尾返回 None。
2. `reorder_target`：`boundary == end+1` → `anchor=None`（组尾），不再取下一组首行。
3. `list_over_scrollbar`：复用 `ui::listbox_scrollable` + 右侧 `scaled(13,dpi)` lane，按下与阈值双重排除。
4. `reload_list` 开头 `cancel_active_drag`；`reorder_rows` 再次校验空文本查询。
5. 取消路径带 boundary 失效；`NO_BOUNDARY` 哨兵保证 boundary=0 首绘。
6. 捕获/焦点/取消无条件清状态；未拖拽移动校验 `MK_LBUTTON`。
7. `Store::manual_order_cmp` 共用；`grouped_bounds` 泛型化，消除双份组边界算法。
8. Esc 显式取消并 ReleaseCapture；键盘选行改用 `LB_GETCARETINDEX`。
9. 新增 3 个 manage 单测；新增 5 个 e2e 场景（normal、pinned end、scrollbar、Esc、search reload）。

## 结论

r1 三家 full 复核均为 `CHANGES_REQUIRED`，无 blocker；9 项问题全部进入 r2 修复。r1 的 PASS 不适用于修复后代码，最终门禁以 r2 focused 为准。