# 手套发射器（Glove Launcher）

桌面悬浮小玩具：启动后屏幕底部出现一只金色手套，按空格朝鼠标方向发射会跳舞的小浣熊，回车（Enter）打响指随机清掉一半。

> 本仓库只放安装包，源码不公开。

## 下载

到 [Releases](https://github.com/Chen202301/glove-launcher-releases/releases/latest) 下载对应版本：

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Windows x64 | `glove-launcher-<版本>-x64-setup.exe` | 安装版 |
| Windows x64 | `glove-launcher-<版本>-x64-portable.exe` | 免安装，双击即用 |
| macOS Apple 芯片 | `glove-launcher-<版本>-arm64.dmg` | M1/M2/M3/M4 |
| macOS Intel | `glove-launcher-<版本>-x64.dmg` | Intel Mac |

## 安装说明

**Windows**：未签名，首次运行 SmartScreen 会拦一下 → 点「更多信息」→「仍要运行」。

**macOS**：未公证，首次打开被拦时右键 → 打开；或执行：
```
xattr -cr "/Applications/手套发射器.app"
```

## 怎么玩

| 操作 | 效果 |
| --- | --- |
| 空格（按住连发） | 发射浣熊，按住会逐渐加速到 15 只/秒 |
| 回车 Enter（也兼容 Shift+空格） | 打响指，随机清掉一半 |
| 右键手套 | 换发射物 / 音乐音效 / 手套大小 / 改快捷键 / 退出 |
| 左键拖动手套 | 移动位置 |

启动时会自动聚焦，直接按空格就能用。手套右侧有操作提示，可勾选「不再提示」。

## 已知限制

- Windows 独占全屏（Exclusive Fullscreen）游戏里悬浮层不显示，请用窗口化 / 无边框全屏。
- 安装包未签名，系统会有安全提示。
- 素材为个人娱乐用途，请勿商用。
