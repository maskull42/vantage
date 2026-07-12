<div align="center">

<img src="docs/logo.png" width="128" alt="Vantage icon">

# Vantage

### Keep an eye on every Claude Code session — right from your menu bar.

<img src="docs/screenshot-popover.png" width="360" alt="Vantage popover: rate limits, context-pressure board, and per-session cost cards">

**Two dots in your menu bar tell you how much Claude Code headroom you have left.
One click shows every live session at a glance — context, cost, subagents, and which
one needs you. 100% local: no network, no telemetry, no account.**

</div>

---

## Why Vantage

Running several Claude Code sessions at once, it's hard to know *which one needs attention* —
which is about to hit a rate limit, which is nearly out of context, which is quietly burning
money, and which is waiting on you. Vantage surfaces all of it natively, at a glance, without
ever leaving your menu bar and without sending a single byte anywhere.

## Features

- **Account rate-limit gauges.** Your **5-hour** and **weekly (all-models)** limits as
  green→yellow→red bars with live reset countdowns — plus two colored dots in the menu bar so you
  can read your headroom without even clicking.
- **Concurrent-session pressure board.** Every live session as a context-fill bar, most-recently-
  active first — so you instantly see which one is about to need a `/compact`.
- **Rich per-session cards.** Model, repo, git branch, token counts, lines changed, and a
  click-to-copy session ID. An **idle-age** badge and an inferred **"awaiting your input?"** badge
  flag the session that needs you.
- **A cost metric you choose.** Pick one per card in Settings:
  **Spend composition** (where the dollars go), **Cache savings** ("you saved $X"),
  **Effective $/Mtoken**, or **Subagent fan-out & delegation share**.
- **Tidy by default.** Sessions idle over 24 h tuck under "Older sessions"; the popover stays
  compact and fast.
- **Private by design.** Zero network calls, zero telemetry, zero third-party SDKs. Vantage only
  ever reads your local `~/.claude` data. **Vantage 1.0.0 is an unsigned, non-notarized preview.**
  A Developer ID-signed, notarized release is planned next.

## Settings

<div align="center">
<img src="docs/screenshot-settings.png" width="340" alt="Vantage Settings: pick the per-card cost metric and toggle the status badges">
</div>

Choose which cost metric each session card shows, toggle the attention badges, and find the
support link — all from a single pane.

## Requirements

- **macOS 15 (Sequoia)** or later
- **Apple Silicon** (M-series)
- [Claude Code](https://claude.com/claude-code)

## Install

1. Download **`Vantage-1.0.0-arm64.dmg`** and its checksum from the
   [Releases](../../releases) page.
2. Open it and drag **Vantage** to your **Applications** folder.
3. On first launch, Control-click **Vantage**, choose **Open**, then choose **Open** again to
   acknowledge Gatekeeper's warning. Two colored dots then appear in your menu bar.

> **Unsigned preview:** v1.0.0 is not Developer ID-signed or notarized by Apple. Download it only
> from this repository's Releases page. A Developer ID-signed, notarized release is planned next.

## How it works

Vantage reads the session data Claude Code already writes under `~/.claude` — entirely on your
machine. A tiny bundled helper can be registered as Claude Code's `statusLine.command` to capture
the live rate-limit + context-window readings the transcript alone doesn't carry. No servers, no
sign-in, ever.

## Support

Vantage is **free**. If it saves you time, you can leave a tip:

### ☕ [ko-fi.com/maskull42](https://ko-fi.com/maskull42)

Appreciated — never required.

---

<div align="center">
<sub>Built for people who run a lot of Claude Code. macOS · SwiftUI · zero network.</sub>
</div>
