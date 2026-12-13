---
title: "tern"
date: 2026-11-24
summary: "A native Microsoft Teams client for Linux, in GTK 4 and Rust. Works offline, and knows when you're really there."
tags: ["rust", "gtk", "linux"]
url: "https://github.com/rhgrieve/tern/releases"
repo: "https://github.com/rhgrieve/tern"
status: wip
---

Teams in a browser tab can't see the computer it runs on. Work in another window for five minutes and you show as away. It also caches little, so it's slow to open and useless offline.

Tern isn't a wrapped web page. A small background service watches for real keyboard and pointer input, keeps your messages on disk, and stays connected whether a window is open or not. The UI is native GTK 4 and libadwaita all the way down. A browser engine is only used to sign in.

It handles chats, channels, threads, reactions, receipts, notifications, the calendar, and joining meetings and calls with audio. Everything stays readable and searchable offline. It installs as a Flatpak, an AppImage or an archive with a systemd service.

Unofficial and early. It uses the same undocumented services Teams uses, so it can break when they change. Source on [GitHub](https://github.com/rhgrieve/tern).
