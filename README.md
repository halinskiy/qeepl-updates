<p align="center">
  <img src="docs/images/icon.png" width="112" height="112" alt="Qeepl app icon">
</p>

<h1 align="center">Qeepl</h1>

<p align="center">
  <b>A native macOS terminal app for running multiple Claude Code and Codex agents in parallel on one infinite canvas.</b><br>
  Terminals and task notes on a zoomable map. See which agent is working, done or waiting for you.
</p>

<p align="center">
  <a href="https://github.com/halinskiy/qeepl-updates/releases/latest"><b>Download for Mac</b></a>
</p>

<p align="center">
  <img alt="macOS 14+" src="https://img.shields.io/badge/macOS-14%2B-111111?style=flat-square&logo=apple&logoColor=white">
  <img alt="Apple Silicon" src="https://img.shields.io/badge/Apple%20Silicon-M1%20and%20newer-111111?style=flat-square">
  <img alt="Swift and AppKit" src="https://img.shields.io/badge/Swift-AppKit-F05138?style=flat-square&logo=swift&logoColor=white">
  <a href="https://github.com/halinskiy/qeepl-updates/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/halinskiy/qeepl-updates?style=flat-square&label=release&color=2f6fdb"></a>
</p>

<p align="center">
  <img src="docs/images/canvas.webp" width="860" alt="The Qeepl canvas: Claude Code terminals, a note whose poll waits for an answer, and the question card in the bottom left corner">
</p>

This repository holds the signed builds of Qeepl and the feed its updates come from. The source code is open under GPL-3.0: [github.com/halinskiy/qeepl](https://github.com/halinskiy/qeepl).

## Why Qeepl

When several AI agents work at once, each one lives in its own terminal tab or window, and the hard part stops being the typing. It becomes knowing which agent has finished, which one is stuck on a question, and where its window went. Qeepl puts every terminal and note on one canvas that you pan and zoom like a map. Zoom out and you see all of your agents at once, zoom in and you are back in a normal terminal at full size.

The terminals are real shells in a pty, and zooming never changes their columns and rows, so nothing reflows. They keep running when Qeepl quits, updates or crashes, and the next launch picks them up. Agents can use the canvas too: through the `qeeplctl` command and an MCP server they open terminals, write notes and ask you questions with options that you answer in one click.

## See it work

Claude, docked to a note, plans a change as tasks and works through them. The last task asks you to review the change: you answer from the card in the corner, and Claude commits. Shown at 2× speed.

<p align="center">
  <img src="docs/images/demo.webp" width="860" alt="A Claude Code terminal docked to a note plans a shipping rule as tasks, works through them, asks for a review in a poll, and commits after the answer from the question card">
</p>

## Features

**Canvas**

- Terminals and notes on one infinite canvas. Two fingers pan, a pinch or Command with scroll zooms, and a double tap with two fingers shows every window and then returns to 100%.
- Windows sit in the cells of a grid and can be docked to each other. A docked group moves as one.
- ⌘F finds a window by its title, ⌘\` flies to the next window and ⌘9 shows them all.
- A minimap in the corner shows where you are among your windows. A click on it flies there.
- A window you have not used for a while falls asleep into a still picture. A right click wakes it.
- ⌘Z undoes moving and closing windows, and ⌘⇧T brings back the last closed one.
- Profiles keep separate canvases that you switch between.

**Agents**

- Claude Code and Codex run in real terminals. A chip in the title bar shows when an agent is done or needs you, and a red glow at the edge of the screen (View > Edge Glow) points toward the windows that wait.
- Questions and permission prompts from Claude Code, and polls from your notes, gather in a deck in the bottom left corner. You answer with a click, without looking for the window.
- ⌘N opens a terminal with your presets: Claude, Codex or any command, picked with a number key.
- An optional simple view, turned on in Settings, shows the conversation of Claude Code or Codex as clean text with the tool steps folded, while the input box stays the real terminal.
- Terminals survive Qeepl restarts, updates and crashes. After the Mac itself restarts, Claude Code windows come back with `claude --resume`.

**Notes**

- Notes sit on the canvas next to the terminals. A note is a task list that you and your agents share: the task an agent is working on shows a spinner and a time estimate, and finished tasks go to an archive sorted by date.
- Every task has a field for your answer. Agents ask with polls, and the options sit right in the note, so one click answers.
- Dock a note to a Claude Code terminal and the agent gets your answers from that note as soon as you send them.
- Share a note as a web page that updates itself. Anyone with the link can read it and leave a comment. Sharing runs on your own Cloudflare account and is set up from Settings.

**Agents use the canvas too**

- Every Qeepl terminal has `qeeplctl` in its PATH, and `qeeplctl mcp` is an MCP server that Qeepl registers for Claude Code and Codex.
- Through them agents open terminals and notes, read and type into other terminals, move and dock windows, and add tasks and polls. New windows open without moving your camera or taking your keyboard.
- Qeepl installs a `qeepl` skill for Claude Code, so Claude can explain the app to someone who has just installed it.

**Two Macs and your phone**

- Connect a second Mac in Settings and its terminals and notes appear on your canvas as live windows. What you type in them runs on that Mac, and notes sync both ways. The two Macs pair once: both show the same 6-digit code, and after that they talk over an encrypted link with a key of their own.
- A Telegram bot that you create with `@BotFather` tells you when an agent waits while you are away from your Macs, and lets you answer from the chat.

## How it works

The canvas is one AppKit scroll view, and zoom is the magnification of the whole world. That is why a terminal keeps its columns and rows at any zoom. Window positions are world coordinates, saved per profile in `~/Library/Application Support/Qeepl/` next to the control socket that `qeeplctl` and the MCP server talk to.

Every shell is started by Qeepl, but a copy of its pty goes to `qeeplctl pty-keeper`, a small process of its own. The kernel ends a shell only when the last copy closes, so quitting or updating Qeepl leaves the shells running, and the next launch takes them back with the output they wrote in between.

Claude Code reports whether it is working, done or waiting through hooks that Qeepl adds to its settings. Claude Code and Codex also report it inside the terminal output, which is how this works over ssh as well.

## What leaves your Mac

| | What is sent | When |
| --- | --- | --- |
| Diagnostics | Crash reports, errors, counters and timings, the Mac model, the macOS version and the Mac's name. Never window titles, file paths, clipboard contents or keystrokes | Always, to Qeepl's own telemetry server |
| Updates | A request for the update feed on GitHub Pages and the download from GitHub Releases | When Qeepl looks for a new version |
| Your other Mac | Terminal output, what you type into its windows, notes | Only after you pair the Macs in Settings, directly between them over an encrypted link |
| Shared notes | The text of a shared note, comments and who is viewing it. While sharing is set up, a Mac you are using also tells your Worker once a minute that you are there, so the Telegram bot knows when you are away | Only for notes you share, to your own Cloudflare Worker |
| Telegram | One line notices, and a screenshot of a window when you ask for one | Only if you set up the bot |
| License | Your license key and an install ID | Only when you enter a license key |

Your agents talk to their own providers directly: Qeepl runs them as ordinary programs and does not proxy that traffic.

## Install

Download the latest `Qeepl-<version>.dmg` from **[Releases](https://github.com/halinskiy/qeepl-updates/releases/latest)**, open it and move Qeepl to Applications. The app is signed with a Developer ID and notarized by Apple.

Requirements: macOS 14 or later on an Apple Silicon Mac (M1 and newer). Claude Code and Codex are optional: Qeepl is a terminal app on its own, and any shell or command line tool runs in it.

Qeepl updates itself. A new version installs after a short pause in your typing, and the terminals keep running through the restart.

What changed in each version is in the app, under Help > What's New.

## FAQ

<details>
<summary><b>Which agents does it work with?</b></summary>
<br>
Any command line agent runs in a Qeepl terminal as it would in any other terminal. Claude Code and Codex get more: Qeepl knows whether they are working, done or waiting, and the simple view can show their conversation as clean text. The questions of Claude Code also go to the deck in the corner.
</details>

<details>
<summary><b>What happens to my terminals when Qeepl quits or updates?</b></summary>
<br>
They keep running. <code>qeeplctl pty-keeper</code> holds every shell while Qeepl is closed, and the next launch picks them up with their output. Closing a window is what ends its shell.
</details>

<details>
<summary><b>Can I keep working in other apps under the canvas?</b></summary>
<br>
Yes, with the Empty background in Settings. The canvas is then fully transparent over your desktop: a click on an empty spot goes to the app below it, and Option with a click or a drag moves the canvas instead. With the Blur and Solid backgrounds the canvas keeps every click.
</details>

<details>
<summary><b>Do I need two Macs?</b></summary>
<br>
No. One Mac is the usual case. A second Mac only adds its terminals and notes to your canvas.
</details>

<details>
<summary><b>Is it free?</b></summary>
<br>
While Qeepl is in beta, every feature is open to everyone.
</details>

<details>
<summary><b>Why only Apple Silicon and macOS?</b></summary>
<br>
Qeepl is a native AppKit app built for arm64 and macOS 14 or later. There is no Windows or Linux version.
</details>

## License

Qeepl is free to download while it is in beta. The source code is at [github.com/halinskiy/qeepl](https://github.com/halinskiy/qeepl) (GPL-3.0); this repository holds the builds and the update feed.

Copyright (C) 2026 Kostiantyn Halynskyi. All rights reserved.
