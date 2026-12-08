<p align="right"><a href="./README.md">中文</a> | <strong>English</strong></p>

<h1 align="center">DeepSeek Harness Launcher</h1>

<p align="center">
  <b>An unofficial Windows desktop app that launches DeepSeek Harness with one click.</b><br/>
  Download the launcher and double-click it. It opens your browser and handles Node.js setup for you.
</p>

---

## ⚠️ Disclaimer

This launcher is an independent community tool with no affiliation with DeepSeek.

- **DeepSeek** owns the copyright and trademarks for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness).
- This project follows the **MIT license** used by DeepSeek Harness.
- “DeepSeek” is a registered trademark of DeepSeek. This project uses the name for descriptive purposes only.

---

## 🚀 Get started in three steps

1. Download `DeepSeek-Harness-Launcher.exe` from the [Releases page](https://github.com/Edgarzwj/DeepSeek-Harness-Launcher/releases).
2. **Double-click** the executable.
3. Wait for your browser to open automatically.

> On the first run, the launcher downloads and installs Node.js in the `runtime` folder beside the executable, keeping it separate from your system installation. Later launches use that local copy. You can do all of this without opening a terminal.

---

## ❓ What is DeepSeek Harness?

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (dsh) is DeepSeek’s official open-source agent harness. It uses an “everything is a plugin” architecture powered by [Cordis](https://github.com/deepseek-ai/cordis).

To launch it from a terminal, run the following command.

```bash
npx @deepseek-ai/dsh web
```

This launcher wraps that command in a Windows desktop application (.exe) so you can start it with a double-click.

---

## ✨ Features

| Feature | What it does |
|------|------|
| Graphical interface | Displays status logs and a progress bar, with a button to open your browser. |
| Automatic Node.js setup | Downloads a portable copy on the first run without requiring administrator privileges. |
| Single-instance lock | Double-clicking again keeps the existing launcher instance running. |
| Fixed port 3080 | Explicitly sets and opens the official default port, so changes to the dsh log format do not affect how the launcher finds the page. |
| Runtime directory fallback | Uses %LOCALAPPDATA% if it cannot write beside the executable. |

---

## 🛠 Build from source

With Python 3.10 or later and tkinter installed, run the following commands.

```bash
pip install pyinstaller Pillow
pyinstaller --onefile --windowed --icon icon.ico --name "DeepSeek-Harness-Launcher" launcher.py
```

The build creates a distributable, single-file application at `dist/DeepSeek-Harness-Launcher.exe`.

---

## 📜 License

MIT
