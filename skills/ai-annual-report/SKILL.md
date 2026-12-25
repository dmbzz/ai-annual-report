---
name: ai-annual-report
version: 1.0.1
display_name: 年度AI使用报告
display_name_en: AI Annual Report
description_zh: 生成 100% 本地离线单文件交互式 AI 年度/月度算力报告（支持 Antigravity、Codex、WorkBuddy、Claude Code），默认翻页模式、含最耗算力项目深度拆解、无套话俏皮比喻、完整长卷图表，以及仅在分享弹窗开启的隐私脱敏长图 PNG 导出。
description_en: Generate a 100% offline single-file interactive HTML annual/monthly AI coding agent usage report across Antigravity, Codex, WorkBuddy, and Claude Code, with story paging mode, Top Project Deep-Dive, full-scroll charts, and privacy-redacted PNG export in the share modal.
description: >-
  生成 100% 本地离线单文件交互式 AI 年度/月度算力报告（支持 Antigravity、Codex、WorkBuddy、Claude
  Code），默认翻页模式、含最耗算力项目深度拆解、无套话俏皮比喻、完整长卷图表，以及仅在分享弹窗开启的隐私脱敏长图 PNG 导出。当用户要求生成 AI
  年度报告、算力统计、Token 排行或月度/年度复盘时触发。Generate a 100% offline single-file
  interactive HTML annual/monthly AI coding agent usage report across
  Antigravity, Codex, WorkBuddy, and Claude Code.
---

# AI Annual Report (Cross-Platform)

Works identically in **Antigravity**, **Codex**, and **Claude Code** with zero external dependencies (Node.js 18+; Node.js 22.15+/26+ recommended for native `.jsonl.zst` Codex decompression).

> **Design Philosophy — Deterministic Data, Open Creative Freedom**
> Scripts handle **100% accurate math and multi-platform log parsing**. This skill defines *what* content, metrics, and interactive controls every report must deliver, while leaving **visual palette, layout choreography, and animation craft open** so each model can express its best frontend creativity.

## Supported Data Sources (Auto-Detected)

1. **Antigravity**: `~/.gemini/antigravity/brain/<id>/.system_generated/logs/transcript.jsonl` (uses `ConversationService` when `ANTIGRAVITY_LS_ADDRESS` is set; falls back cleanly to filesystem parsing outside Antigravity).
2. **Codex**: `~/.codex/sessions/**/*.jsonl(.zst)`, `~/.codex/archived_sessions/`, and `~/.codex/session_index.jsonl` (handles resumed segments, subagent rollup, and Codex's inclusive `input_tokens` semantics).
3. **WorkBuddy**: `~/.workbuddy/projects/**/*.jsonl` (including nested `subagents/`) and optional `~/.workbuddy/workbuddy.db` metadata via Node native `node:sqlite`, rolling up recurring background automations and deduplicating on `messageId`.
4. **Claude Code**: `~/.claude/projects/**/*.jsonl` (when present).

## Workflow

### Step 1: Collect Verified Multi-Platform Data

```bash
node "<skill-dir>/scripts/collect.mjs" --year 2026 --out "./output/report_data.json"
# Optional: merge related multi-session / cross-platform tasks into unified projects via a local JSON map
# node "<skill-dir>/scripts/collect.mjs" --year 2026 --project-map "./output/project_map.json" --out "./output/report_data.json"
```

### Step 2: Author `insights.json` (Concise, Natural, Zero AI Clichés)

Inspect `output/report_data.json` and write `output/insights.json` with vivid original summaries **and** zero-leak `safe*` replacements for `views.<id>.persona`, `burnRateNotes`, `timelineNotes`, and `tasks.<platform>:<shortId>`.

**Copywriting Rule (Important)**:
- **Never** write stiff/robotic AI fillers inside tips or captions — forbid phrases such as `换算成人话`, `翻译成人话说`, `算力海啸`, `这波血赚`, `发际线保卫战`, `堪称天花板`, `主打一个`, `赋能`.
- Use natural, witty, concise human comparisons (e.g., *Three-Body* books written, iced americanos saved by caching, blink-of-an-eye essay throughput, hours of typing saved, holiday/late-night notes).

### Step 3: Build the 100% Offline Single-File HTML Report

- **Creative Custom Mode**: Build a fresh single-file offline HTML honoring the **Content & Capability Contract** below, with full creative freedom over styling, SVG/Canvas visuals, and animations.
- **Quick-Render Baseline (Optional)**:
  ```bash
  node "<skill-dir>/scripts/render.mjs" \
    --data "./output/report_data.json" \
    --insights "./output/insights.json" \
    --out "./output/ai-annual-report-2026.html"
  ```

## Content & Capability Contract (11 Acts)

0. **Pure Theme Cover (`1 / 11`, ZERO data)**: Title, year badge, short opening line, and **`开启年度回顾 →`** CTA only — no numbers or stats on Page 1.
1. **Headline Numbers & Platform Split**: Report period, platform split bar (when >1 platform), primary Token KPI, independent tasks & model steps, output scale equivalents, and Prompt Cache hit rate + illustrative savings.
2. **Consumption Ranking Top 10**: Toggle between independent tasks and domain categories; default to Top 5 with expandable Top 10 cards showing "what it was actually doing".
3. **Top Project Deep-Dive**: Automatically identifies the #1 highest-consumption project and breaks down **where it consumed the most** — sub-tabs for workstream/module breakdown (or auto main-thread vs subagent / chronological phases), main-thread vs subagent split + top project tools + token composition, and Top 5 peak active days.
4. **Time Trajectory & Peak Day**: Monthly trend chart, interactive activity heatmap with hover tooltip, and Peak Day spotlight card.
5. **Burn-Rate Peaks**: Fastest 1-minute & 5-minute consumption windows in **both** Total (incl. cache) and Net (non-cached) metrics.
6. **24h Circadian Rhythm**: 24-hour distribution chart, weekday strip, golden peak hours, and late-night stat.
7. **AI Models & Cache Economics**: Model usage donut/breakdown (Top 4 + Other), cache/input/output split, and illustrative API savings estimate.
8. **Digital Labor & Resilience**: Tool call counts, largest subagent concurrency, and error/retry summary.
9. **Domain Radar & Migration Timeline**: Top 6 domain radar + chronological monthly theme timeline.
10. **Persona Summary Card & Social Share Magnet**: Annual persona card + enticing Xiaohongshu / Moments share section on the long-scroll view.

## Aesthetic & Anti-Clutter Principles (Restrained Editorial)

- **One Focal Point Per Slide**: Each story slide should highlight **one** primary hero metric or chart rather than stacking multiple competing KPI grids and charts simultaneously.
- **Calm, Low-Fatigue Palette**: Favor matte near-neutral dark or light editorial surfaces with 1–2 restrained accent colors (default baseline uses **`P2-Editorial`**: obsidian-slate `#13191b` / `#1a2023`, warm terracotta `#d77f70`, brushed brass `#bb9558`, monochrome `#ebeeef`/`#13191b` CTAs). **Avoid** rainbow neon gradients, `background-clip: text` gradients, starfields, or ambient glow blobs.
- **Progressive Disclosure**: Default ranking lists to **Top 5** with an expandable toggle for Top 10; use clean sub-tabs (`按项目 / 按领域`, `月度与巅峰日 / 活跃热力图`, `24 小时时钟 / 按星期分布`, `领域六维雷达 / 月度迁徙轴`) so cards stay airy with generous whitespace (`>= 35%`).
- **Tabular Numerals**: Always apply `font-variant-numeric: tabular-nums` to metric numbers and counters.

## Required Interactive Controls
- **Default to Story Paging Mode (`翻页模式`)** on open; reaching the last slide transitions into the **Full Long-Scroll Overview (`长卷页面`)**.
- **Platform Switch** (`全平台` / each detected platform) & **Dual-Metric Switch** (`总吞吐` / `净消耗`).
- **No Privacy Toggles During Normal Viewing**: Never place redaction/blur buttons on the main viewing UI or story slides.
- **Share Modal (`查看我的分享图 / 晒出我的年度账单`)**:
  - Sole place for `启用隐私脱敏模式` (**checked by default**), strong blur, and hide exact dates.
  - Export **only the Full Long-Scroll Report PNG** via offline `<canvas>`, plus a privacy-synced one-click Xiaohongshu caption copy box.
- Output **must** be 100% offline with zero external CDN / font / script URLs.
