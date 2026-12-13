---
title: "flint"
date: 2026-12-13
summary: "A keystroke launcher for niri that also runs throwaway AI agent tasks."
tags: ["rust", "gtk", "ai", "linux"]
repo: "https://github.com/rhgrieve/flint"
status: wip
---

Small computer chores now go through coding agents: what's using port 8080, why is the wifi slow. Each one becomes a full session in the agent's history, buried among real work.

Flint makes them disposable. Press `Mod+Space`, type, hit `Tab`. The agent runs in its own scratch folder, streams its answer into a small card in the corner, asks for approval if it needs to, and disappears when dismissed. If a quick task turns into real work, `Ctrl+T` hands the session to a terminal.

It's also a normal launcher, with fuzzy search over apps, files and settings ranked by how often you pick them. It talks to Claude Code, Codex, opencode or any CLI through the Agent Client Protocol.

Built with Rust, GTK 4 and layer-shell. Source on [GitHub](https://github.com/rhgrieve/flint).
