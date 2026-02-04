# Podcast Hooks

A modular Claude skills pipeline for turning podcast content into viral social media clips. From raw transcripts to optimized, A/B-tested content — no code, no dependencies, just prompts.

## The Pipeline

```
┌─────────────────┐     ┌──────────────┐     ┌─────────────┐
│  viral-script   │     │    clip-     │     │   viral-    │
│  (pre-record)   │     │  transcribe  │     │    copy     │
│                 │     │              │     │             │
│ Write scripts   │     │ Extract top  │     │ Generate    │
│ before you      │ OR  │ moments from │ ──▶ │ A/B hook    │
│ record          │     │ recordings   │     │ variants    │
└─────────────────┘     └──────────────┘     └──────┬──────┘
                                                    │
                                                    ▼
┌─────────────────┐     ┌──────────────┐     ┌─────────────┐
│    optimize-    │     │  performance │     │  distribute │
│    iterate      │◀────│   -analyze   │◀────│             │
│                 │     │              │     │ Schedule &  │
│ Data-driven     │     │ Pull metrics │     │ publish     │
│ improvements    │     │ Compare A/B  │     │ A/B tests   │
└─────────────────┘     └──────────────┘     └─────────────┘
```

## Skills

### 1. viral-script (Pre-Recording)

**Write viral scripts before you hit record.**

```bash
# Install
ln -s /path/to/podcast-hooks/skills/viral-script ~/.claude/skills/viral-script
```

**Usage:** Give it a topic or rough idea, and it generates:
- 5 hook options using proven formulas
- Complete scripts with Hook → Problem → Solution → CTA structure
- Text overlays and delivery notes
- A/B variations for testing

**Input:** Topic, rough notes, or ask it to brainstorm
**Output:** Ready-to-record scripts with timing, overlays, and delivery notes

---

### 2. clip-transcribe (Post-Recording)

**Extract viral-worthy moments from video/audio content.**

```bash
# Install
ln -s /path/to/podcast-hooks/skills/clip-transcribe ~/.claude/skills/clip-transcribe
```

**Usage:** Give it a video file, audio file, or transcript, and it:
- Transcribes content (via faster-whisper if available)
- Scores moments against 7 viral criteria
- Identifies optimal clip boundaries
- Ranks moments by energy score

**Input:** Video/audio file path, or transcript (plain text, SRT, VTT, JSON)
**Output:** `moments.json` with ranked moments, timestamps, and viral angles

---

### 3. viral-copy

**Generate A/B variant social media copy for each moment.**

```bash
# Install
ln -s /path/to/podcast-hooks/skills/viral-copy ~/.claude/skills/viral-copy
```

**Usage:** Feed it `moments.json` from clip-transcribe, and it generates:
- 2-3 variants per moment per platform
- Each variant uses a different hook formula
- Platform-native copy (TikTok, Shorts, Reels, X, LinkedIn)

**Input:** `moments.json` or raw transcript
**Output:** `copy-manifest.json` with variants tagged by hook formula

---

### 4. distribute

**Intelligent A/B scheduling and publishing.**

```bash
# Install
ln -s /path/to/podcast-hooks/skills/distribute ~/.claude/skills/distribute
```

**Usage:** Feed it `copy-manifest.json`, and it:
- Builds optimal posting schedules by platform
- Staggers A/B variants (Variant A first, B 24-48h later)
- Respects platform rate limits
- Tags everything for downstream analytics

**Input:** `copy-manifest.json`, user timezone, connected platforms
**Output:** `publish-log.json` with scheduled posts and experiment IDs

---

### 5. performance-analyze

**Pull metrics and compare A/B variants with statistical rigor.**

```bash
# Install
ln -s /path/to/podcast-hooks/skills/performance-analyze ~/.claude/skills/performance-analyze
```

**Usage:** Feed it `publish-log.json` after posts have run, and it:
- Pulls metrics from platform APIs (YouTube, TikTok, Instagram, X)
- Compares variants with confidence levels
- Detects cross-platform patterns
- Builds a hook formula leaderboard

**Input:** `publish-log.json`, platform API credentials
**Output:** `report.json` with winners, lift %, and actionable insights

---

### 6. optimize-iterate

**Turn performance data into specific improvements.**

```bash
# Install
ln -s /path/to/podcast-hooks/skills/optimize-iterate ~/.claude/skills/optimize-iterate
```

**Usage:** Feed it `report.json` plus your original manifests, and it:
- Identifies optimization opportunities (hook rewrites, clip trims, schedule changes)
- Generates specific, data-backed suggestions
- Predicts expected lift based on observed data
- Builds the next experiment plan

**Input:** `report.json`, `moments.json`, `copy-manifest.json`
**Output:** `optimizations.json` with prioritized suggestions and hypotheses

---

## Quick Start

### Option A: Full pipeline (post-recording)

```bash
# 1. Install all skills
for skill in clip-transcribe viral-copy distribute performance-analyze optimize-iterate; do
  ln -s /path/to/podcast-hooks/skills/$skill ~/.claude/skills/$skill
done

# 2. Start with a transcript or recording
# Paste into Claude Code and let clip-transcribe identify moments
# Each skill outputs a JSON file that feeds the next skill
```

### Option B: Standalone script writing (pre-recording)

```bash
# Install just the script writing skill
ln -s /path/to/podcast-hooks/skills/viral-script ~/.claude/skills/viral-script

# Give Claude a topic and get back a complete script
```

### Option C: Claude Project

1. Create a new project at [claude.ai](https://claude.ai)
2. Copy the contents of any `skill.md` into project instructions
3. Start chatting

## Data Flow

| Skill | Input | Output |
|-------|-------|--------|
| viral-script | Topic/idea | Ready-to-record script |
| clip-transcribe | Video/audio/transcript | `moments.json` |
| viral-copy | `moments.json` | `copy-manifest.json` |
| distribute | `copy-manifest.json` | `publish-log.json` |
| performance-analyze | `publish-log.json` | `report.json` |
| optimize-iterate | `report.json` + manifests | `optimizations.json` |

## Hook Formulas

All skills use these 7 proven formulas:

| Formula | Pattern | Best For |
|---------|---------|----------|
| **Curiosity Gap** | "Nobody is talking about this..." | Surprising insights |
| **Shock** | "Everything you've been told about X is wrong" | Contrarian takes |
| **Problem-Solution** | "Stop doing X. Do this instead." | Tactical shifts |
| **Relatability** | "POV: You just realized..." | Universal feelings |
| **Direct Address** | "This is for the [audience] who..." | Specific identities |
| **Open Loop** | "He said one sentence that changed everything..." | Narrative arcs |
| **Authority** | "[Speaker] built a $X company..." | Credibility plays |

## Supported Platforms

- TikTok
- YouTube Shorts
- Instagram Reels
- YouTube Long-form
- X (Twitter) — single posts and threads
- LinkedIn

## License

GPL-3.0 — see [LICENSE](LICENSE) for details.
