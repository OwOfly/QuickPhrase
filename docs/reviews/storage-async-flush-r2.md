# 复核记录 — storage-async-flush r2（focused 修复复验）

- snapshot_id：`storage-async-flush-r2-20261127`
- parent_snapshot_id：`storage-async-flush-20261127`；module_base_snapshot_id：`null`
- base：`a8235979604c5dc95855a69b1190ba1483982449`（v0.1.6）
- target：`working-tree`（修复后提交见下方“最终代码”）
- module.diff：`src/storage.rs`，SHA256 `bb6d79bca68a5e9e8a7f95202360ad71cc80a4e67234ca0f0f09559da67a785b`（修复前版本；随后追加批内顺序修复）
- review_input：`review-input/storage-async-flush-r2-20261127/`
- reviewer_agent：`reviewer-storage-async-flush-r2-20261127`（per-run，只读）
- review_profile：`focused`；review_lens：`none`；risk：`high`；security_sensitive：`no`
- rubric：`review-brief-v8`，sha256 `137ff344…0f7f`；shared_core_sha256：`3c2eafc5…114d`
- 机械门禁：PASS（fmt/clippy/test 197；release 构建；交互式 smoke N/A + 理由）

## 复验结论

| 模型 | F-R1-01 | F-R1-02 | F-R1-03 | F-R1-04 | F-R1-05 | 新问题 | status |
|---|---|---|---|---|---|---|---|
| glm-5.3#max | resolved | resolved | resolved | partial → nit（不重试） | resolved | 无 | PASS_WITH_NOTES |
| kimi-k3.1-pro#max | resolved | resolved | resolved | partial（不重试） | resolved | 无 | PASS_WITH_NOTES |
| qwen4-max#max | resolved | resolved | resolved | resolved | resolved | F-R2-01 minor（批内先删后刷） | PASS_WITH_NOTES |

## 修复内容

1. `backup_file` 硬链接成功后对备份稳定路径 `schedule_flush`；复制回退同样排队，不再内联 `sync_file`。
2. `schedule_flush`/`schedule_delete` 在 worker 不可用时同步内联执行。
3. `flush_disk` 的完成通知返回失败计数，非 0 记录 warn。
4. `recovery_does_not_backup_the_corrupt_main` 枚举备份前补 `flush_disk()`。
5. 复核后追加：worker 批内顺序改为“先刷盘、后删除”，避免同批 `flush(B)`+`delete(B)` 时删除吞掉屏障（qwen F-R2-01，minor）。

## Finding 生命周期

| id | 严重度 | 状态 |
|---|---|---|
| F-STORAGE-ASYNC-R1-01 | major | resolved（三家） |
| F-STORAGE-ASYNC-R1-02 | major | resolved（三家） |
| F-STORAGE-ASYNC-R1-03 | minor | resolved（三家） |
| F-STORAGE-ASYNC-R1-04 | minor/nit | partial：失败不重试，记技术债（spec 允许） |
| F-STORAGE-ASYNC-R1-05 | minor | resolved（三家） |
| F-STORAGE-ASYNC-R2-01 | minor | 已修复（批内顺序调整），未再派轮次 |

## 最终门禁

- 无未闭环 defect blocker/major；无 acceptance_violation=yes。
- 遗留技术债：①刷盘失败不重试；②flush worker 与 usage worker 两套近似实现未合并；③失败计数按批不跨批累计。
- focused PASS 仅覆盖上述 5 项与本次 diff；模块整体结论以 r1 + r2 合并为准。

## 全量回归（修复后构建）

- smoke 10/10、tray 19/19、tag-batch 10/10、panel 16/16、host-matrix 10/10、perf 6/6。
- inject-smoke 与 snippet-hotkey-smoke 因当前桌面无法把 host probe 置前而失败；用 v0.1.5 对照同样失败，判定环境限制，非本次回归。
- 内部写路径：data 保存 4.5–15 ms、settings 保存 3.7–6.6 ms（隔离实测）。唯一剩余同步刷盘为用户主动导出文件（`write_new_file` 的 `sync_all`，D 盘约 0.6–0.9 s/次）。