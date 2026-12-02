# QuickPhrase 快语 v0.1.10 发布说明

- 版本：`0.1.10`（管理列表手动排序）
- 平台：Windows 10 21H2+ / Windows 11 x64
- 资产：`QuickPhrase-0.1.10-win-x64.zip`、`QuickPhrase-0.1.10-win-x64.exe`、`SHA256SUMS.txt`

## 新增

### 管理列表可调整短语顺序

- 空查询的管理列表改为**手动顺序**：置顶组在前，组内按 `sortOrder` 升序；同值按 id。此前列表按最近更新排序，`sortOrder` 只是末位 tiebreak，拖动不会改变位置。
- **拖拽排序**：按住行移动超过 6 px 进入拖拽，在目标行上/下半区显示 2 px 插入线；松手写盘。拖到列表顶/底边缘时每 60 ms 自动滚动一行。
- **组内约束**：置顶与普通短语是两个独立组，插入线夹在源组内，不能跨组；普通组末尾可直接落到组尾。
- **键盘**：列表焦点下 `Ctrl+↑` / `Ctrl+↓` 将唯一选中行在组内上/下移动一位；多选/零选不移动。移动后保持编辑行选中。
- 顺序写入既有 `sortOrder` 并走原 `save_data`；组内重编号为 0..n，保存失败回滚旧值。搜索有文本时仍按相关度排序并禁用拖拽；回收站禁用。

## 修复（三家复核发现）

- 右侧 overlay 滚动条滑道不再被行拖拽劫持；拖 thumb 只滚动，不改顺序。
- 置顶组末尾的落点改为 `anchor=None`，不再误撞普通组首行并报“不能混排”。
- 搜索 200 ms 防抖重载会取消进行中的拖拽，旧索引不会按新结果写盘。
- 取消/捕获改变/焦点丢失/Esc 都会失效插入线并释放拖拽，不写盘。
- 键盘移动源改为唯一选中行（`LB_GETSELCOUNT==1` + `LB_GETSELITEMS`），caret 与选中行分离时不会移动未选中行；快速连发 Ctrl+↓ 时单飞守卫丢弃重复消息。

## 验证

- `cargo fmt -- --check`、`cargo clippy --all-targets -- -D warnings`、`cargo test`：202/202。
- 6 个端到端场景：普通拖拽、置顶组尾、滚动条滑道、Esc 取消、搜索重载取消、连续键盘移动 caret 跟随。
- 三家独立复核：r1 `full`（glm/kimi/qwen）发现 4 major + 2 minor + 1 quality minor + 2 questions；r2 focused 全部闭环，kimi 另发现 1 个 minor（caret/选中分离）；r3 focused 三家均 `PASS`。记录见 [`docs/reviews/`](docs/reviews/)。

## 已知限制

- 真实 Ctrl 键盘态、真实鼠标捕获手感、多显示器 DPI 切换未自动化实测；已由代码审查、单测和合成消息覆盖。
- 拖拽进行中同时按 Ctrl+↓ 的极端组合可产生两次投递；r1/r2 既有，本版未硬化，必要时再拖一次即可恢复。
- 未做代码签名，Windows SmartScreen 可能提示“未知发布者”。

## 升级

- 替换 EXE 不会改动数据；便携模式继续使用 `<exe>\data`。
- 从 0.1.9 升级可直接覆盖 `QuickPhrase.exe`。