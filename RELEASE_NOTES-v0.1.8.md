# QuickPhrase 快语 v0.1.8 发布说明

- 版本：`0.1.8`（`0.1.7` 的管理窗口万条性能优化）
- 平台：Windows 10 21H2+ / Windows 11 x64
- 资产：`QuickPhrase-0.1.8-win-x64.zip`、`QuickPhrase-0.1.8-win-x64.exe`、`SHA256SUMS.txt`

## 优化

### 万条短语库下管理窗口不再卡顿

- 原实现每次搜索输入（EN_CHANGE）都同步重建整个中间列表：`LB_RESETCONTENT` + 每条一次 `LB_ADDSTRING`，并为每行克隆标题/预览/分类。
- 10,000 条实测：每次按键 598–785 ms；清空筛选 538–654 ms；全量列表下保存短语 538–572 ms。
- 现在：
  - 搜索输入加 200 ms 防抖，停手后再筛选。
  - 中间列表改为 `LBS_NODATA` 虚拟列表：只保存条目数量，按索引从 `phrase_rows` 自绘，不再逐条插入字符串。
  - 分类名查找改为 HashMap；标签小写预计算，减少每行重复分配。
- 10,000 条实测：按键返回 0–3 ms；停手后一次重建约 11 ms；清空筛选 1 ms 返回、重建约 11 ms；全量列表下保存 73 ms。

### 取舍

- 列表不再保存字符串，失去“键入首字母跳转”；列表本来就是 owner-draw 自绘，屏幕阅读器逐项读名也依赖自绘内容。
- 搜索结果是停手约 200 ms 后出现，而不是逐键刷新。

## 验证

- `cargo fmt --check`、`cargo clippy --release -- -D warnings`、`cargo test`：197/197
- 全量回归：smoke 10/10、tray 19/19、tag-batch 10/10、panel 16/16、host-matrix 10/10、perf 6/6、snippet-hotkey 16/16
- `inject-smoke` 在当前桌面因前台焦点限制失败；v0.1.5 对照同样失败，非本版回归
- 10k 列表计数验证：`zzzz=0`、`alpha=10000`、`key=1429`、清空=10010

## 已知限制

- 机械盘上导出文件仍执行一次同步刷盘（约 0.6–0.9 s/次），属用户主动操作。
- 未做代码签名，Windows SmartScreen 可能提示“未知发布者”。

## 升级

- 替换 EXE 不会改动数据；便携模式继续使用 `<exe>\data`。
- 从 0.1.7 升级可直接覆盖 `QuickPhrase.exe`。