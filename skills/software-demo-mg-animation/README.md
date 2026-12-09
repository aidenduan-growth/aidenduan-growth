# FigureLabs UI Motion-Graphics Animation Skill (v2)

A portable Agent Skill for generating crisp, deterministic `1920×1080`, `60fps`, `24 Mbps` H.264 UI motion-graphics product demo & documentation videos using native macOS Swift (`CoreGraphics`, `CoreText`, `ImageIO`, `AVFoundation`, `WebKit`).

## Requirements
- **macOS** with Xcode Command Line Tools (`swiftc` available in `$PATH` — verify with `swiftc --version`).
- Zero `node`, `python`, or `ffmpeg` dependencies required.

## Installation (Cross-Agent Compatible)

Unzip `software-demo-mg-animation/` into the `skills/` directory of your preferred coding agent:

- **Antigravity (Global)**: `~/.gemini/config/skills/software-demo-mg-animation/`
- **Antigravity (Project / Team Git Repo)**: `<repo>/.agents/skills/software-demo-mg-animation/`
- **Claude Code**: `~/.claude/skills/software-demo-mg-animation/` (or `<repo>/.claude/skills/`)
- **Cursor**: `<repo>/.cursor/skills/software-demo-mg-animation/`
- **Codex**: `~/.codex/skills/software-demo-mg-animation/`

## Contents
- `SKILL.md` — Core workflow, quality gates, and non-negotiable visual & motion standards.
- `scripts/svg2png.swift` — Native `WKWebView` SVG → PNG rasterizer preserving exact `viewBox` proportions.
- `references/swift-renderer-patterns.md` — CoreGraphics/CoreText/AVFoundation playbook (offscreen unified compositing, pre-baking, Bézier cursors, double-ring ripples, layered cutouts, seamless loop math).
- `references/scene-archetypes.md` — 6 proven storyboard blueprints.
- `examples/` — 6 complete production Swift renderers + lightweight sample assets.
