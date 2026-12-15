# ◢◤ CYBERDECK

A hacker-terminal skin for [Claude Code](https://claude.com/claude-code): a live HUD under the prompt,
a boot sequence, a kernel-style ops log, Matrix rain, a smart prompt box and six colour themes.

![CYBERDECK in the Glacier theme](docs/themes/glacier.png)

## Install

At the prompt of a Claude Code terminal session:

```
/plugin install cyberdeck --marketplace sohammeghani88/claude-cyberdeck
```

Answer `y` to add the marketplace, then pick a scope (user scope loads it in every session).

From a shell:

```
claude plugin install cyberdeck --marketplace sohammeghani88/claude-cyberdeck
```

In the desktop app, where `/plugin` does not run: click **+** next to the prompt box, then **Plugins**,
**Add marketplace** with `sohammeghani88/claude-cyberdeck`, then **Add plugin**.

## What you get

- **HUD under the prompt box**: context, CPU and RAM gauges, GPU and VRAM below them, CPU and GPU temperatures, 5-hour and 7-day plan usage with reset
  times, and one-click **model**, **effort** and **theme** switches. A theme pill recolours everything at
  once in the running session: the HUD, the banner, your messages, tool rows, the prompt box marks and
  Claude Code's own colours. The effort switch shows what `/effort` really set, snaps back with the reason
  when a level is refused, and follows each model's own saved level when you switch models.
- **Git radar** beside the branch: `⎇ main ↑2 ✎3 +48 −12` is 2 commits not pushed, 3 changed files,
  and the lines added and removed since the last commit. It reads the local repository only, after
  each edit, each git command and each reply.
- **Boot sequence and banner** at the start of each session.
- **Smart prompt box**: action words, danger words, file names and `code` light up as you type; file
  paths get ✓ or ✗; pasted API keys and passwords are flagged `⚠ secret`; a live character and token
  counter. All of it is drawn only, never sent.
- **Your messages** stand out as a tinted bar; finished tool calls fold into one line (`▸ EXEC npm test ✓`).
- **Edit sizes**: each file edit's row shows the lines it added and removed and a four-cell size meter
  (`▸ PATCH src/auth.ts +12 −3 ▰▰▱▱`), the meter filling a cell past 5, 25 and 100 changed lines.
- **Hacker spinner** ("Decrypting thought vectors ▌") and alerts for test runs, commits and pushes.
- **`/deck ops`**: a side panel logging every tool call, which turns into Matrix rain when idle.

## Commands

| Command | Does |
| --- | --- |
| `/deck` | Turns everything off and on |
| `/deck theme <matrix\|neon\|blood\|amber\|ghost\|glacier>` | Recolours the deck and Claude Code live, and makes it the default |
| `/deck theme <name> here` | Recolours the deck for this session only (Claude Code's colours stay) |
| `/deck ops` | Opens the ops log / Matrix rain panel |
| `/deck boot` | Replays the boot sequence |

## Themes

Six palettes, switched with the theme pills in the HUD or `/deck theme <name>`:

| `matrix` | `neon` |
| --- | --- |
| ![Matrix theme](docs/themes/matrix.png) | ![Neon theme](docs/themes/neon.png) |
| **`blood`** | **`amber`** |
| ![Blood theme](docs/themes/blood.png) | ![Amber theme](docs/themes/amber.png) |
| **`ghost`** | **`glacier`** |
| ![Ghost theme](docs/themes/ghost.png) | ![Glacier theme](docs/themes/glacier.png) |

## Matching Claude Code themes

`themes/` holds a Claude Code colour theme for each palette. Copy them into `~/.claude/themes/` and
restart Claude Code once. From then on a theme switch in the deck also switches Claude Code's theme, and
picking **CYBERDECK …** in `/theme` moves the deck along with it.

## Notes

- Best in fullscreen mode (`/tui fullscreen`): the ops panel docks beside the chat, and new replies
  play a short decrypt animation.
- CPU and RAM come from `/proc`, so they show on Linux only.
- GPU and VRAM come from `nvidia-smi`, so they show for NVIDIA GPUs only. They update every 10 seconds, and a GPU that has gone to sleep is left asleep (`zzz`).
- CPU temperature comes from the `coretemp` or `k10temp` sensor. Temperatures use the same colors in every theme: blue when cool, yellow when warm (CPU from 80°C, GPU from 75°C), and a red block when hot (CPU from 95°C, GPU from 87°C).
