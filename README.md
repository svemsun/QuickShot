# 快捷截图 QuickShot

一个极简、免安装的 Windows 截图工具。常驻托盘，按 **Ctrl+Alt+A** 即可框选截图，自动保存并复制到剪贴板。

A tiny, portable screenshot tool for Windows. Lives in the tray — press **Ctrl+Alt+A**, drag a box, done.

## 下载 Download

到 [Releases](https://github.com/svemsun/QuickShot/releases) 下载最新的 `QuickShot.exe`，双击运行即可（无需安装，约 250 KB）。

> 首次运行如果出现"Windows 已保护你的电脑"，点 **更多信息 → 仍要运行**。

## 功能 Features

- **Ctrl+Alt+A** 框选截图（被 QQ 占用时自动改为 Ctrl+Shift+A）
- 右键 / 回车 = 整屏，Esc = 取消
- 自动保存 PNG，同时复制到剪贴板，可直接粘贴
- 开机自启，常驻托盘，不打扰
- 支持多显示器、高分屏
- 每张截图都嵌有作者隐形水印；把图片拖到 exe 上即可验证

## 使用 Usage

| 操作 | 说明 |
|---|---|
| Ctrl+Alt+A | 开始截图 |
| 左键拖动 | 框选区域，松开即完成 |
| 右键 / 回车 | 截取整个屏幕 |
| Esc | 取消 |
| 托盘左键 | 开始截图 |
| 托盘右键 | 打开截图文件夹 / 更改保存位置 / 验证水印 / 开机自启 / 退出 |

## 校验官方版本 Verify

官方版本 v1.0 的 SHA-256：

```
1ede7332200af7c470556a998e5880f47c936b50424fa0e087da38e12e7b9e24
```

在 PowerShell 中运行 `Get-FileHash QuickShot.exe` 对比。被修改过的程序会拒绝运行。

## 版权 License

© 2026 **svemsun**. 保留所有权利 All rights reserved.

本软件免费供个人和商业用途使用。未经作者书面许可，不得修改、反编译、重新打包或再发布本软件，不得移除或更改其中的作者署名与水印。详见 [LICENSE](LICENSE)。
