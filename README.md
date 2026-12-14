# Claude Code Kit (CCKit)

**English** | [한국어](README.ko.md)

> ### 🇰🇷 [한글 사용자는 여기를 눌러 한글 설명서를 보세요](README.ko.md)

**A Windows tray app for managing many [Claude Code](https://claude.com/claude-code) CLI sessions from one panel.**

See which sessions are working and which are waiting, reopen closed ones with their conversation, send them to the background, and turn on remote control, without typing the commands each time.

**[Download CCKitSetup.exe](https://github.com/hull-kr/Claude-Code-Kit/releases/latest/download/CCKitSetup.exe)** ([zip](https://github.com/hull-kr/Claude-Code-Kit/releases/latest/download/CCKitSetup.zip) if your browser blocks the .exe) | Windows 10/11 | Freeware | [macOS version](https://github.com/hull-kr/Claude-Code-Kit-Mac)

<p align="center"><img src="docs/images/en/panel.png" width="820" alt="CCKit panel listing Claude Code sessions with state, folder and remote status"></p>
<p align="center"><sub>Illustration of the English interface with sample sessions.</sub></p>

> CCKit is an independent project. It is not made by, affiliated with, or endorsed by Anthropic.
> The app is free to use, but the source code is not published.

## From CLI command to panel

| Claude Code CLI | In CCKit |
|---|---|
| `claude` | **New session** (pick folder, name and options) |
| `claude --resume <id>` | **Open** on a closed session, or **Resume all** |
| `/remote-control` | **Remote** toggle on the session |
| `/bg` | **To bg** button |
| `/rename` | Double-click the title |
| `claude attach <id>` | **Show view** on a background session |
| Typing an image path | `Ctrl+Shift+V` |

## Features

- **Session panel.** Managed, Open, Closed and All views, with state colors, groups, sorting, multi-select and search by title, folder or group.
- **Managed sessions.** Star the sessions you use often. They stay in the list after closing, and **Resume all** in the tray menu reopens them with their conversations.
- **Image paste.** Press `Ctrl+Shift+V` in the terminal. The clipboard image is saved in the session folder and its path is typed for you.
- **Remote control.** Turn it on for a session, then continue that session from claude.ai/code or the Claude mobile app.
- **Restore after reboot.** Optionally reopen the sessions that were open before the restart when you sign in.
- <a id="session-api"></a><a id="third-party-api"></a>**Per-session API settings.** Use an Anthropic API key or an OpenRouter key for one folder, while your other folders keep your normal login. ([한글 설명](README.ko.md#session-api))
- **Code Mode (experimental).** Turn on Claude Code's experimental Code Mode for a single new session. Requires Claude Code 2.1.323 or later. Remote control is not available in these sessions.
- **Session retention.** Claude Code deletes old conversations after 30 days by default. Change that period in Settings, and see which sessions have expired.
- **Login check.** Find out when a leftover API key is overriding your subscription login, and clear it.
- **Subagents.** See how many subagents a session is running, and click to list them.
- <a id="notice"></a>**Notices.** CCKit news appears in the panel. Posts are in Korean. ([한글 설명](README.ko.md#notice))
- <a id="update-alert"></a>**Updates.** CCKit tells you when a new version is available and can install it for you. ([한글 설명](README.ko.md#update-alert))
- **Languages.** Korean, English, Japanese and Chinese. The app starts in Korean.

## Install

1. Download and run `CCKitSetup.exe`.
2. Windows SmartScreen will show **"Windows protected your PC"**, because the installer is not code-signed. If you are comfortable running it, choose **More info**, then **Run anyway**.
3. Choose which prerequisites to install: Node.js, Git, Python and Claude Code. The installer downloads Node.js, Git and Python from their official sites. Anything already installed is shown with its version and left unchecked.
4. Double-click the tray icon to open the panel.

The app starts in Korean. To switch to English, open **설정** (Settings) at the left, change **언어 / Language**, then click **저장** (Save). The panel restarts in the new language.

If `claude` or `node` is not found after installing, open a new terminal. If that does not help, use **Settings > Register / repair PATH**.

## Open a closed session from your phone

While CCKit is running on the PC, ask any session that is already open in the Claude mobile or desktop app:

```
Open the "my-project" session with CCKit
```

Claude Code then runs this command on your PC:

```
"%LOCALAPPDATA%\CCKit\CCKit.exe" --open my-project
```

The session opens on the PC. If remote control is on by default in your Claude Code, it also appears in the app's session list. The name must match exactly. If several sessions share a name, use the first characters of the session ID instead.

## The `ccd` shortcut

CCKit can add a `ccd` command, which runs `claude --dangerously-skip-permissions`. Claude Code will then run commands and edit files **without asking first**, so use it only in folders where you accept that risk. You can remove the command in Settings.

## Feedback

Bug reports and questions are welcome in [Issues](https://github.com/hull-kr/Claude-Code-Kit/issues).

Made by [hull.kr](https://hull.kr). © 2026 hull.kr
