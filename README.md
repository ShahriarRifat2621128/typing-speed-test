# Keystroke — Typing Speed Test

A fast, focused typing speed test that runs in the browser and as downloadable Android, Windows and Mac apps.

## Try it live

**https://shahriarrifat2621128.github.io/typing-speed-test/**

No sign-up and no install needed — open the link, click the passage, and start typing. The timer starts on your first keystroke.

## Download (no GitHub login needed)

Get the latest builds from the public release:

**https://github.com/ShahriarRifat2621128/typing-speed-test/releases/tag/v1.0.0**

- **Android:** `TypingSpeedTest-Android-1.0.0.apk` (Capacitor WebView wrapper; allow "install from unknown sources" if Android asks)
- **Windows:** `TypingSpeedTest-Windows-1.0.0.exe` (portable Electron build — just run it)
- **Mac:** `TypingSpeedTest-Mac-1.0.0-*.dmg` for Intel (`x64`) or Apple Silicon (`arm64`) (unsigned Electron build; right-click → Open the first time if Gatekeeper warns)

## Features

- **Modes:** Words, Quotes, and Code (real code with symbols)
- **Durations:** 15s, 30s, or 60s tests, with New text and Restart
- **Live stats:** words per minute, accuracy, time left, and characters typed
- **Results:** WPM (correct characters) and raw WPM, with a second-by-second breakdown of your last finished test
- **Personal best and recent tests**, saved on your device only — history never leaves your browser
- **On-screen keyboard** that lights up the next key you need
- **Light/dark theme** and optional **key sounds**
- Correct letters turn dark, mistakes turn red; `Esc` restarts and Backspace fixes a character

## How it is built

- `index.html` — the whole web app in a single file, served by GitHub Pages from the `main` branch root
- `main.js` + `package.json` — Electron wrapper for the Windows and Mac builds
- `.github/workflows/release.yml` — GitHub Actions workflow that builds the Android APK (Capacitor), Windows EXE and Mac DMG and publishes them to the public `v1.0.0` release
Also available in the same release, in every other form: **web app ZIP** (`TypingSpeedTest-Web-1.0.0.zip`), **tar.gz** (`TypingSpeedTest-Web-1.0.0.tar.gz`), **single-file HTML** (`TypingSpeedTest-1.0.0.html` — open it in any browser), **Windows ZIP**, **Mac ZIP** (Intel and Apple Silicon), and **Linux AppImage / tar.gz**. Download whichever form suits you — no login needed.
