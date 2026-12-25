<div align="center">

<img src="static/otter.png" alt="The OtterBridge otter in glasses, on a laptop, pointing at the app windows around it" width="420"/>

# Software - OtterBridge

**Let your AI assistant read and operate the Windows software you already have installed, in the background,
without taking over your mouse or keyboard.**

[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0b7285)](#install--claude-desktop)
[![Protocol](https://img.shields.io/badge/protocol-MCP-8A2BE2)](https://modelcontextprotocol.io)
[![Claude Desktop](https://img.shields.io/badge/Claude%20Desktop-.mcpb%20bundle-D97757)](#install--claude-desktop)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-2ea44f)](#install--claude-code-plugin)

[Install](#install--claude-desktop) ·
[How it works](#how-it-works) ·
[What it can do](#what-your-ai-can-do) ·
[Safety](#safety) ·
[What stays on this PC](#what-runs-and-what-stays-on-this-pc) ·
[Settings](#settings)

Version 0.4.24 · pre-release

</div>

The ERP client. The MES terminal. The quality database nobody dares to replace. Most of the software a business runs
on has no API, so people carry data between programs by hand. This MCP server lets Claude use those programs the
way a person does, through their own screens, in a window behind yours, while you keep working.

## How it works

You point Claude at a window of an app you use, or let it start the app. It reads the app through Windows UI
Automation, the description of every button, field and table that screen readers use, and acts on it with window
messages sent straight to the app's own controls. No integration project, and nothing is installed in the app.

```mermaid
flowchart LR
    A["Claude Desktop<br/>(or Claude Code)"] -- "MCP" --> B["otterbridge-software-mcp.exe<br/>(on your PC: your rules,<br/>the approval prompt, the log)"]
    B -- "UI Automation,<br/>window messages" --> C["The app's window<br/>(behind your own)"]
```

**In the background.** Your mouse does not move, your keyboard is not used and the app is not brought to the
front: you keep working in other windows while Claude works in this one. If the app pulls a form or dialog to the
front, your window gets the foreground back within a moment.

## Install — Claude Desktop

You need **Windows 10 or 11 (x64)** and **Claude Desktop**. Nothing else: no Python, no runtime, no internet access.

1. Download **[`otterbridge-software-mcp.mcpb`](https://github.com/wen-da-ng/otterbridge-software-mcp/releases/latest/download/otterbridge-software-mcp.mcpb)**
   from the [latest release](https://github.com/wen-da-ng/otterbridge-software-mcp/releases/latest).
2. Claude Desktop: **Settings → Extensions → Advanced settings → Install Extension…**, pick the file, confirm. It
   appears as **Software - OtterBridge**.
3. Optional settings during install: an app to start, app rules, approval mode (see [Settings](#settings)).

Double-clicking the file also works when Claude Desktop has claimed the `.mcpb` file type, which does not always
happen on Windows: if nothing happens, use the menu.

The server is one self-contained program (`server/otterbridge-software-mcp/otterbridge-software-mcp.exe`). It is
not code-signed yet, so some antivirus products may look at it more closely the first time it runs.

## Install — Claude Code plugin

In Claude Code:

```
/plugin marketplace add wen-da-ng/otterbridge-software-mcp
/plugin install otterbridge-software-mcp@otterbridge-software
```

The plugin runs the same compiled server from this repo; settings come from environment variables
(`OTTERBRIDGE_SOFTWARE_*`, see [Settings](#settings)).

## What your AI can do

<p align="center"><img src="static/otter-poses.png" alt="The otter typing, carrying a card, investigating, timing, saying stop, cheering, in a hard hat, and thinking" width="760"/></p>

| | |
|---|---|
| **Choose a window** | `list_windows`, `get_user_window` (the window you are looking at, read only), `pick_window` (you click the window), `launch_app`, `app_windows`, `attach_window`, `attach_process` (a process, also one with no window) |
| **Read** | `snapshot`, `find`, `read_elements`, `read_text` (also text an app draws itself, by Windows' text recognition), `read_form`, `read_table` (whole grids, as tables), `inspect`, `screenshot` (even of a covered window), `save_screenshot` |
| **Act** | `click`, `set_value`, `fill_form`, `select_option`, `check`, `invoke_menu` (also right-click menus), `handle_dialog`, `send_keys` (shortcuts too), `scroll`, `hover`, `drag`, `choose_file` (Open / Save As), `wait_for`, `wait_for_file` |
| **In one call** | `run_script` (known steps, with placeholders), `run_code` (a short program over many records, in a sandbox), `record_flow` + `run_flow` (you do a task once; Claude replays it with new values) |
| **Find out why** | `app_info`, `app_health`, `read_network`, `read_app_output` (debug output, crash records, log files), `read_ui_events` (what the app announced: windows, notifications, values, focus), `meeting_notes` and `meetings` (notes from Windows Live Captions, after your OK), `listen` (the app's sound, with the helpers it started: never another program or the microphone; asks you first, and a banner with a red microphone shows while it records), `perf_record`, `perf_audit`, `a11y_audit`, `debug_bundle`, `throttle`; with admin rights (a prompt you approve) `record_activity` |
| **Apps built on web technology** | `web_read`, `web_click`, `web_fill`, `web_network`, `web_console` … for Electron / WebView2 apps started with DevTools |
| **Show you** | `overlay`: highlights, notes with steps, arrows, labels, panels with text, tables or progress, a spotlight, pictures, a zoom on small text, drawn on top of the app to answer "where is it and what does it do" or walk you through something; it changes nothing in the app |
| **You show Claude** | `read_marks`, `ask_user_to_mark`: what you marked on the window for Claude (an element, an area, a circle, each with your note, or a no-go zone it may not act in) |
| **This server itself** | `open_settings` (the settings window, for you to change), `token_usage` (what its results cost in tokens, and how to spend less) |

While Claude works, you see where: soft ribbons of light round the window it works in (a colour per app), a small
tab saying what Claude is doing, and an aurora cursor that glides to what it clicks or types into. Your own mouse
never moves, and nothing takes the focus. Prompts and overlays follow Windows' light or dark mode.

It works both ways: click the Claude tab to point things out to Claude. Click an element, draw a box or a circle,
and type a note ("use this one, not Save", "why is this total wrong?"); Claude sees it in its next step. Draw a
no-go zone over anything Claude must not touch, and every action there is refused until you remove it.

Every element can be named by a durable target (`#txtOrderNo`, `Button:"Search"`), so steps saved today still work
tomorrow, and every action says what changed (a dialog that opened and what it says, text that appeared).

A few things people use it for: the status of forty orders as one table instead of an hour of lookups; the shift
handover drafted from three screens; a weekly export recorded once and replayed with new dates; a slow program
timed and its health packed into one folder for the vendor.

## Safety

It acts with your rights in your apps, so it is powerful enough to need rules. These are on by default:

- **Claude acts only in apps you hand over**: one you clicked when it asked (`pick_window`) or one it started for
  you. Any window can be read; nothing else is changed.
- **Approval for risky actions.** Before a click or key that would save, delete, post, submit, approve, print or
  run something, or OK on "Delete this record?", a prompt on your screen asks you (Don't allow / Allow; no
  answer is Don't allow; only your own mouse can Allow). It is
  outside the chat, so Claude cannot answer it for itself. Decline, and Claude stops. `launch_app` asks before
  starting any program but the one you set up (showing the whole command line; Full Auto does not ask), and never
  starts a shell, script host or script.
- **Apps that run as administrator.** Windows keeps a program without admin rights out of such an app's
  windows, and this server never runs as administrator. So for such an app Windows asks you once per session,
  in its own prompt (UAC), to allow OtterBridge's admin helper. It then runs a worker that reads and
  drives only the apps that run as administrator that Claude works in, with the same approval prompts and rules;
  it writes no files (pictures are saved by the server), and a `run_code` program for such an app runs in it,
  still in its sandbox. It never types into Windows' own tools, shells or consoles running as administrator,
  even if you hand one over, and in such an app saving a file always asks you (never into Windows, program or
  startup folders). Decline, and Claude stops. Claude asks you every time before it *starts* an app as
  administrator, even in Full Auto, and never starts Windows' own programs (regedit, diskpart ...) that way. If
  you cannot approve admin prompts, it can offer to start the app without admin rights instead (it asks first;
  some apps then cannot save their settings).
- **Your rules.** App rules (`block` / `read` / `ask` per program), tools to leave out, and an optional policy file
  are yours to set; no tool can change them.
- **Real mouse and keyboard are off**; only you can switch them on. It never types a password.
- **Secrets stay hidden.** Password and token values in a web app's requests, addresses and console are hidden from
  what Claude reads, the audit log keeps only which tool, element and site (never typed text, file paths or launch
  arguments), and only a press and release of your own mouse on Allow counts, even while an admin window is in front.
- **Stricter safety, when you want it.** Sixteen switches in the settings (listed under [Settings](#settings)) each
  turn on one tighter rule: read-only with no clicks at all, less strict settings from files confirmed on screen,
  hand-over of the app itself only, keys checked one by one, Claude kept out of password fields, network paths asked
  about even in Full Auto, and more. All off by default, so Full Auto runs without interruptions.

The risky-action check works from the names of buttons, so it cannot know every app's own words for "commit": add
them in the policy file, or set the app to `ask`. Whatever Claude reads on screen becomes part of your Claude
conversation, like text you paste in. Read [docs/SAFE_USE_GUIDE.md](docs/SAFE_USE_GUIDE.md) before pointing it at a
live business app.

## What runs and what stays on this PC

- Nothing is sent anywhere by the server. It makes no network connection of its own (the `web_` tools talk only to
  an app's DevTools port on 127.0.0.1), except that `read_network` looks up the host names of an app's
  connections (`resolve=False` skips that).
- From the first call it receives the timing of your mouse-button and key presses (Raw Input) and Windows'
  foreground changes, only to tell a window you brought forward from one a program pulled forward. Nothing of it
  is stored, except while you record a task with `record_flow`, when your clicks and keys in that app become its
  steps.
- From the first app it attaches to, it listens for debug output and keeps only the lines of apps it drives
  (setting *Listen for debug output only when asked*: from the first time Claude reads it).
- `%LOCALAPPDATA%\OtterBridge\software-mcp`: an audit log of actions (never what was typed), the size of each tool result for `token_usage` (never its content), that debug log, and
  notes the running servers share about which apps they drive; in `recordings`, what `listen` recorded (WAV files
  with their waveform pictures, the newest 20, each up to about 58 MB; in a call app they hold what the other
  people say too). `listen` records only while a banner with a red microphone shows, an app you did not hand
  over asks you every time, even in Full Auto, and Windows records an app with the programs it started: only an
  app whose started programs are its own helpers can be listened to, never the microphone.
- To draw its labels, overlay cards and the marking layer as glass, it takes a picture of the attached app's own
  window (as `screenshot` does) while they show, kept in memory only; nothing else on screen is read. A click on
  an overlay's card stops there, so a card can never pose as a button of the app below it. `%APPDATA%\OtterBridge\software-mcp\flows`: recorded
  flows, with the values you typed as defaults (never passwords).
- Apps it starts keep running after the session. The admin helper, only after your UAC prompt, runs Windows'
  `logman` (tracing) and `netsh` (a firewall rule), starts apps that ask for admin rights, and runs a worker
  for an app that runs as administrator (that app's windows only); it removes what it made when the session
  ends.

## Settings

In Claude Desktop they are the extension's settings. In Claude Code (or anywhere), ask Claude to open the settings:
the settings window (`open_settings`) has them all, and you change them there yourself. Claude Desktop's own
settings win over the window's.

| Setting | Default | What it does |
|---|---|---|
| App to launch, Launch arguments | none | What `launch_app` starts when given no path (it starts without asking, unless it asks for admin rights: then you are asked every time). |
| Act only in apps I hand over | on | Off: Claude may act in any window it attaches to. |
| App rules | none | Per program: `block`, `read` or `ask` (every action needs your OK). E.g. `excel.exe=read; *=ask`. |
| Tools offered | all | `core`: the 27 everyday tools for reading and acting in an app, about half the tokens with each message. |
| Tools to leave out | none | Tool names Claude is not offered at all. |
| Approval for risky actions | ask | `ask`, `auto` (Full Auto, no prompts) or `deny` (read-only). |
| Give focus back to me | on | Hand the foreground back when the app pulls a window to the front. |
| Allow real mouse and keyboard | off | On: Claude may use your real mouse and keyboard when nothing else works. |
| Allow running JavaScript in apps | off | For Electron / WebView2 apps' pages; every run still asks you. |
| Show where Claude works | all | `all`: the wave round the window and the cursor; `border`: the wave only; `off`: nothing. |
| Read-only means no clicks at all | off | On: Read-only refuses every click, key and choice, and sizing a window or capping its CPU. Off: it refuses only what would ask you. |
| Confirm less strict settings from files | off | On: a setting from the settings file or the policy file that loosens safety (Full Auto, any app, an app rule allow ...) waits for your yes on screen, once per session. Other programs can write those files. |
| Hand over only the app itself | off | On: handing over an app covers its own programs only, not others it starts, and recording covers only them; pick_window counts only a window your own click (on it, the taskbar, Start or search) or Alt+Tab, Win+Tab or Win+number brought forward, and never the app Claude runs in; a copy of an app that was already running is not handed over by launch_app. |
| Check keys one by one | off | On: a key that moves the focus or presses something (Tab, Enter, Space, an Alt shortcut) must come last in its call; no Tab or line break inside typed text; no typing into an open menu, on a button or with no field focused. |
| Keep Claude out of password fields | off | On: Claude never types into a password field, and never reads or searches one. |
| Change values only on purpose | off | On: the mouse wheel is never turned over a combo box, spinner or slider, and set_value never targets a button, tab or slider. |
| Open and Save As dialogs: choose_file only | off | On: while Windows' Open or Save As dialog is open, Claude fills it only with choose_file (which asks before an app is given a file or one is replaced, but not in Full Auto); Cancel still works. An app's own file dialog asks before choose_file fills it (not in Full Auto). |
| Ask before network paths, even in Full Auto | off | On: a path on another computer asks every time, and pictures and bundles are never saved there. The server's own folder, settings and policy file must be on this PC, flows move there from a roaming profile on a server, and the files it saves (notes, flows, recordings) are never written through a link. |
| Ask before reading another app's clipboard | off | On: the clipboard is read or pasted without asking only when an app you handed over put it there. Anything else on it asks, even in Full Auto. |
| Look for log files only in the app's own folders | off | On: read_app_output looks only in the app's install folder and data folders named exactly like it. Another file that is not a log (it may be the app's settings) asks you first, even in Full Auto. |
| Stricter app starting | off | On: developer tools and shells it knows by name are not started unless you set them up; your own app with other arguments asks (not in Full Auto); an app with the rule ask or read asks before it starts, even in Full Auto. |
| Stricter web pages | off | On: web_navigate refuses script addresses and asks before another site, a file or an address that says it deletes or posts (not in Full Auto); web_fill fills only text fields, lists and editable text; web_evaluate refuses code too long to show whole in its prompt. |
| Tell other Claude sessions less | off | On: other Claude sessions in the same window are not told the addresses, file paths or window titles of what this one did. |
| Ask before listening to an app, even in Full Auto | off | On: listen asks every time before it records an app's sound, also for an app you handed over, even in Full Auto. (An app you did not hand over always asks.) |
| Listen for debug output only when asked | off | On: the debug-output listener starts the first time Claude reads debug output (read_app_output or debug_bundle), not when it first attaches to an app, so other debug viewers on this PC (such as DebugView) are left alone until then; lines from before that are not heard. |
| Ask before replacing or deleting a saved flow | off | On: replacing or deleting a saved flow asks first (not in Full Auto), and a recording never takes the name of a saved flow. |

A policy file (`%LOCALAPPDATA%\OtterBridge\software-mcp\policy.json`) adds named apps to start, extra words that need
approval, and elements never to click.

## What's in this repo

```
manifest.json, icon.png        the extension manifest and its icon
server/otterbridge-software-mcp/   the compiled server: one exe and the libraries it was built with
static/                        the icon and the otter
docs/SAFE_USE_GUIDE.md         how to start with a live app
.claude-plugin/, .mcp.json     the Claude Code plugin
LICENSE, NOTICE                The OtterBridge licence (free to use), and the third-party packages compiled in
```

The `.mcpb` for Claude Desktop is on the [Releases](https://github.com/wen-da-ng/otterbridge-software-mcp/releases)
page. Built artifacts only; issues and questions are welcome
[here](https://github.com/wen-da-ng/otterbridge-software-mcp/issues).

---

<div align="center">

_Part of [OtterBridge](https://otterbridge.studio): bridges from Claude to the tools you already use._

</div>
