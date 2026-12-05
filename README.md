# QuickShot

**A tiny, portable screenshot tool for Windows.**
It lives in your system tray — press **Ctrl+Alt+A**, drag a box, and the screenshot is saved and copied to your clipboard.

No installer, no account, no ads. About 250 KB.

## Download

Get the latest `QuickShot.exe` from **[Releases](https://github.com/svemsun/QuickShot/releases)** and double-click it. That's it.

> On first launch Windows SmartScreen may say *"Windows protected your PC"*. Click **More info → Run anyway**. This only happens once.

## Features

- **Ctrl+Alt+A** to capture a region (falls back to **Ctrl+Shift+A** if another app already uses it)
- Right-click or **Enter** to capture the whole screen, **Esc** to cancel
- Saves a PNG automatically **and** copies it to the clipboard — just paste
- Runs quietly in the tray and starts with Windows
- Multi-monitor and high-DPI aware
- English or Chinese interface, matching your Windows language
- Every screenshot carries the author's invisible watermark — drop an image onto `QuickShot.exe` to verify it

## How to use

| Action | What it does |
|---|---|
| **Ctrl+Alt+A** | Start a screenshot |
| Drag with left mouse | Select an area — release to capture |
| Right-click / Enter | Capture the full screen |
| Esc | Cancel |
| Left-click tray icon | Start a screenshot |
| Right-click tray icon | Open folder · Change save folder · Verify watermark · Start with Windows · About · Exit |

Screenshots are saved to `Pictures\QuickShot` by default. You can change this from the tray menu.

## Verify the official build

SHA-256 of the official **v1.0** `QuickShot.exe`:

```
471871daecc09b11e29e359ff2775255eda87214656efdfcb40e179ac8a73f79
```

Check it in PowerShell with `Get-FileHash QuickShot.exe`. Modified copies of the program refuse to start.

## Support

QuickShot is free. If it saves you time, you can buy the author a coffee ☕

**[paypal.me/lingyouliyu](https://paypal.me/lingyouliyu)**

You can also click the **❤ Sponsor** button at the top of this page, or choose **☕ Support the author** in the tray menu. Thank you!

## License

© 2026 **svemsun**. All rights reserved.

QuickShot is free to use for personal and commercial purposes. You may not modify, decompile, repackage or redistribute it, or remove the author's name or watermark, without written permission. See [LICENSE](LICENSE).
