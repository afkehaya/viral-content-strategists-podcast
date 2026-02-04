# Technical Specification: Content Automation Skills Pipeline

## 1. Architecture Overview

### Skill Structure

Each skill is a standalone Claude Code skill (a `skill.md` markdown file) that can be:
1. **Used standalone** — installed to `~/.claude/skills/` and invoked via Claude Code
2. **Integrated into PodPilot** — the skill's prompts and logic extracted into Python modules within the `agent/` directory

```
podcast-hooks/
├── skills/
│   ├── clip-transcribe/
│   │   └── skill.md
│   ├── viral-copy/
│   │   └── skill.md
│   ├── distribute/
│   │   └── skill.md
│   ├── performance-analyze/
│   │   └── skill.md
│   └── optimize-iterate/
│       └── skill.md
├── docs/
│   ├── PRD.md
│   └── TECHNICAL.md
├── README.md
├── LICENSE
└── CLAUDE.md
```

The original `skill.md` at the repo root is superseded by `skills/viral-copy/skill.md`, which is the extended version.

### Data Flow Contracts

Skills communicate via JSON manifests. Each skill reads from the previous skill's output and writes its own manifest. This enables:
- Pipeline orchestration (run skills sequentially)
- Independent invocation (pass data manually)
- Debugging (inspect any manifest)

```
moments.json ──> copy-manifest.json ──> publish-log.json ──> report.json ──> optimizations.json
     ^                                                                              │
     └──────────────────────── loops back via new variants ─────────────────────────┘
```

---

## 2. Skill Specifications

### 2.1 clip-transcribe

**Skill type:** Prompt-based with tool access (Bash for ffmpeg/whisper, Python for processing)

**Role prompt core:**
```
You are an expert content analyst who identifies viral-worthy moments in video
and audio content. You combine technical transcription with editorial instinct —
you know what stops the scroll, what gets shared, and what makes someone
save a clip.
```

**Workflow:**

1. Accept input: video file path, audio file path, or pre-existing transcript
2. If video/audio: run transcription via faster-whisper (word-level timestamps, VAD filtering)
3. If multi-speaker: run diarization via pyannote (speaker labels)
4. Analyze transcript for viral moments using 7 criteria:
   - Counterintuitive insight
   - Emotional spike
   - Quotable line
   - Story with stakes
   - Tactical value
   - Controversy potential
   - Identity resonance
5. Score each moment (energy_score 0-1) and rank
6. Output `moments.json`

**Output schema: `moments.json`**

```json
{
  "source": {
    "type": "long_form | short_form",
    "file_path": "/path/to/video.mp4",
    "duration_seconds": 3600,
    "transcription_model": "large-v3"
  },
  "speakers": [
    { "id": "SPEAKER_00", "label": "Host" },
    { "id": "SPEAKER_01", "label": "Guest: Jane Doe" }
  ],
  "segments": [
    {
      "start": 0.0,
      "end": 5.2,
      "text": "Welcome to the show...",
      "speaker": "SPEAKER_00",
      "words": [
        { "word": "Welcome", "start": 0.0, "end": 0.4, "confidence": 0.97 }
      ]
    }
  ],
  "moments": [
    {
      "id": "m1",
      "rank": 1,
      "start": 854.2,
      "end": 900.8,
      "duration_seconds": 46.6,
      "speaker": "SPEAKER_01",
      "transcript": "The exact transcript text of this moment...",
      "key_quote": "The single most quotable line from this moment",
      "viral_criteria": ["counterintuitive", "quotable", "tactical"],
      "viral_angle": "Challenges the common belief that X leads to Y",
      "energy_score": 0.87,
      "suggested_platforms": ["tiktok", "youtube_shorts", "reels", "x"]
    }
  ]
}
```

**PodPilot integration:**
- Extends `agent/analyzer.py` — replace `CLIP_PROMPT` with the enhanced 7-criteria analysis
- Adds `energy_score` to the `Clip` Pydantic model in `agent/__init__.py`
- Adds `viral_criteria` and `viral_angle` fields to `Clip`
- The `clips` table already stores `transcript`; add `viral_criteria TEXT` (JSON array) and `energy_score REAL`

---

### 2.2 viral-copy

**Skill type:** Pure prompt-based (no tool access needed)

**Role prompt core:**
```
You are a viral content strategist who specializes in turning video moments into
high-performing social media posts. You think like a creator with millions of
followers. You prioritize authenticity and raw energy over polish. For each moment,
you generate multiple meaningfully different variants using proven hook formulas.
```

**Workflow:**

1. Accept input: `moments.json` manifest OR raw transcript
2. For each moment, generate 2-3 variants per platform
3. Each variant uses a DIFFERENT hook formula (not just word swaps)
4. Apply platform-specific constraints
5. Label variants (A, B, C) for A/B testing
6. Output `copy-manifest.json`

**Hook formulas (7 proven formulas from podcast-hooks):**

| ID | Formula | Pattern |
|---|---|---|
| `curiosity_gap` | Curiosity Gap | "Nobody is talking about this..." |
| `shock` | Shock / Contrarian | "Everything you've been told about X is wrong" |
| `problem_solution` | Problem-Solution | "Stop doing X. Do this instead." |
| `relatability` | Relatability / POV | "POV: You just realized..." |
| `direct_address` | Direct Address | "This is for the [audience] who..." |
| `open_loop` | Open Loop | "He said one sentence that changed everything..." |
| `authority` | Authority | "[Speaker] built a $X company..." |

**Platform specifications:**

| Platform | Key Constraints |
|---|---|
| TikTok | Hook under 2s, caption 150-300 chars, 3-5 specific hashtags, casual tone, text overlay 5-8 words |
| YouTube Shorts | Title under 60 chars (SEO-optimized), description 2-3 sentences with keywords, hook script 3s |
| Instagram Reels | Caption 150-300 chars, 5-10 hashtags (mix broad + niche), story-driven, CTA at end |
| YouTube Long | Title under 100 chars, description with chapters/keywords, 5-10 tags, thumbnail text suggestion |
| X (single) | Under 280 chars total, punchy, no hashtags in body, open loop ending |
| X (thread) | 3-5 tweets: hook -> insight -> takeaway -> CTA |
| LinkedIn | Conditional (business content only), 5-8 short paragraphs, up to 3 hashtags at end |

**Output schema: `copy-manifest.json`**

```json
{
  "source_moments": "moments.json",
  "generated_at": "2026-02-04T12:00:00Z",
  "moments": [
    {
      "moment_id": "m1",
      "key_quote": "The single most quotable line",
      "viral_angle": "Challenges the common belief that X leads to Y",
      "platforms": {
        "tiktok": {
          "variants": [
            {
              "variant_id": "A",
              "hook_formula": "curiosity_gap",
              "hook_script": "Nobody is talking about why X actually causes Y...",
              "text_overlay": "THE X MYTH DEBUNKED",
              "caption": "This changes everything about how we think about X. Your whole approach has been backwards. #topic #niche #viral",
              "hashtags": ["#topic", "#niche", "#viral"],
              "suggested_clip_range": { "start": "00:14:14", "end": "00:15:01" }
            },
            {
              "variant_id": "B",
              "hook_formula": "problem_solution",
              "hook_script": "Stop doing X this way. Here's what actually works...",
              "text_overlay": "STOP DOING THIS",
              "caption": "I spent 10 years doing X wrong. This one shift changed everything. #topic #growth #mindset",
              "hashtags": ["#topic", "#growth", "#mindset"],
              "suggested_clip_range": { "start": "00:14:14", "end": "00:15:01" }
            }
          ]
        },
        "youtube_shorts": {
          "variants": [
            {
              "variant_id": "A",
              "hook_formula": "curiosity_gap",
              "title": "Why Everything You Know About X Is Wrong",
              "description": "Expert breaks down the counterintuitive truth about X that most people miss. This insight from [Speaker] will change how you approach Y.",
              "hook_script": "Nobody is talking about this...",
              "suggested_clip_range": { "start": "00:14:14", "end": "00:15:01" }
            }
          ]
        },
        "reels": { "variants": [] },
        "x_single": { "variants": [] },
        "x_thread": { "variants": [] },
        "youtube_long": { "variants": [] },
        "linkedin": { "variants": [] }
      }
    }
  ]
}
```

**Quality rules (extended from podcast-hooks):**
1. Never fabricate quotes — use only transcript language
2. Deliver on the hook's promise — no bait-and-switch
3. Raw > polished — conversational, punchy, direct
4. No generic content — specific to the actual transcript
5. Respect the speaker's intent
6. Platform-native tone per platform
7. Prioritize shareability
8. **NEW:** Each variant must use a DIFFERENT hook formula
9. **NEW:** Variants must be meaningfully different (different angles, not synonym swaps)
10. **NEW:** Include hook_formula ID for A/B tracking

**PodPilot integration:**
- Replaces prompts in `agent/copy_generator.py` with the skill's enhanced prompts
- Extends `PlatformCopy` model to include `variant_id`, `hook_formula`
- Adds `variant_id` and `experiment_id` to `clip_copy` table
- Generates multiple rows per clip per platform (one per variant)

---

### 2.3 distribute

**Skill type:** Prompt-based with tool access (Bash for API calls, Python for scheduling logic)

**Role prompt core:**
```
You are a social media distribution strategist who maximizes content reach through
intelligent scheduling and A/B test design. You understand platform algorithms,
optimal posting times, and how to structure experiments that produce statistically
meaningful results.
```

**Workflow:**

1. Accept input: `copy-manifest.json` + clip file references + user timezone + connected platforms
2. Generate distribution schedule:
   - Default optimal times: 6-8 AM, 12-2 PM, 6-9 PM (audience timezone)
   - If historical data exists: use learned optimal times from Skill 4's reports
3. Apply A/B staggering rules:
   - Variant A posts first
   - Variant B posts 24-48 hours later on the same platform
   - Same moment staggered 2-4 hours between platforms
4. Validate constraints:
   - No watermark cross-posting
   - Respect platform rate limits
   - Each post tagged with experiment_id and variant_id
5. Present schedule for user approval
6. On approval: publish via platform APIs or schedule via APScheduler
7. Log all events to `publish-log.json`

**Output schema: `publish-log.json`**

```json
{
  "experiment_id": "exp_20260204_001",
  "user_timezone": "America/New_York",
  "schedule": [
    {
      "id": "pub_001",
      "moment_id": "m1",
      "platform": "tiktok",
      "variant_id": "A",
      "copy_snapshot": {
        "hook_formula": "curiosity_gap",
        "caption": "...",
        "hashtags": ["..."]
      },
      "clip_file": "/path/to/clip_m1.mp4",
      "scheduled_at": "2026-02-05T08:00:00-05:00",
      "published_at": null,
      "status": "scheduled",
      "post_url": null,
      "post_id": null,
      "error": null
    },
    {
      "id": "pub_002",
      "moment_id": "m1",
      "platform": "tiktok",
      "variant_id": "B",
      "copy_snapshot": {
        "hook_formula": "problem_solution",
        "caption": "...",
        "hashtags": ["..."]
      },
      "clip_file": "/path/to/clip_m1.mp4",
      "scheduled_at": "2026-02-07T08:00:00-05:00",
      "published_at": null,
      "status": "scheduled",
      "post_url": null,
      "post_id": null,
      "error": null
    }
  ]
}
```

**Scheduling rules:**
- Variant B deploys 24-48 hours after variant A on the same platform
- Same moment posted to different platforms staggered by 2-4 hours
- Maximum 3 posts per platform per day (avoid spam signals)
- Weekend scheduling allowed but deprioritized for LinkedIn
- Experiments auto-tagged with creation date for tracking

**PodPilot integration:**
- Extends `web/services/scheduler.py` with experiment-aware scheduling
- Extends `web/services/publisher.py` with variant tracking
- Adds `experiment_id` and `variant_id` to `scheduled_posts` table
- New `experiments` table tracks experiment lifecycle (active -> analyzing -> completed)
- New API routes: `POST /api/experiments` (create), `GET /api/experiments/{id}/schedule` (view)

---

### 2.4 performance-analyze

**Skill type:** Prompt-based with tool access (Bash/Python for API calls, data processing)

**Role prompt core:**
```
You are a data-driven content performance analyst. You pull metrics from social
media platforms, compare A/B variants with statistical rigor, identify patterns
across experiments, and generate clear, actionable reports. You never declare a
winner without sufficient data.
```

**Workflow:**

1. Accept input: `publish-log.json` + platform API credentials
2. Check experiment timing:
   - Has minimum wait elapsed for ALL platforms in this experiment?
   - If not: report "experiment still running" with time remaining
3. Pull metrics from each platform API:
   - YouTube: Data API v3 + Analytics API (views, watch time, likes, comments, shares)
   - TikTok: Content API (views, likes, comments, shares)
   - Instagram: Graph API Insights (reach, impressions, likes, comments, saves, shares)
   - X: API v2 (impressions, likes, retweets, replies, quote tweets)
4. Compare variants:
   - Primary metric: avg watch % (retention)
   - Secondary metrics: engagement rate (likes+comments+shares / views)
   - Flag inconclusive results (< 1,000 impressions per variant)
   - Calculate confidence level (high/medium/low based on sample size and margin)
5. Detect cross-platform patterns:
   - Which hook formulas consistently win?
   - Which platforms perform best for which content types?
   - Optimal posting time patterns
6. Output `report.json`

**Experiment duration rules:**

| Platform | Min Wait | Ideal Wait | Max Extension |
|---|---|---|---|
| TikTok | 72 hours | 5-7 days | +7 days |
| Instagram Reels | 72 hours | 5-7 days | +7 days |
| YouTube Shorts | 72 hours | 7-14 days | +14 days |
| YouTube Long | 7 days | 14-21 days | +14 days |
| X | 48 hours | 3-5 days | +5 days |
| LinkedIn | 72 hours | 5-7 days | +7 days |

**Output schema: `report.json`**

```json
{
  "experiment_id": "exp_20260204_001",
  "report_date": "2026-02-12",
  "experiment_started": "2026-02-05",
  "experiment_status": "completed",
  "moments_tested": 3,
  "results": [
    {
      "moment_id": "m1",
      "platforms": {
        "tiktok": {
          "variants": {
            "A": {
              "hook_formula": "curiosity_gap",
              "post_url": "https://tiktok.com/...",
              "metrics": {
                "views": 12400,
                "avg_watch_percent": 72.3,
                "likes": 340,
                "comments": 45,
                "shares": 89,
                "saves": 120,
                "impressions": 15200
              }
            },
            "B": {
              "hook_formula": "problem_solution",
              "post_url": "https://tiktok.com/...",
              "metrics": {
                "views": 8900,
                "avg_watch_percent": 58.1,
                "likes": 180,
                "comments": 22,
                "shares": 34,
                "saves": 55,
                "impressions": 11800
              }
            }
          },
          "winner": "A",
          "confidence": "high",
          "lift": {
            "views": "+39.3%",
            "avg_watch_percent": "+24.4%",
            "engagement_rate": "+78.2%"
          },
          "insight": "Curiosity gap hook outperformed problem-solution by 39% on views and 24% on retention. The 'Nobody is talking about...' opening held attention longer."
        }
      }
    }
  ],
  "cross_platform_patterns": [
    {
      "pattern": "curiosity_gap consistently outperforms shock hooks on short-form platforms",
      "evidence": "Won 4/5 experiments on TikTok, 3/4 on Reels",
      "recommendation": "Default to curiosity_gap for initial variants"
    }
  ],
  "hook_formula_leaderboard": {
    "curiosity_gap": { "wins": 8, "losses": 2, "win_rate": 0.80 },
    "problem_solution": { "wins": 5, "losses": 3, "win_rate": 0.63 },
    "open_loop": { "wins": 4, "losses": 4, "win_rate": 0.50 },
    "shock": { "wins": 2, "losses": 5, "win_rate": 0.29 }
  }
}
```

**Metric collection by platform:**

| Platform | API | Metrics Available |
|---|---|---|
| YouTube | Data API v3 + Analytics API | views, watchTime, averageViewDuration, likes, comments, shares, subscribersGained |
| TikTok | Content API | views, likes, comments, shares |
| Instagram | Graph API Insights | reach, impressions, likes, comments, saves, shares |
| X | API v2 | impressions, likes, retweets, replies, quote_tweets, bookmark_count |

**PodPilot integration:**
- New `agent/analytics.py` module with platform metric fetching
- New `post_metrics` table (schema in PRD)
- Extends platform clients in `platforms/` with analytics endpoints
- New routes: `GET /api/experiments/{id}/report`, `POST /api/experiments/{id}/analyze`
- New UI page: experiment report dashboard

---

### 2.5 optimize-iterate

**Skill type:** Pure prompt-based (analysis and suggestion generation)

**Role prompt core:**
```
You are a content optimization strategist who turns performance data into specific,
actionable improvements. You analyze A/B test results, identify what worked and why,
and generate concrete suggestions for the next iteration. You think in terms of
testable hypotheses, not vague advice.
```

**Workflow:**

1. Accept input: `report.json` from Skill 4 + original `moments.json` + `copy-manifest.json`
2. Analyze results and generate optimization suggestions:
   - **Hook rewrites:** If formula X won on platform Y, suggest rewriting other platforms' copy using formula X
   - **Clip timing:** If avg watch % drops at a specific point, suggest trimming or adding a pattern interrupt
   - **Platform reallocation:** If a moment performs 2x+ better on one platform, suggest increasing frequency there
   - **Scheduling adjustments:** If time-of-day patterns emerge, suggest schedule changes
   - **Copy refinements:** If comment sentiment reveals specific audience reactions, incorporate into next iteration
3. Each suggestion includes:
   - What to change (specific, not vague)
   - Why (data-backed rationale)
   - Expected impact (based on the performance delta observed)
   - Type classification (hook_rewrite | clip_trim | schedule_adjust | platform_realloc | copy_refine)
4. Present batch for user approval
5. On approval: generate new copy variants (feeds back to Skill 2) and schedule updates (feeds back to Skill 3)
6. Output `optimizations.json`

**Output schema: `optimizations.json`**

```json
{
  "experiment_id": "exp_20260204_001",
  "report_id": "report_20260212",
  "generated_at": "2026-02-12T15:00:00Z",
  "optimizations": [
    {
      "id": "opt_001",
      "type": "hook_rewrite",
      "priority": "high",
      "moment_id": "m1",
      "platform": "reels",
      "current": {
        "variant_id": "A",
        "hook_formula": "shock",
        "hook_text": "Everything you know about X is a lie"
      },
      "suggested": {
        "hook_formula": "curiosity_gap",
        "hook_text": "Nobody is talking about why X actually works this way..."
      },
      "rationale": "Curiosity gap outperformed shock by 39% on TikTok for this moment. Applying the winning formula to Reels where shock underperformed.",
      "expected_lift": "+25-35% engagement based on TikTok results",
      "status": "pending"
    },
    {
      "id": "opt_002",
      "type": "schedule_adjust",
      "priority": "medium",
      "platform": "tiktok",
      "current": {
        "posting_time": "12:00"
      },
      "suggested": {
        "posting_time": "07:00"
      },
      "rationale": "Morning posts (7-8 AM) showed 2.1x engagement vs noon posts across 3 experiments on TikTok.",
      "expected_lift": "+40-60% initial engagement based on historical pattern",
      "status": "pending"
    }
  ],
  "next_experiment": {
    "new_variants_needed": [
      {
        "moment_id": "m1",
        "platform": "reels",
        "variant_id": "C",
        "hook_formula": "curiosity_gap",
        "based_on": "opt_001"
      }
    ],
    "schedule_changes": [
      {
        "platform": "tiktok",
        "new_time": "07:00",
        "based_on": "opt_002"
      }
    ]
  },
  "approval_status": "pending"
}
```

**PodPilot integration:**
- New `agent/optimizer.py` module
- New `optimizations` table (schema in PRD)
- New routes: `GET /api/experiments/{id}/optimizations`, `POST /api/optimizations/{id}/approve`, `POST /api/optimizations/{id}/reject`
- New UI page: optimization review/approval dashboard
- Trigger: when user approves, auto-generate new copy via Skill 2 prompts and schedule via Skill 3 logic

---

## 3. Data Models (Pydantic Extensions for PodPilot)

### New Models

```python
# agent/models.py extensions

class ViralCriteria(str, Enum):
    COUNTERINTUITIVE = "counterintuitive"
    EMOTIONAL_SPIKE = "emotional_spike"
    QUOTABLE = "quotable"
    STORY_WITH_STAKES = "story_with_stakes"
    TACTICAL = "tactical"
    CONTROVERSY = "controversy"
    IDENTITY_RESONANCE = "identity_resonance"

class HookFormula(str, Enum):
    CURIOSITY_GAP = "curiosity_gap"
    SHOCK = "shock"
    PROBLEM_SOLUTION = "problem_solution"
    RELATABILITY = "relatability"
    DIRECT_ADDRESS = "direct_address"
    OPEN_LOOP = "open_loop"
    AUTHORITY = "authority"

class ExperimentStatus(str, Enum):
    ACTIVE = "active"
    ANALYZING = "analyzing"
    COMPLETED = "completed"
    ARCHIVED = "archived"

class OptimizationType(str, Enum):
    HOOK_REWRITE = "hook_rewrite"
    CLIP_TRIM = "clip_trim"
    SCHEDULE_ADJUST = "schedule_adjust"
    PLATFORM_REALLOC = "platform_realloc"
    COPY_REFINE = "copy_refine"

class PostMetrics(BaseModel):
    views: int = 0
    watch_time_seconds: float = 0
    avg_watch_percent: float = 0
    likes: int = 0
    comments: int = 0
    shares: int = 0
    saves: int = 0
    profile_visits: int = 0
    follower_gain: int = 0
    impressions: int = 0
    fetched_at: datetime

class Experiment(BaseModel):
    id: str
    moment_id: Optional[str] = None
    clip_id: str
    status: ExperimentStatus = ExperimentStatus.ACTIVE
    started_at: datetime
    analyzed_at: Optional[datetime] = None
    completed_at: Optional[datetime] = None

class Optimization(BaseModel):
    id: str
    experiment_id: str
    type: OptimizationType
    priority: str  # high, medium, low
    platform: Optional[Platform] = None
    moment_id: Optional[str] = None
    current_value: str  # JSON string
    suggested_value: str  # JSON string
    rationale: str
    expected_lift: str
    status: str = "pending"  # pending, approved, rejected, applied
```

### Extended Models

```python
# Extend existing PlatformCopy
class PlatformCopy(BaseModel):
    platform: Platform
    title: str
    caption: str
    hashtags: list[str] = []
    tags: list[str] = []
    hook: str
    variant_id: str = "A"           # NEW
    hook_formula: Optional[str] = None  # NEW
    experiment_id: Optional[str] = None  # NEW

# Extend existing Clip
class Clip(BaseModel):
    title: str
    hook: str
    start: float
    end: float
    virality_score: int
    reasoning: str
    platforms: list[str]
    viral_criteria: list[str] = []   # NEW
    viral_angle: str = ""            # NEW
    energy_score: float = 0.5        # NEW
```

---

## 4. Platform Analytics API Integration

### YouTube Analytics

```python
# Uses existing youtube.py OAuth client
# Endpoint: GET https://youtubeanalytics.googleapis.com/v2/reports
# Scopes needed: youtube.readonly (already configured)
# Metrics: views,estimatedMinutesWatched,averageViewDuration,likes,comments,shares,subscribersGained
# Dimensions: video
# Filters: video=={video_id}
```

### TikTok Analytics

```python
# Uses existing tiktok.py OAuth client
# Endpoint: GET https://open.tiktokapis.com/v2/video/query/
# Scopes needed: video.list (need to add to existing scopes)
# Fields: id,like_count,comment_count,share_count,view_count
```

### Instagram Insights

```python
# Uses existing instagram.py OAuth client
# Endpoint: GET https://graph.facebook.com/v19.0/{media_id}/insights
# Metrics: impressions,reach,likes,comments,shares,saved,video_views
# Scopes needed: instagram_basic,instagram_manage_insights (need to add)
```

### X Analytics

```python
# Uses existing x.py OAuth client
# Endpoint: GET https://api.x.com/2/tweets/{id}
# Fields: public_metrics (impression_count,like_count,retweet_count,reply_count,quote_count,bookmark_count)
# Scopes needed: tweet.read (already configured)
```

---

## 5. PodPilot Integration Plan

### Phase 1: Skill Development (This Repo)

Build all 5 skills as standalone Claude Code skills in this repo. Each skill is a complete `skill.md` that works when installed to `~/.claude/skills/`.

### Phase 2: Copy Generator Upgrade (Video-Clipper)

1. Replace `agent/copy_generator.py` prompts with viral-copy skill prompts
2. Add `variant_id`, `hook_formula`, `experiment_id` to `PlatformCopy` model
3. Migrate `clip_copy` table (add columns)
4. Update copy generation API routes to support multi-variant output
5. Update UI to show/select variants

### Phase 3: Experiment Infrastructure (Video-Clipper)

1. Create `experiments` table and `Experiment` model
2. Create experiment management API routes
3. Add experiment-aware scheduling to `scheduler.py`
4. Update publish flow to tag posts with experiment/variant IDs
5. Add experiment dashboard UI page

### Phase 4: Analytics Pipeline (Video-Clipper)

1. Create `agent/analytics.py` with platform metric fetching
2. Add analytics scopes to platform OAuth clients
3. Create `post_metrics` table
4. Create analytics API routes
5. Create report generation logic
6. Add report dashboard UI page

### Phase 5: Optimization Loop (Video-Clipper)

1. Create `agent/optimizer.py` with suggestion generation
2. Create `optimizations` table
3. Create optimization API routes (suggest, approve, reject)
4. Create approval workflow UI page
5. Wire approved optimizations back to copy generator + scheduler
6. Implement auto-scheduling of approved next-round experiments

---

## 6. Testing Strategy

### Skill Testing (This Repo)

Each skill tested with sample inputs:
- `clip-transcribe`: sample transcripts (plain text, SRT, JSON) -> verify moments.json schema
- `viral-copy`: sample moments.json -> verify copy-manifest.json schema, variant differentiation
- `distribute`: sample copy-manifest.json -> verify schedule logic, staggering rules
- `performance-analyze`: sample publish-log.json + mock metrics -> verify report.json schema
- `optimize-iterate`: sample report.json -> verify optimizations.json schema, suggestion quality

### PodPilot Integration Testing

- Extend existing test suite in `tests/`
- `test_copy_generator.py`: verify multi-variant output, hook formula tracking
- `test_analytics.py`: mock platform APIs, verify metric aggregation
- `test_optimizer.py`: verify suggestion generation from mock reports
- `test_experiment_lifecycle.py`: full experiment creation -> scheduling -> analysis -> optimization
- `test_schedule_api.py`: verify A/B staggering logic

---

## 7. File Summary

| File | Purpose | Size Estimate |
|---|---|---|
| `skills/clip-transcribe/skill.md` | Transcription + moment extraction skill | ~150 lines |
| `skills/viral-copy/skill.md` | Hooks + A/B variant copy generation | ~350 lines |
| `skills/distribute/skill.md` | Scheduling + publishing strategy | ~200 lines |
| `skills/performance-analyze/skill.md` | Analytics + A/B comparison | ~250 lines |
| `skills/optimize-iterate/skill.md` | Optimization suggestions + iteration | ~200 lines |
| `docs/PRD.md` | Product requirements | ~250 lines |
| `docs/TECHNICAL.md` | This document | ~500 lines |
| `README.md` | Updated repo documentation | ~200 lines |
| `CLAUDE.md` | Development guidelines | ~50 lines |
