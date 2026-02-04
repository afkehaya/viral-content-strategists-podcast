# PRD: Content Automation Skills Pipeline

## Overview

A suite of 5 Claude Code skills that transform the existing PodPilot video-clipper app into a full content automation pipeline. The skills handle copywriting with A/B variants, intelligent scheduling, cross-platform publishing, performance analytics, and iterative optimization — closing the loop from "upload a video" to "continuously improve content performance."

## Problem Statement

PodPilot currently handles transcription, clip extraction, single-variant copy generation, and basic publishing. But the workflow stops after publishing. There is no:

1. **A/B testing** — only one copy variant per platform per clip
2. **Performance tracking** — no metrics pulled back from platforms after publishing
3. **Optimization loop** — no way to learn what hooks/copy work and iterate
4. **Experiment management** — no framework for testing different strategies systematically
5. **Advanced copywriting** — the existing copy generator uses basic prompts without the proven viral hook formulas from the podcast-hooks skill

The result: users publish once, hope for the best, and manually check each platform for performance. This skill suite automates the entire post-publish cycle.

## Goals

1. **Replace** PodPilot's basic copy generator with research-backed viral hook formulas and multi-variant output
2. **Automate** A/B testing by generating 2-3 copy variants per platform per clip and staggering their distribution
3. **Close the feedback loop** by pulling performance metrics from platform APIs and generating actionable optimization reports
4. **Enable continuous iteration** where the system suggests copy/scheduling improvements, the user approves, and the next round deploys automatically
5. **Maintain modularity** — each skill works standalone via Claude Code AND integrates into PodPilot's Python backend

## Architecture Decision: Pipeline Stages, Not Platform Silos

Each skill owns a **stage of the workflow**, not a platform. Platform-specific logic lives as conditional branches within each skill. Rationale:

- The existing podcast-hooks skill already handles multi-platform output in a single skill — this pattern works
- The reasoning for writing a hook is identical across platforms; only formatting constraints differ
- Separate skills per platform would waste context window tokens and fragment the workflow
- A pipeline architecture matches PodPilot's existing sequential processing model

## The 5-Skill Pipeline

```
Upload Video
     |
     v
[1. clip-transcribe] --> moments.json
     |
     v
[2. viral-copy] --> copy-manifest.json (A/B variants per platform)
     |
     v
[3rd-party editing service] --> edited clips
     |
     v
[3. distribute] --> publish-log.json (staggered A/B schedule)
     |
     v
     ... wait 3-14 days ...
     |
     v
[4. performance-analyze] --> report.json (metrics + A/B comparison)
     |
     v
[5. optimize-iterate] --> optimizations.json (user approves)
     |
     v
     ... loops back to [2] and [3] ...
```

---

## Skill Definitions

### Skill 1: `clip-transcribe`

**Purpose:** Accept video/audio, produce structured transcripts with timestamps, identify clip-worthy moments.

**What it adds over PodPilot's existing transcriber:**
- Moment scoring using the 7 viral-worthiness criteria from podcast-hooks (counterintuitive insight, emotional spike, quotable line, story with stakes, tactical value, controversy potential, identity resonance)
- Energy scoring (0-1) per moment for prioritization
- Structured `moments.json` manifest that downstream skills consume
- Support for both long-form (extract top 10-15 moments) and short-form (treat entire clip as one moment)

**Input:** Video/audio file path OR pre-existing transcript (plain text, SRT/VTT, JSON)

**Output:** `moments.json` manifest with segments, speakers, and ranked moments

**PodPilot integration point:** Extends `agent/transcriber.py` + `agent/analyzer.py` — the transcriber already produces segments with word-level timestamps; the analyzer already identifies clips. This skill merges and enhances both with the podcast-hooks viral criteria.

---

### Skill 2: `viral-copy`

**Purpose:** Generate hooks and platform-native copy with A/B variants for every identified moment.

**What it adds over PodPilot's existing copy generator:**
- 7 proven hook formulas (from podcast-hooks) instead of generic platform prompts
- 2-3 meaningfully different variants per platform per moment (different hook formulas, not word swaps)
- YouTube long-form support (titles, descriptions, tags, chapters, thumbnail text)
- LinkedIn conditional support (business content only)
- X thread support (3-5 tweets) in addition to single posts
- Variant labeling (A, B, C) for downstream A/B testing
- Platform constraint enforcement based on virality research:
  - TikTok: 3-5 specific hashtags, natural language captions, hook under 2 seconds
  - YouTube Shorts: SEO-optimized title under 60 chars, keyword-rich description
  - Reels: 5-10 strategic hashtags, 150-300 char caption
  - YouTube Long: chapters, keyword density, 3-5 tags
  - X: single post (280 chars) + thread version, no hashtags in body
  - LinkedIn: 5-8 short paragraphs, conditional on business relevance

**Input:** `moments.json` from Skill 1 OR raw transcript

**Output:** `copy-manifest.json` with variants per platform per moment

**PodPilot integration point:** Replaces `agent/copy_generator.py` prompts with the enhanced skill prompts. The `PlatformCopy` model needs a `variant_id` field. The `clip_copy` table needs a `variant_id` column and an `experiment_id` column.

---

### Skill 3: `distribute`

**Purpose:** Schedule and publish copy+clip pairs across all platforms with intelligent A/B staggering.

**What it adds over PodPilot's existing scheduler/publisher:**
- A/B staggered deployment: variant A first, variant B 24-48 hours later on the same platform
- Optimal posting time defaults (6-8 AM, 12-2 PM, 6-9 PM in audience timezone) with learning
- Cross-platform staggering (2-4 hours between same-moment posts on different platforms)
- No watermark cross-posting enforcement
- Experiment tracking: each publish event tagged with `experiment_id`, `variant_id`
- Batch scheduling: user approves a full week's schedule at once

**Input:** `copy-manifest.json` from Skill 2 + clip file references + user timezone

**Output:** `publish-log.json` with scheduled/published events

**PodPilot integration point:** Extends `web/services/scheduler.py` and `web/services/publisher.py`. The `scheduled_posts` table needs `variant_id` and `experiment_id` columns. New `experiments` table tracks experiment lifecycle.

---

### Skill 4: `performance-analyze`

**Purpose:** Pull performance metrics from all platforms, compare A/B variants, generate reports.

**What it adds (entirely new capability):**
- Metric collection per post: views, watch time, avg % watched, likes, comments, shares, saves, profile visits
- A/B variant comparison with statistical significance assessment
- Cross-platform pattern detection (which hook formulas win across platforms)
- Experiment duration enforcement:

| Platform | Minimum wait | Ideal wait |
|---|---|---|
| TikTok | 48-72 hours | 5-7 days |
| Instagram Reels | 48-72 hours | 5-7 days |
| YouTube Shorts | 72 hours | 7-14 days |
| YouTube Long | 7 days | 14-21 days |
| X | 24-48 hours | 3-5 days |
| LinkedIn | 48-72 hours | 5-7 days |

- Sample size validation: flags results with < 1,000 impressions as inconclusive
- Trend detection across experiments (which formulas consistently win over time)

**Input:** `publish-log.json` + platform API credentials

**Output:** `report.json` with per-experiment results, winners, and cross-platform patterns

**PodPilot integration point:** New `agent/analytics.py` module. New `post_metrics` table in database. New API routes for triggering analysis and viewing reports. Uses existing platform OAuth tokens from `platform_auth` table.

---

### Skill 5: `optimize-iterate`

**Purpose:** Generate optimization suggestions from performance data, present for user approval, feed approved changes back into the pipeline.

**What it adds (entirely new capability):**
- Hook rewrite suggestions: "Curiosity gap won on TikTok, rewrite Reels variant using same formula"
- Clip timing suggestions: "Watch % drops at 0:32, trim to 30s or add pattern interrupt"
- Platform reallocation: "This moment performed 3x better on Shorts than TikTok, increase Shorts frequency"
- Scheduling adjustments: "7 AM outperformed 12 PM by 2x on TikTok, shift schedule"
- Copy refinements based on comment sentiment analysis
- Batch approval interface: user sees all suggestions, approves/rejects/modifies each
- Approved optimizations generate new variants (fed to Skill 2) and new schedules (fed to Skill 3)

**Iteration cycle:**
```
Week 1: Initial variants posted (A, B)
Week 2: Analyze -> Report -> Suggest optimizations
Week 2-3: User approves -> New variants (C, D) generated -> Posted
Week 3-4: Analyze round 2 -> Report -> Suggest
... continuous improvement ...
```

**Input:** `report.json` from Skill 4 + original `moments.json` + `copy-manifest.json`

**Output:** `optimizations.json` with approved changes + new `copy-manifest.json` variants

**PodPilot integration point:** New `agent/optimizer.py` module. New `optimizations` table. New UI page for approval workflow. New API routes for optimization suggestions and approval.

---

## User Stories

### Core Workflow

1. **As a user**, I upload a video and the system transcribes it, identifies viral moments, generates 2-3 copy variants per platform, and presents them for my review.
2. **As a user**, I approve clips and copy, and the system schedules them across all my connected platforms with intelligent A/B staggering.
3. **As a user**, after the experiment period (3-14 days), I receive a performance report showing which variants won on each platform with statistical confidence levels.
4. **As a user**, I see specific optimization suggestions (rewrite this hook, adjust this schedule, trim this clip) and can approve or modify each one.
5. **As a user**, approved optimizations automatically generate new variants and schedule the next round of posts.

### Edge Cases

6. **As a user**, if I only have one platform connected, the system still runs A/B tests on that single platform.
7. **As a user**, if a variant gets fewer than 1,000 impressions, the report flags it as inconclusive rather than declaring a winner.
8. **As a user**, I can run Skill 2 (viral-copy) standalone by pasting a transcript, without needing the full pipeline.
9. **As a user**, I can skip the A/B testing and just post one variant if I prefer.
10. **As a user**, I can view historical experiment data to see which hook formulas have performed best over time.

---

## Database Schema Extensions (for PodPilot)

### New Tables

```sql
-- Experiments: groups related A/B variant posts
CREATE TABLE experiments (
    id TEXT PRIMARY KEY,
    moment_id TEXT,
    clip_id TEXT REFERENCES clips(id) ON DELETE CASCADE,
    status TEXT DEFAULT 'active',  -- active, analyzing, completed, archived
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    analyzed_at TIMESTAMP,
    completed_at TIMESTAMP
);

-- Post metrics: performance data pulled from platforms
CREATE TABLE post_metrics (
    id TEXT PRIMARY KEY,
    scheduled_post_id TEXT REFERENCES scheduled_posts(id) ON DELETE CASCADE,
    platform TEXT NOT NULL,
    views INTEGER DEFAULT 0,
    watch_time_seconds REAL DEFAULT 0,
    avg_watch_percent REAL DEFAULT 0,
    likes INTEGER DEFAULT 0,
    comments INTEGER DEFAULT 0,
    shares INTEGER DEFAULT 0,
    saves INTEGER DEFAULT 0,
    profile_visits INTEGER DEFAULT 0,
    follower_gain INTEGER DEFAULT 0,
    impressions INTEGER DEFAULT 0,
    fetched_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Optimizations: suggested and approved changes
CREATE TABLE optimizations (
    id TEXT PRIMARY KEY,
    experiment_id TEXT REFERENCES experiments(id) ON DELETE CASCADE,
    type TEXT NOT NULL,  -- hook_rewrite, clip_trim, schedule_adjust, platform_realloc
    platform TEXT,
    moment_id TEXT,
    current_value TEXT,
    suggested_value TEXT,
    rationale TEXT,
    status TEXT DEFAULT 'pending',  -- pending, approved, rejected, applied
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    resolved_at TIMESTAMP
);
```

### Modified Tables

```sql
-- Add to clip_copy
ALTER TABLE clip_copy ADD COLUMN variant_id TEXT DEFAULT 'A';
ALTER TABLE clip_copy ADD COLUMN experiment_id TEXT REFERENCES experiments(id);
ALTER TABLE clip_copy ADD COLUMN hook_formula TEXT;  -- curiosity_gap, shock, etc.

-- Add to scheduled_posts
ALTER TABLE scheduled_posts ADD COLUMN variant_id TEXT DEFAULT 'A';
ALTER TABLE scheduled_posts ADD COLUMN experiment_id TEXT REFERENCES experiments(id);
```

---

## Success Metrics

1. **Copy quality:** User approval rate of generated variants > 70% (vs current single-variant)
2. **A/B lift:** Winning variants outperform losing variants by > 20% on avg watch %
3. **Automation:** Time from upload to scheduled distribution < 5 minutes of user interaction
4. **Optimization accuracy:** Suggested optimizations that users approve > 60%
5. **Iteration velocity:** Full experiment cycle (post -> analyze -> optimize -> repost) completes within 2-3 weeks
