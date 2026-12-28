# Claude Code Kit (CCKit)

**English** | [한국어](README.ko.md)

> ### 🇰🇷 [한글 사용자는 여기를 눌러 한글 설명서를 보세요](README.ko.md)

**Why it was built** - CCKit is a tool made by a Claude Code and AI agent instructor who got fed up with installation. Claude Code is meant to be used in the terminal (CLI), but non-developers who were new to it often ran into trouble during installation, and each time it could eat **2-3 hours** out of the actual class time. So it was made to set everything up with a single installer, and as it was used, session management and many other features became necessary too - it is still being updated with new features.

<a id="compare"></a>
### 🆚 How is it different from similar tools?

There are already several tools that wrap Claude Code. Most of them help **developers who have already installed Claude Code and signed in** run many tasks at once. CCKit starts one step earlier - **where first-time users get stuck**.

| Item | CCKit | Orca | ittop | claudectl |
|---|---|---|---|---|
| Form | Tray + panel, keeps using Windows Terminal | Workbench that runs many agents together (app) | Desktop app with a built-in terminal | Text screen inside the console |
| OS | Windows, Mac | Windows, Mac, Linux | Windows, Mac | Windows |
| Installing Node.js, Git, Claude Code and setting PATH | Done by one installer | Install by hand | Install by hand | Install by hand |
| `claude` command not found | Registers and repairs PATH | No | No | Only auto-detects it |
| Reopening a closed session (`claude --resume`) | Click it in the list | No | Only offers to relaunch the last one | List, search, favorites |
| Restoring sessions after a reboot | Reopens the sessions that were open | No | No | No |
| Remote (phone, web) | Revives official remote control; open and close from the app | Its own phone app (beta) | No | No |
| Getting a screenshot into the terminal | `Ctrl+Shift+V` image paste | No | No | No |
| A different API key and model per session | Per-session API settings | No | Start command only | Model and effort only |
| Running many tasks at once | Several sessions in tabs or windows | A git worktree per task | Tiled terminals in one window | No |
| Waiting-for-input alerts | No | Status display | Windows notification | No |
| Diff view, in-app browser | No | Yes | File preview | No |
| CLAUDE.md, MCP management | No | No | No | Auto-generates CLAUDE.md, shows MCP status |
| Screen languages | 한국어, English, 日本語, 中文 | English | English | English |
| Notices, updates | In-panel notices, auto-update | Auto-update | Auto-update | No |
| Price | Free | Free (open source) | Free (open source) | Free (open source) |

If you need a development workbench that runs many agents at once, Orca is the right fit, and it works alongside CCKit. CCKit focuses on **getting through installation and never losing the sessions you were working in**.

<sub>As of December 2026. The other tools update often. claudectl has since been renamed archeus.</sub>

### ⭐ Features at a glance

| Area | Feature | In one line |
|---|---|---|
| Setup | 🧩 **Prerequisite installer** | The installer downloads Node.js, Git, Python and Claude Code from their official sites and registers PATH |
| Setup | 🛠️ **Register / repair PATH** | When `claude` or `node` can't be found, finds where they are installed and adds them to PATH again |
| Setup | ⌨️ **ccd shortcut** | Type `ccd` in any folder to start Claude Code without permission prompts |
| Login&nbsp;·&nbsp;API | 🔑 **Login Check** | Check and start your subscription login, check, save or clear API keys |
| Login&nbsp;·&nbsp;API | 🌐 **Per-session API** | Save OpenRouter and Anthropic API keys as profiles and open each session (folder) with its own key and model |
| Open | ➕ **＋ New session** | Create a session in one step with folder, name, remote control, Managed and API profile |
| Open | ⚡ **Code Mode** | Open a new session in Claude Code's experimental Code Mode |
| Open | 📂 **Open closed sessions** | Pick a closed session from the list and continue the conversation, no `claude --resume` typing |
| Open | ★ **Managed · Resume all** | Keep your regular sessions in Managed and reopen them all at once |
| Open | 🔄 **Restore after reboot** | Sessions that were open before a reboot reopen when you sign in |
| Open | 📲 **Open sessions from the app** | Say "open the ○○ session with CCKit" in the mobile or desktop app and it opens on your PC |
| Manage | 🗂️ **Control panel** | Managed, Open, Closed and All tabs, state colors, act on many sessions at once |
| Manage | ✏️ **Rename** | Double-click the title to rename a session (`/rename`) |
| Manage | 🏷️ **Groups · search** | Put sessions in groups and find them by title, folder or group |
| Manage | 🖱️ **Right-click menu** | Restart, remote control, Managed, To bg, Open folder, Copy session ID and more in one place |
| Manage | 🌙 **To bg · Show view** | Send a session to the background without a window and bring it back on screen when needed |
| Manage | 🔹 **Subagents** | Click "Sub N" in the State column to list the agents at work |
| Manage | 🧑‍💻 **VS Code terminal sessions** | Sessions started in a VS Code terminal get rename, remote, close, restart and image paste; closed sessions can be opened in VS Code |
| Manage | 🖥️ **Desktop app sessions** | Claude Code desktop app sessions show up in the list, with a Switch to CLI guide |
| Manage | ⏳ **Retention · Expired** | Change how long Claude Code keeps conversations, deleted sessions are marked "Expired" |
| Manage | 🧹 **Clean empty** | Remove leftover sessions with no conversation in one go |
| Remote | 📱 **Remote control** | Control this PC's sessions from your phone or the web (claude.ai/code), one toggle on or off |
| Remote | 🔁 **Remote control revival** | A session closed with remote control on gets it back when reopened |
| Remote | 💤 **Sleep prevention · remote keep-alive** | Keeps the PC awake so remote control doesn't drop, and keeps idle remote sessions connected |
| Extras | 🖼️ **Image paste** | After a screenshot, `Ctrl+Shift+V` saves the image and types its path in the terminal |
| Extras | 📢 **Notices · update alerts** | Read CCKit news inside the panel, install big updates right from a popup |
| Extras | 🌐 **Languages** | 한국어 / English / 日本語 / 中文 |


**Run the everyday [Claude Code](https://claude.com/claude-code) CLI commands from a Windows control panel, one click at a time.**

Instead of typing `/remote-control`, `/bg`, `/rename`, `claude --resume` or `claude agents` in each terminal, use the control panel that lives in your system tray to **open, close and manage sessions, send them to the background, and control them remotely from your phone or the web**.

<p align="center">
  <a href="https://github.com/hull-kr/Claude-Code-Kit/releases/latest/download/CCKitSetup.exe">
    <b>⬇️ Download - CCKitSetup.exe</b>
  </a>
  &nbsp;·&nbsp; Windows 10/11 &nbsp;·&nbsp; Freeware
</p>
<p align="center">
  <sub>If Chrome blocks the <code>.exe</code> download, get <a href="https://github.com/hull-kr/Claude-Code-Kit/releases/latest/download/CCKitSetup.zip">CCKitSetup.zip</a>, unzip it and run the installer.</sub>
</p>
<p align="center">
  <sub>🍎 Looking for the Mac version? <a href="https://github.com/hull-kr/Claude-Code-Kit-Mac">Get it here</a>.</sub>
</p>

> 🆕 **v1.4.5 - VS Code terminal sessions and "Open in VS Code"**: sessions started in a VS Code terminal now get **rename, remote on/off, close, restart and image paste** in place, just like Windows Terminal sessions. Right-click a closed session and choose **Open in VS Code** to open its folder in VS Code and continue in a terminal there. Closing a session also closes its terminal tab, so empty tabs don't pile up. Also fixed: reinstalling Git now reports a failure if the version didn't change (and asks you to close Git Bash first), and the installer no longer shows a pre-release number as the latest Git version. See [VS Code terminal sessions](#vscode).
>
> 🆕 **v1.4.4 - Cleaner English, Chinese and Japanese screens**: folder paths no longer show `₩` instead of `\` (each language now uses its own UI font). Cut-off text in the bottom buttons, column headers, the "Switch to CLI" pill, the notice bar and the session retention box is fixed. The Korean screen is unchanged.
>
> **v1.4.3 - Remote control comes back, and commands to turn on remote or close a session**: reopen a session that you closed with remote control on, and **remote control turns on again**. Recent Claude Code versions often reopen such sessions without it, so CCKit turns it back on. From the app you can also say **"Turn on remote for the my-project session with CCKit"** or **"Close the my-project session with CCKit"** (`CCKit.exe --remote <name>`, `--close <name>`). See [Remote control revival and the remote/close commands](#remote-revive).
>
> **v1.4.2 - Open a new session in Code Mode**: in the **New session** window you can turn on Claude Code's experimental **Code Mode** for that one session. The **Mode** column in the session list shows Normal or Code. See [Open a new session in Code Mode](#code-mode).
>
> **v1.4.1 - Open sessions from the mobile or desktop app, desktop app sessions**: when you are away from your PC, tell any session open in the Claude mobile or desktop app **"Open the my-project session with CCKit"**. The session you closed on the PC opens and shows up in the app's list (`CCKit.exe --open <session name>`). Sessions created in the Claude Code **desktop app** now appear in the list too. See [Open a session by name](#open-by-name) and [Desktop app sessions](#desktop-sessions).
>
> **v1.4.0 - Notices and update alerts**: CCKit news appears **in the panel's Notices page, as a popup and in a notice bar at the bottom**. Major updates are **announced with a popup** when CCKit starts, and one click **installs them in place**. See [Notices](#notice) and [Update alerts](#update-alert).
>
> **Per-session API settings**: choose an **OpenRouter key (models from other companies, such as GPT-5.6 Luna)** or an **Anthropic API key** for each session folder. Sessions are locked to the model you registered, and your PC-wide settings are left alone. With many sessions, the **search box** finds the one you want. [Read more](#session-api)

<p align="center"><img src="docs/images/en/panel.png" width="820" alt="CCKit panel listing Claude Code sessions with state, folder and remote status"></p>
<p align="center"><sub>Illustration of the English interface with sample sessions.</sub></p>

> CCKit is an independent project. It is not made by, affiliated with, or endorsed by Anthropic.
> The app is free to use, but the source code is not published.

---

## 🎛️ From CLI command to panel

What you used to type in the terminal, as panel buttons:

| Claude Code CLI | CCKit panel |
|---|---|
| `claude` (new session) | **＋ New session** button (folder, name, remote option) |
| `claude --resume <id>` | **Open** on a closed session, or **Resume all** |
| `/remote-control` | The session's **Remote** toggle |
| `/bg` (background) | **To bg** button |
| `/rename` | **Double-click the title** |
| `claude agents` | Click **"Sub N"** in the State column (list of subagents) |
| `claude attach <id>` | **Show view** on a background session |
| Typing an image path | **Ctrl+Shift+V** (saves the clipboard image and types its path) |

> ℹ️ **`ccd`** is not a built-in Claude Code command. It is a **shortcut that CCKit adds** (`ccd = claude --dangerously-skip-permissions`). See [The ccd shortcut](#ccd).

---

## 📥 Install

1. Download `CCKitSetup.exe` with the **Download** button above and run it.
2. **⚠️ Windows will warn you: "Windows protected your PC".**
   CCKit is **free software, so the installer is not code-signed** (signing requires a paid certificate).
   Windows shows this warning for any unsigned program. If you are comfortable running it,
   click **More info**, then **Run anyway**.

   <img src="docs/images/en/smartscreen.png" width="720" alt="Windows protected your PC - More info, Run anyway">

3. **Choose prerequisites** - tick the programs you want installed (see below).
4. After installing, double-click the tray icon (or the desktop icon) to open the panel.

The app starts in Korean. To switch to English, open **설정** (Settings) at the left, change **언어 / Language**, then click **저장** (Save). The panel restarts in the new language.

### 🧩 The installer sets up the prerequisites too

**On a brand-new PC, this one installer is all you need.** The setup wizard installs **Node.js, Git, Python and Claude Code** along with CCKit.

- Downloads come **straight from the official sites**: `nodejs.org`, `git-scm.com`, `python.org`
- It always finds and downloads the **latest release**
- Programs go to **standard locations such as `Program Files`**, and **each program's own installer registers its PATH**
- Download **progress** and install progress are shown on screen
- Anything already installed is **listed as "Installed" with its version and left unchecked**. Tick it to reinstall the latest release

<img src="docs/images/en/setup-tasks.png" width="820" alt="Choosing prerequisites in the installer">

> 💡 **Claude Code is installed here too.** You do not need to install it beforehand.
> If Windows Terminal is missing, it is installed automatically.

### When a command is not recognized

If `claude` or `node` is reported as not found, **close the terminal and open a new one.** A program reads PATH only once, when it starts.

If that does not help, click **Register / repair PATH** in **Settings**. It searches the standard locations, winget install locations and per-user install folders, and adds everything it finds to PATH.

<img src="docs/images/en/settings-prereq.png" width="820" alt="Settings - prerequisites">

The Settings screen shows, for each program, **whether it is installed, its version and whether it is the latest**. **Reinstall** replaces it with the latest release at any time.

---

## ✨ Features in detail

### 🖼️ Image paste
Take a screenshot (`Win`+`Shift`+`S`), then press **`Ctrl`+`Shift`+`V`** in the terminal. The clipboard image is saved in the current folder and its path is typed for you.

<img src="docs/images/en/image-paste.png" width="820" alt="Image paste">

### 🗂️ Control panel
- **Tabs:** ★Managed / ●Open / ○Closed / ▦All / ⚙Settings / ?User Guide
- **State colors:** busy (orange), idle (green), closed (gray)
- **Buttons on each session:** Manage (★), Remote, Open, To bg, Close/Delete - select several sessions to act on all of them at once
- **Double-click:** the State column opens the details, the Title column renames the session
- **Type column:** `fg` (open in a terminal window), `● bg` (background), `App` (desktop app) or Closed. Hover to see the full name. For a closed session, hover over the State column to see when it was closed
- The **All** tab shows open and closed sessions together (open or delete closed sessions, **Clean empty** removes sessions with no conversation)

<img src="docs/images/en/all-sessions.png" width="820" alt="All sessions tab">

### 🖱️ Right-click menu
**Right-click** a session row to see everything you can do with that session, grouped together. Only the items that fit its current state appear (for example **Remote off** when remote control is on, **Remove from Managed** for a managed session).

- **Info** - Session details, Copy session ID
- **Navigate** - Show wt (bring the terminal to the front), Open folder, Rename
- **Group** - Assign group, **Per-session API** (apply or remove a profile; the profile in use is checked)
- **Change state** - Restart session (close and reopen at once), Remote on/off, Add to / Remove from Managed, To bg
- **Close/Delete** - kept apart at the bottom

<img src="docs/images/en/context-menu.png" width="820" alt="Session right-click menu">

### ➕ New session
Click **`＋ New session`** at the bottom and pick a folder. Here you also set the session name, **Remote connect** (on by default), Add to Managed (optional) and a **Per-session API profile** (optional). Without a profile, the session uses your PC's current login (Claude subscription or Claude API). The "Do you trust this folder?" prompt for a new folder is answered for you, and the name is set automatically.

<img src="docs/images/en/new-session.png" width="820" alt="New session">

<a id="code-mode"></a>
### ⚡ Open a new session in Code Mode (v1.4.2)
Tick **Code Mode (experimental)** in the **New session** window to open just that session in Code Mode.

<img src="docs/images/en/codemode-new-session.png" width="600" alt="New session - Code Mode">

Normally Claude calls tools one at a time and thinks again after every result. In Code Mode it writes one piece of code that makes several tool calls and runs it in one go. Fewer round trips can mean fewer tokens. A comparison running the same task three times each way is in [this Code Mode experiment post](https://claudecodelab.tistory.com/32) (in Korean).

- Your global `~/.claude/settings.json` is not touched. Other sessions stay in normal mode.
- A session started in Code Mode reopens in Code Mode. CCKit remembers it and applies the same setting.
- CCKit answers "Yes" to the confirmation question that appears the first time.
- Code Mode turns off remote control, Claude in Chrome and computer use, so ticking it also turns off **Remote connect**.
- Requires Claude Code **2.1.323 or later**.

The **Mode** column in the session list shows **Normal** (gray) or **Code** (purple) for each row. The mode can only be chosen when you create a session.

<img src="docs/images/en/codemode-list.png" width="368" alt="Mode column - Normal / Code">

### 🌙 To bg
Sends a running session to the background. Its tab closes, but the session keeps running. A `[MMddHHmm]` timestamp is added in front of its name. Use **Show view** to see it again at any time.

### 📱 Remote control - control this PC from your phone or the web
Turn on a session's **Remote** and CCKit runs `/remote-control`, so you can see and control that session from **claude.ai/code or the Claude mobile app**. A session without a name takes its latest conversation as the title at the moment remote control turns on. It matches the title shown in the app.

**How it goes:**

1. Talk to the session as usual.
2. Turn on **Remote** in the panel.
3. A message confirms that remote control is on.
4. The panel shows **● On**.
5. **Control the session from claude.ai/code (web or app).**

<img src="docs/images/en/remote-1-session.png" width="820" alt="Session conversation"><br>
<img src="docs/images/en/remote-2-off.png" width="820" alt="Panel with remote off"><br>
<img src="docs/images/en/remote-3-on.png" width="820" alt="Turning remote on"><br>
<img src="docs/images/en/remote-4-panel.png" width="820" alt="Panel with remote on"><br>
<img src="docs/images/en/remote-5-web.png" width="820" alt="Controlling the session from claude.ai/code">

<a id="open-by-name"></a>
### 📲 Open sessions from the mobile or desktop app (v1.4.1)

When you work from the Claude mobile or desktop app away from your PC, sessions you closed on the PC are not in the app's list, so you could not continue them. Now you just ask **any session that is open in the app** to open it with CCKit.

```
Open the my-project session with CCKit
```

Claude Code runs the command below on your PC, and CCKit opens the session exactly like the panel's **Open** button. If remote control is on by default in your Claude Code, the session turns on remote control and **appears in the app's list**. Tap it to continue.

```
"%LOCALAPPDATA%\CCKit\CCKit.exe" --open my-project
```

| What you give | How the session is found |
|---|---|
| Session name | The session whose **Name** in the list matches character for character |
| Session ID | The first few characters of the session ID (for example `b0d5caab`) - when several sessions share a name |

The result is shown as a tray notification.

| Situation | What CCKit does |
|---|---|
| Closed session | Opens it on the PC; remote control turns on and it appears in the app's list |
| Session already open | Does not open it again; brings its terminal window to the front |
| Several sessions with the same name | Does not open anything - ask again with the session ID |
| Not found, or a desktop app session | Does not open anything and tells you why |

- CCKit must be **running** on the PC (tray icon).
- Renaming sessions in the panel to something easy to say makes this easier.

<a id="remote-revive"></a>
### 🔁 Remote control revival and the remote/close commands (v1.4.3)

**Remote control revival** - reopen a session that you closed with remote control on, and remote control turns on again.

Recent Claude Code versions often reopen a closed session without reattaching remote control. Even a session that used remote control before opens with it off if it is not on Claude Code's own remote list. CCKit checks the session's conversation history to see **whether remote control was on at the end**. If the session opened with it off, CCKit waits until the session is waiting for input and enters `/remote-control` for you. It usually turns on about 15 seconds after opening.

- If Claude Code reattaches remote control by itself, CCKit does nothing. Once it has been turned on, Claude Code reattaches it by itself from then on.
- If you are typing something in the input box, CCKit does not enter the command and does not erase your text.
- Sessions where you turned remote control off yourself at the end, Code Mode sessions and per-session API sessions are left alone.
- It works the same for sessions opened from the panel, Resume all, restore after reboot, or directly in a terminal. CCKit must be running.
- A remote session you archived or ended in the phone app may also get remote control back if you reopen it on the PC.

**Turn on remote control with a command** - tell any session open in the app "Turn on remote for the my-project session with CCKit", and Claude Code runs this on your PC:

```
"%LOCALAPPDATA%\CCKit\CCKit.exe" --remote my-project
```

| Situation | What CCKit does |
|---|---|
| Session is open | Turns on remote control only |
| Session is closed | Opens it, then turns on remote control |
| Remote control is already on | Leaves it and tells you |
| Text is being typed in the input box | Does not erase it; leaves remote off and tells you |
| Session is working or waiting for an answer to a question | Tells you it could not turn it on |
| Background, Code Mode or per-session API session | Does not turn it on and tells you why |

**Close a session with a command** - "Close the my-project session with CCKit" runs:

```
"%LOCALAPPDATA%\CCKit\CCKit.exe" --close my-project
```

- The session is closed **only when it is idle and nothing is being typed in its input box**. Otherwise it is left open and you are told why.
- Background sessions and desktop app sessions are not closed by this command. Close them from the panel or the app.
- Sessions are found the same way as with `--open` (name or session ID), including what happens when names are shared. The result is shown as a tray notification.

<a id="vscode"></a>
### 🧑‍💻 VS Code terminal sessions (v1.4.5)

Sessions you start with `claude` or `ccd` in a VS Code terminal (including VS Code forks such as Cursor and Windsurf) show up in the list and get the same actions as Windows Terminal sessions, **in place**. CCKit does not open a new window or move the session to Windows Terminal.

<img src="docs/images/en/vscode-1-menu.png" width="820" alt="Right-click menu of a VS Code terminal session">

- **Rename, Remote on/off**: typed straight into the VS Code terminal. The session keeps running as the same process.
- **Close**: ends Claude Code with `/exit` and closes **the terminal tab too**. If something else is running in that tab, the tab is kept.
- **Restart session**: closes it and opens it again in the same VS Code window.
- **Image paste**: press `Ctrl`+`Shift`+`V` over the terminal to save the picture and type its path. Over the editor, VS Code's own paste (for example into Markdown) works as usual.
- **To bg and Show wt (bring terminal to front)** don't apply to VS Code sessions. They are hidden or grayed out in the menu.

<img src="docs/images/en/vscode-4-paste.png" width="820" alt="Image paste in a VS Code terminal">

**Open a closed session in VS Code**: right-click a closed session and choose **Open in VS Code**. CCKit opens the session's folder in VS Code and continues the conversation in a terminal (`claude --resume`). If VS Code restored an empty terminal when it started, CCKit uses that one; otherwise it creates a new terminal. The menu item is hidden when VS Code is not installed.

<img src="docs/images/en/vscode-2-open.png" width="820" alt="Closed session menu - Open in VS Code"><br>
<img src="docs/images/en/vscode-3-session.png" width="820" alt="Session continued in a VS Code terminal">

<a id="desktop-sessions"></a>
### 🖥️ Desktop app sessions (v1.4.1)

Sessions created in the Claude Code **desktop app** also appear in CCKit's session list.

<img src="docs/images/en/desktop-1-row.png" width="820" alt="Desktop app session">

- The **Type** column shows `Desktop app`.
- You can set a **Group** and **Manage (★)** like any other session. These are CCKit labels only and do not affect the desktop app.
- These sessions have no terminal window, so Rename, Remote, To bg and Close are disabled. Do those in the desktop app.
- **Switch to CLI** explains how to move the session to the terminal. **Archive** the session in the desktop app and it becomes **Closed** in CCKit's list. Then click **Open** to continue it in the terminal.
- A session the desktop app started in a temporary folder and later moved is opened in the **real working folder** recorded in its conversation.

> If the same conversation is open in the desktop app and in a terminal at the same time, the two do not stay in sync. That is why the flow is to archive it in the desktop app first and then continue in the terminal.

### 🔹 Subagents
When a session runs Task/Agent, its State column changes to **"● Sub N"**. Hover to see how many are at work. Click it to see a popup with the subagents at work. The badge disappears when they finish.

<img src="docs/images/en/agents.png" width="820" alt="Subagents">

### ★ Managed sessions / Resume all
Add the sessions you use often to **Manage (★ gold star)** and they stay in the Managed tab after they close. One click on **`Resume all`** (tray menu) reopens all of them in their folders, conversations included.

<img src="docs/images/en/managed.png" width="820" alt="Managed sessions">

### 📋 Details · ⚙ Settings · Tray
<img src="docs/images/en/detail.png" width="820" alt="Session details"><br>
<img src="docs/images/en/settings.png" width="820" alt="Settings"><br>
<img src="docs/images/en/tray.png" width="820" alt="Tray menu">

- **Session details** (double-click the State column): view and copy the path and session ID, plus every action for that session
- **Settings:** language (Korean/English/Japanese/Chinese), image paste, terminal window style (tabs or separate windows), restore at login, prevent sleep, keep remote connected while idle
- **Tray menu:** open the panel, resume sessions, install folder, restart, quit

### 🔄 Restore after reboot
Turn this on in Settings and **the sessions that were open before a reboot reopen automatically when you sign in**.

### ⏳ Session retention and the Expired label
By default, Claude Code itself **deletes session conversations (jsonl) older than 30 days.** This is the most common reason for "my managed session lost its conversation". CCKit and antivirus software are not the cause.

- **Session retention period (Claude Code)** in **Settings** changes Claude Code's retention days (`cleanupPeriodDays`) directly. If you want to keep old sessions, raise it to 365 (one year) or more.
- Sessions that were clearly removed because the retention period passed are marked with a red **"Expired"** label (in the Managed, Closed and All tabs). Click it to jump to the retention setting.

<img src="docs/images/en/retention-setting.png" width="820" alt="Session retention setting"><br>
<img src="docs/images/en/expired-tabs.png" width="820" alt="Expired label">

### 🔑 Login check
If you set an API key long ago, forgot about it and then log in with your Claude.ai subscription, Claude Code uses the key first, and the subscription login seems not to work. The **Login Check** tab under **User Guide** in **Settings** shows the cause and lets you clean it up.

- **API key settings:** check, save or clear the key separately in each of the three places: OS environment variable, `env` in `settings.json`, and `apiKeyHelper`. The order of priority (OS environment variable > `env` > `apiKeyHelper` > subscription login) is explained too.
- **Subscription (Claude.ai) login status:** shows whether you are logged in, the account and the plan. **Start subscription login** runs `/login` in a new terminal automatically, and that temporary session is cleaned up when the login finishes.

<img src="docs/images/en/login-check-apikey.png" width="820" alt="API key settings"><br>
<img src="docs/images/en/login-check-subscription.png" width="820" alt="Subscription login status">

<a id="session-api"></a><a id="third-party-api"></a>
### 🌐 Per-session API settings - a different key and model for each session
For each session folder, use an **[OpenRouter](https://openrouter.ai) key** to run models from other companies (for example GPT-5.6 Luna), or an **[Anthropic API key](https://platform.claude.com)** to run Claude models. Reading and editing code, running commands and local skills all work as usual.

- **It applies only to the session folders you choose.** Other folders keep your PC's current login (Claude subscription or Claude API), and PC-wide settings are not touched.
- **Sessions open only with the registered model.** In that folder, `/model` cannot switch to another model. This keeps classroom or shared keys from leaking into expensive models.
- In a git repository, the key is automatically kept out of commits.
- OpenAI and Google keys cannot be used directly (they need a proxy), so only these two providers are supported.

**1) Add an OpenRouter profile** - get a key (`sk-or-v1-...`) at [openrouter.ai](https://openrouter.ai) and add credits. Then open the **Per-session API** tab at the left of the panel, enter a **name, model and API key** under **OpenRouter API key profile**, and click **Add**. In the model box, typing part of a name (for example `luna`) finds it in the list. Choose with `↑` `↓` and confirm with `Enter`.

<img src="docs/images/en/session-api-1-openrouter.png" width="820" alt="Adding an OpenRouter profile - model autocomplete">

**2) Add an Anthropic profile** - enter the key (`sk-ant-...`) from [platform.claude.com](https://platform.claude.com) under **Anthropic API key profile**. Typing part of a name in the model box, such as `son` or `opus`, finds it in the list of Claude models.

<img src="docs/images/en/session-api-2-anthropic.png" width="820" alt="Adding an Anthropic profile - model autocomplete">

**3) Profile list** - both kinds of profiles appear in one list. **Edit** loads a profile into the boxes above so you can change it. Folders that use the profile switch to the new key and model as well. Select a row to see the sessions that use that profile below.

<img src="docs/images/en/session-api-3-list.png" width="820" alt="Profile list and sessions using it">

**4) Apply to a session** - **right-click** a session row and choose a profile under **Per-session API**. The profile in use gets a check mark (✓), and `[profile name]` appears next to the menu name. To undo, choose **None** or click **Remove from selected session** below the tab.

<img src="docs/images/en/session-api-4-menu.png" width="820" alt="Right-click menu - Per-session API">

**5) Restart** - if a session is open in that folder, CCKit asks whether to restart it now. Click **Yes** to close and reopen it. The conversation continues, and the model switches to the new setting.

<img src="docs/images/en/session-api-5-restart.png" width="820" alt="Restart confirmation">

**Use it in a new session right away** - choose a profile under **Per-session API profile** at the bottom of the **＋ New session** window, and the session starts with that key and model. Choosing a profile unticks **Remote connect** automatically, because sessions that use a key cannot use remote control.

<img src="docs/images/en/session-api-6-new-session.png" width="820" alt="New session - choosing a per-session API profile">

**When it is running** - the registered model name appears at the top of the session and in the status line. `API Usage Billing` means the profile is in effect.

<img src="docs/images/en/session-api-7-running.png" width="820" alt="Session running on the Luna model">

**Good to know**
| Feature | Key-based session (OpenRouter, Anthropic) |
|---|---|
| Reading and editing code, running commands, creating local files, local skills | ✅ Works |
| Artifacts, Docs, remote control, claude.ai connectors | ❌ Not available (these need a claude.ai account login) |
- The warning `claude.ai connectors are disabled because ANTHROPIC_API_KEY or another auth source is set…` below the session is **normal**. It means the session is running on the key, and there is nothing to do.
- An Anthropic key is applied without the "Use this API key?" question when the session first opens. CCKit passes the key through `apiKeyHelper`, because answering "No" once makes Claude Code silently fall back to your subscription from then on.
- An Anthropic key itself cannot be limited to certain models. To control cost, **create a separate workspace for the class in the [Claude Console](https://platform.claude.com) and set a spend limit and per-model rate limits** there. The default workspace does not allow a spend limit.
- **OpenAI keys (`sk-proj-...`) cannot be used directly.** OpenAI has no endpoint for what Claude Code calls (`/v1/messages`), so you get a 404. An OpenAI key on the OpenRouter address gives a 401. Use the same OpenAI model through OpenRouter instead.
- Models from other companies are not tuned to Claude Code's tools the way Claude is, and sometimes make mistakes. For example, if a GPT model passes Windows `\` paths incorrectly and fails to create a file, tell it to write paths with `/` (`D:/project/a.docx`).
- The screens are available in Korean, English, Japanese and Chinese.

<a id="session-search"></a>
### 🔍 Session search
With many sessions, type part of a title, folder or group in the **search box** above the list. It filters only within the current tab (Managed/Open/Closed/All) and the selected group. The search text stays when you switch tabs from the left menu. Clear it with the **Clear** button or `Esc`.

<a id="notice"></a>
### 📢 Notices - news popup and notice bar

CCKit news and update announcements are posted on the [CCKit news board at hull.kr](https://hull.kr/cckit_). CCKit fetches and shows them for you. Posts are written in Korean.

**1) Notices page** - the **Notices** menu at the left of the panel. Each post shows its **Type** (Notice or News) and **State** (New or Read). Click a title to open the post in your browser. Unread posts add a count to the menu, such as `Notices (2)`.

<img src="https://raw.githubusercontent.com/hull-kr/Claude-Code-Kit/main/docs/images/en/notice-1-page.png" width="820" alt="Notices page">

**2) News popup** - when there are new posts, a popup tells you as the panel opens.

<img src="https://raw.githubusercontent.com/hull-kr/Claude-Code-Kit/main/docs/images/en/notice-2-popup.png" width="460" alt="News popup">

| Button | What it does |
|---|---|
| **View notices** | Opens the Notices page and the post in your browser; that post is not shown again |
| **Don't show today** | The posts shown now are not shown again, even the next day (only newer posts trigger the popup) |
| **Close** | You will be reminded the next time the panel opens |

**3) Notice bar** - the titles and a preview of posts pinned as "Notice" on the board appear at the very bottom of the panel. With several posts, it scrolls up every few seconds. Click to open the post.

<img src="https://raw.githubusercontent.com/hull-kr/Claude-Code-Kit/main/docs/images/en/notice-3-ticker.png" width="820" alt="Notice bar">

- The **⏸ pause** button next to `Notice` stops the scrolling. After the number of days you set (**3 days** by default), it starts again on its own.
- The **⚙ gear** next to it jumps to the Notices section of Settings, where you can change the number of days.

<img src="https://raw.githubusercontent.com/hull-kr/Claude-Code-Kit/main/docs/images/en/notice-4-settings.png" width="820" alt="Settings - Notices">

> If you are offline or the board cannot be reached, CCKit runs as usual. The Notices page shows the last list it received.

<a id="update-alert"></a>
### 🔔 Update alerts

When an **update with major changes** comes out (a version where the first or middle number goes up, such as 1.3 to 1.4), CCKit shows a popup every time it starts.

<img src="https://raw.githubusercontent.com/hull-kr/Claude-Code-Kit/main/docs/images/en/update-1-popup.png" width="460" alt="Update popup">

| Button | What it does |
|---|---|
| **Update now** | Downloads and installs it right away |
| **Later** | Keeps using the current version (you will be reminded at the next start) |
| **Hide for 24 hours** | No alerts for a day (if an even newer version comes out in that time, you are told right away) |

After **Update now**, the Settings screen shows the download progress, then the install progress.

<img src="https://raw.githubusercontent.com/hull-kr/Claude-Code-Kit/main/docs/images/en/update-2-progress.png" width="820" alt="Update progress">

- During the install, CCKit **keeps running** while it unpacks the new files, and stops **for only a few seconds at the end** before starting again as the new version.
- Small fixes (versions where only the last number goes up, such as 1.4.0 to 1.4.1) show only a tray notification, without a popup. Updating is up to you.
- In the Update section of Settings you can check your version and turn new-version alerts and automatic install on or off.

<a id="ccd"></a>
### ⌨️ The ccd shortcut
```
ccd = claude --dangerously-skip-permissions
```
Type `ccd` in any folder and Claude Code starts **with permission prompts skipped (bypass permissions on)**. Claude Code will then run commands and edit files **without asking first**, so use it only in folders where you accept that risk.

<img src="docs/images/en/ccd-cmd.png" width="820" alt="Typing ccd"><br>
<img src="docs/images/en/ccd-run.png" width="820" alt="Result of running ccd">

Install or remove it with the **Use the ccd command** checkbox under **Session restore** in **Settings**. When ticked, CCKit creates `ccd.cmd` and adds it to PATH automatically. Unticking it removes the command.

<img src="docs/images/en/ccd-setting.png" width="820" alt="Turning ccd on or off in Settings">

---

## 📋 Requirements
- **Windows 10 / 11**
- The **setup wizard installs the following for you.** Nothing to prepare in advance.
  - **Claude Code CLI**, **Node.js**, **Git**, **Python**
  - **Windows Terminal**

## 💬 Feedback
Bug reports and questions are welcome in [Issues](https://github.com/hull-kr/Claude-Code-Kit/issues).

## 📄 License / Credits
- **Made by:** [hull.kr](https://hull.kr) · **Contact:** kimkap10@gmail.com
- **Freeware** - free to download and use. The installer is not code-signed.
- © 2026 hull.kr
