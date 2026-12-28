<p align="center">
  <img src="docs/brand/nudge_logo_512.png" alt="The Nudge logo: a smiling little striped friend that has just been gently pushed" width="140">
</p>

<h1 align="center">Nudge</h1>

<p align="center">
  <b>A conscious productivity tracker for the desktop.</b><br>
  It measures your real focus, not just the clock: you say when you get distracted and why.<br>
  It never guesses and never watches you.
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/github/license/CrisLottz/Nudge?label=license&style=flat-square&color=8C1D33"></a>
  <img alt="status: in design" src="https://img.shields.io/badge/status-in%20design-8C1D33?style=flat-square">
</p>

<p align="center">
  <a href="https://tauri.app"><img alt="Tauri 2" src="https://img.shields.io/badge/Tauri%202-2A2E35?style=for-the-badge&logo=tauri&logoColor=ECE7DC"></a>
  <a href="https://www.rust-lang.org"><img alt="Rust" src="https://img.shields.io/badge/Rust-2A2E35?style=for-the-badge&logo=rust&logoColor=ECE7DC"></a>
  <a href="https://react.dev"><img alt="React" src="https://img.shields.io/badge/React-2A2E35?style=for-the-badge&logo=react&logoColor=ECE7DC"></a>
  <a href="https://www.typescriptlang.org"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-2A2E35?style=for-the-badge&logo=typescript&logoColor=ECE7DC"></a>
  <a href="https://www.sqlite.org"><img alt="SQLite" src="https://img.shields.io/badge/SQLite-2A2E35?style=for-the-badge&logo=sqlite&logoColor=ECE7DC"></a>
</p>

<p align="center">
  <a href="#-the-problem">The problem</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-design-decisions">Design decisions</a> ·
  <a href="#️-roadmap">Roadmap</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

**Nudge** is a tiny, always-on-top desktop app that measures your **real focus**, not just elapsed time. You tell it when you get distracted and why. It never guesses and never watches you.

> **Status:** in design. No release yet. The goal of v1 is a downloadable Windows installer (`.exe`) on the [Releases](https://github.com/CrisLottz/Nudge/releases) page.

---

## 🛑 The Problem

You block out 2 hours for deep work. During those 2 hours you check your phone, open a non-work tab, get up for a snack, or someone stops by to chat. When you look back, the 2-hour session held maybe 25 minutes of real, focused progress.

Most trackers either log the clock (total time) or try to guess whether you were "working" by watching your screen. Neither tells you the truth about your **intent**.

## ✅ The Solution: Conscious Accountability

Nudge runs two timers in parallel:

- **Total:** starts with the session and keeps running no matter what.
- **Distracted:** runs only while you are interrupted. You start it on purpose by pressing **Interrupt Work** (or a global hotkey) and picking a reason, like *Check phone*. You stop it with **Back to Work**.

At the end you get an honest number:

> **Real focus = Total time − Distracted time**

Admitting a distraction is the point. That small, deliberate action is what builds awareness.

### Not a surveillance tool

Nudge is the opposite of employee-monitoring software. It takes no screenshots, does no activity scoring, and needs no account or cloud. Everything is self-reported and stays in a local SQLite file on your machine.

---

## ✨ Features

### v1 (MVP)

- **📂 Projects:** organize sessions by project. Each project shows lifetime *Total*, *Distracted* and *Real* time.
- **⏱️ Session timer:** Play / Pause, **Interrupt Work** with a reason, and End Session.
- **⌨️ Global hotkey:** interrupt and resume without reaching for the mouse.
- **📌 Compact always-on-top mode:** a small strip (~320×110) with the timers and the interrupt button that sits above every window and expands to the full view on demand.
- **📜 Session log:** every session with its totals, plus a breakdown of time per distraction reason, so you can see what really breaks your focus.
- **🏷️ Custom distraction reasons:** defaults are *Check phone* and *Other*. Add, rename or delete your own.
- **💾 Export to JSON:** back up all your data in one file.

### Later

- 🌍 English / Spanish interface
- 💡 "Don't forget" reminders (up to 3, e.g. *Put the phone away*, *Drink water*)
- 🎨 Pixel-art theme
- 📥 Import from JSON
- 🔔 System tray icon

---

## 🛠️ Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Desktop shell | [Tauri 2](https://tauri.app) | Small installers (a few MB, not 100+), plus official plugins for always-on-top windows, global shortcuts, SQLite, tray and auto-update |
| Core logic | **Rust** | The session state machine, event log and persistence live in Rust and are unit-tested |
| UI | React + TypeScript | The view layer only. The pixel-art theme is plain CSS (`image-rendering: pixelated`) |
| Storage | SQLite (local file) | Offline, serverless, a single file per machine |
| Releases | GitHub Actions (`tauri-action`) | Builds the Windows `.exe` / `.msi` and the Linux `.AppImage` / `.deb` on every tagged release |

---

## 🧩 Design Decisions

- **Events, not ticks.** Nudge does not count timer ticks, which drift and freeze when the computer sleeps. It writes each state change (`start`, `pause`, `interrupt`, `resume`, `end`) to SQLite with a timestamp the moment it happens, and computes every duration from those events. A power cut or a crash loses nothing, so there is no need for a periodic autosave.
- **Totals are derived, never stored.** A project's Total, Distracted and Real time are sums over its sessions, and Real is always Total − Distracted. Nothing can drift out of sync.
- **Single user per OS account.** Your operating system already separates users, so Nudge has no profiles or passwords.

## ⚠️ Known Limitations

- **Linux on Wayland (e.g. GNOME):** the compositor decides window stacking and may ignore "always on top" and global shortcuts. It works on Windows and on Linux with X11.
- Nudge only knows what you tell it. If you don't press Interrupt Work, it counts the time as focus. That is by design.

---

## 🗺️ Roadmap

- [ ] Event-based SQLite schema (`projects`, `sessions`, `session_events`, `distraction_types`)
- [ ] Session state machine in Rust, with unit tests
- [ ] Compact always-on-top window and global hotkey
- [ ] Projects list and session log with distraction breakdown
- [ ] Export to JSON
- [ ] CI release: Windows installer (`.exe`) on GitHub Releases
- [ ] Later: i18n (EN/ES), "Don't forget" reminders, pixel-art theme, import, tray icon

## 🧭 More projects

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/CrisLottz/homo-discens"><img src="https://raw.githubusercontent.com/CrisLottz/homo-discens/main/docs/brand/homo-discens_social_preview.jpg" alt="Homo Discens"></a><br>
      <a href="https://github.com/CrisLottz/homo-discens"><b>Homo Discens</b></a><br>
      Answer about twenty questions and see everything you know grow out of a human body.
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/CrisLottz/herdr-tasks"><img src="https://raw.githubusercontent.com/CrisLottz/herdr-tasks/main/docs/brand/herdr-tasks_social_preview.jpg" alt="herdr-tasks"></a><br>
      <a href="https://github.com/CrisLottz/herdr-tasks"><b>herdr-tasks</b></a><br>
      A Herdr plugin: your open Markdown tasks, always on screen and in your order.
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/CrisLottz/vaultscapes"><img src="https://raw.githubusercontent.com/CrisLottz/vaultscapes/main/docs/brand/vaultscapes_social_preview.jpg" alt="Vaultscapes"></a><br>
      <a href="https://github.com/CrisLottz/vaultscapes"><b>Vaultscapes</b></a><br>
      Your Obsidian vault as a galaxy, a brain or a synoptic chart.
    </td>
  </tr>
</table>

## 📄 License

[MIT](LICENSE)

---

*Built by [CrisLottz](https://github.com/CrisLottz) for people who are obsessed with their own productivity and want an honest number.*
