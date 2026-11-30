# 复核记录 — window-placement r2（focused 修复复验）

- snapshot_id：`window-placement-r2-20261130`
- parent_snapshot_id：`window-placement-20261130`；module_base_snapshot_id：`null`
- base：`b21c0606c81612142c7f555bf6afd92a315cb4d5`（v0.1.8）；target：`working-tree`
- module.diff：三文件，SHA256 `aa4daa6389dc1fa09eebb132b677ed0d48e7fca6e413e27a630ab56ff672c79f`
- review_input：`review-input/window-placement-r2-20261130/`
- reviewer_agent：`reviewer-window-placement-r2-20261130`（per-run，只读）
- review_profile：`focused`；review_lens：`none`
- rubric：`review-brief-v8`，sha256 `137ff344…0f7f`；shared_core_sha256：`616faf45…c67e`
- 机械门禁：PASS（fmt/clippy/test 197/197；管理 (1200,400)→(1216,416)，设置 (600,500)→(616,516)；跨 DPI/最小化 N/A + 原因）

## 复验结论

| 模型 | F-R1-01 | F-R1-02 | Q-R1-01 | 新问题 | status |
|---|---|---|---|---|---|
| glm-5.3#max | resolved | resolved | resolved | 无（证据问题已撤回） | PASS |
| kimi-k3.1-pro#max | resolved | resolved | resolved | 无 | PASS |
| qwen4-max#max | resolved | resolved | resolved | Q-R2-02（E1 复合场景） | PASS_WITH_QUESTIONS |

## 修复内容

1. 管理窗口 show：隐藏时 ShowWindow 前定位一次；`ShowWindow`/`SW_RESTORE` 后、置前台前再定位一次，覆盖 `WM_DPICHANGED` 建议矩形与还原旧位。
2. `ui::place_near_cursor`：`IsIconic` 直接返回，避免最小化图标矩形；调用方在恢复后定位。
3. 记录措辞更正为“新增 ui 公共实现 + manage/settings 接入”。

## 问题终态

- Q-R2-01（history/blast 缺失）：resolved，两文件已补入并重新打包。
- Q-R2-02（blast 行号漂移/疑似清单过期）：resolved，blast 已在 r2 target 重新生成并绑定；主席核对文件哈希与 input-manifest 一致（`9b63aad…`）。
- Q-R2-03（qwen：blast 绑定旧树）：与 Q-R2-02 同根因，已随重建闭合。

## 接受的残余风险（书面）

- **Q-WINDOWPLACE-R2-02（qwen）**：最小化 + 隐藏 + 异 DPI 复合场景下，二次定位的 SetWindowPos 自身跨 DPI 可能再次触发 WM_DPICHANGED，嵌套 SetWindowPos 的生效次序静态不可证（E1）。当前单显示器环境无法实测。
  - 接受理由：常规路径（异 DPI 首显、最小化还原）已通过静态因果链与设置窗口同构修复；复合场景需要同时满足三个条件，且即使发生，窗口仍在工作区内，只是锚点偏差。
  - 处置：记为已知限制；在有多显示器/异 DPI 环境时补一次手工验证（最小化→关闭→光标移到异 DPI 显示器→重开）。
- `history.md` 的 commit 主题存在编码乱码（哈希/日期可读），不影响结论；后续导出修正。
- 隐藏且最小化窗口重开可能先在旧 normal 位置出现一帧，再跳到光标（spec 允许的取舍）。

## 结论

r1 的 3 项问题全部闭环；r2 三家复验 2 PASS + 1 PASS_WITH_QUESTIONS，残余仅上述已书面接受的 E1 风险。focused PASS 仅覆盖本轮范围。