# 复核记录 — storage-async-flush r1

- snapshot_id：`storage-async-flush-20261127`
- parent_snapshot_id：`null`；module_base_snapshot_id：`null`
- base：`07313716b961bc9d6e5911af7fba4362af94ab73`（v0.1.5）
- target：`a8235979604c5dc95855a69b1190ba1483982449`（v0.1.6）
- module.diff：`docs/reviews/storage-async-flush-r1/snapshot/module.diff`，475→504 行（manifest 行数字段有误，见 Q-01），SHA256 `76e3a57252cc0d1eec9adc005d4ed4d02ffd8508bcae0876d50aa90b88ffc341`
- target_tree：`snapshot/target_tree/`（86 文件）
- review_input：`review-input/storage-async-flush-20261127/`
- reviewer_agent：`reviewer-storage-async-flush-20261127`（per-run，只读 input；隔离验证通过：live repo 拒绝、edit/shell 不可用）
- dispatch_version：`v2`；review_profile：`full`；risk：`high`（数据持久化/崩溃一致性）；security_sensitive：`no`
- lenses：glm=`defect-security`、kimi=`architecture-quality`、qwen=`spec-tests`
- rubric：`review-brief-v8`，sha256 `137ff344adc17869ee9b8ddd6593c31b07b9dad8f6bc0946a7d838cfb3190f7f`（review_input 副本）
- shared_core_sha256：`536cb330f73fb8485585aa55ff33cf668650346dd385f0d3ef8704fce3972d88`
- lens_section_sha256：glm `a9a7e804…fb5f3` / kimi `4b0c2896…186a22` / qwen `3d96e3db…94ac50`
- 机械门禁：PASS（build/fmt/clippy/test 197/smoke 10；交互式 smoke N/A + 理由）
- history / blast_radius：PROVIDED（`history.md`、`blast-radius.md`）
- 说明：发布后回顾性复核，rubric 冻结晚于实现，不作为 v0.1.6 发布门禁。

## 三个模型结论

| 模型 | lens | defect | quality | questions | status |
|---|---|---|---|---|---|
| glm-5.3#max | defect-security | 1 major + 1 minor | 0/0/1 nit | 2 | CHANGES_REQUIRED |
| kimi-k3.1-pro#max | architecture-quality | 2 major | 0/2/0 minor | 0 | CHANGES_REQUIRED |
| qwen4-max#max | spec-tests | 1 major + 1 minor | 0 | 3 | CHANGES_REQUIRED |

## 合并后的 finding

| id | 类型 | 严重度 | 摘要 | 来源 |
|---|---|---|---|---|
| F-STORAGE-ASYNC-R1-01 | defect | major | 硬链接备份 inode 从未被刷盘；按路径合并刷盘在替换后指向新 inode，断电可丢最新保存+其备份 | glm + kimi + qwen（同根因合并） |
| F-STORAGE-ASYNC-R1-02 | defect | major | 硬链接失败回退仍在调用线程同步刷盘两次 | kimi |
| F-STORAGE-ASYNC-R1-03 | defect | minor | flush worker 启动/发送失败无同步回退 | glm |
| F-STORAGE-ASYNC-R1-04 | quality | minor | 刷盘失败不可见/不重试 | kimi |
| F-STORAGE-ASYNC-R1-05 | defect/test | minor | 回收站恢复测试与异步裁剪竞态 | qwen |

## 问题（question，已核实或说明）

- Q-01：manifest 行数 475 vs 实际 504 —— 行数统计口径错误；已更正。
- Q-02：GitHub Release 资产 digest 证据未入快照 —— 已在 r2 gate 补原始输出。
- Q-03：history.md 中文提交信息乱码 —— 编码问题，r2 重新采集。
- glm Q-01/Q-02：断电实际表现、FAT32 回退延迟 —— 属于 spec 已声明支持范围/已知限制；FAT32 回退已在本轮改为后台刷盘。

## 处置

- 修复 F-01/F-02/F-03/F-05，F-04 的“不重试”保留为非阻塞质量债。
- 新快照 `storage-async-flush-r2-20261127` 做 focused 复验。
- 结论：r1 `CHANGES_REQUIRED`；v0.1.6 已发布，需评估补丁版本。