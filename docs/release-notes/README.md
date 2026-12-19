# 发布说明

本目录保存每个版本的发布说明，文件名与 Git tag 同名（`v<version>.md`），
用于创建或更新对应的 GitHub Release。更早的版本说明见
[GitHub Releases](https://github.com/0xhaic/herdr-pet/releases)。

## 版本索引

| 版本 | 说明 |
| --- | --- |
| [v0.1.21](v0.1.21.md) | macOS 宠物右键菜单新增「隐藏」并自动恢复状态栏图标；修复右键菜单、配置备份与启动报错弹窗 |
| [v0.1.20](v0.1.20.md) | 新增 Windows x64 版本；修复 Direct2D 气泡刷新问题 |
| [v0.1.19](v0.1.19.md) | 设置面板新增「隐藏托盘图标」；图标隐藏时可右键宠物打开精简菜单 |
| [v0.1.18](v0.1.18.md) | 气泡避让屏幕边界；拖动以宠物屏幕位置为基准 |
| [v0.1.17](v0.1.17.md) | 按 Herdr 已读状态拆分 done/review；Thinking 省略号动画 |
| [v0.1.16](v0.1.16.md) | 子 agent 通过 `terminal.peek` 打开浮层；同级子 agent 优先 |
| [v0.1.15](v0.1.15.md) | 气泡运行状态图标与原生旋转加载指示器 |

v0.1.0–v0.1.14 的发布说明见 GitHub Releases。

## 与发布流程的关系

- `AGENTS.md` 要求每次发版前新增本目录下的 `v<version>.md`，面向用户分节说明
  变更（建议按 `## 新增` / `## 修复` / `## 说明`，也已有版本使用 `## 调整`），
  并在末尾保留统一的 DMG 签名提示；格式参考 [v0.1.15.md](v0.1.15.md)。
- macOS 与 Windows 的 tag 构建都会校验该文件存在且非空；旧 tag 缺失时从默认分支
  回填，仍缺失则构建失败，不会创建或更新 GitHub Release。
- tag 构建用该文件创建或更新同名 GitHub Release，并附带 macOS dmg 与 Windows exe。
