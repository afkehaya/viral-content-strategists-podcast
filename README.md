# Podcast Hooks

A Claude skill that turns podcast transcripts into viral social media content. Paste a transcript, get back platform-ready hooks and posts for Twitter/X, Instagram Reels, TikTok, YouTube Shorts, and LinkedIn.

No code. No dependencies. Just a prompt.

## What It Does

1. **Analyzes** your transcript and identifies the top 5-10 most shareable moments
2. **Generates hooks** for each moment using proven viral formulas (curiosity gap, contrarian takes, problem-solution, relatability, direct address, open loops, authority)
3. **Produces copy-paste-ready posts** for each platform with the right tone and format

### Supported Platforms

- **Twitter/X** — single posts and threads
- **Instagram Reels / TikTok** — hook scripts, text overlays, and captions
- **YouTube Shorts** — titles, descriptions, and hook scripts
- **LinkedIn** — long-form posts (when the content fits)

### Supported Transcript Formats

- Plain text
- Timestamped text (`[HH:MM:SS]` or `(00:00)`)
- SRT / VTT subtitle files
- JSON with `start`, `end`, `text`, or `speaker` fields

## Setup

### Option A: Claude Code skill

Copy `skill.md` into your Claude Code skills directory:

```bash
mkdir -p .claude/skills
cp skill.md .claude/skills/podcast-hooks.md
```

Then start a Claude Code session and paste a podcast transcript.

### Option B: Claude project

1. Create a new project in [claude.ai](https://claude.ai)
2. Add the contents of `skill.md` to the project's custom instructions
3. Start a conversation and paste your transcript

## Usage

Once the skill is loaded, just paste a podcast transcript. Claude will return structured output for each moment:

- The exact quote from the transcript
- Timestamps (if available)
- Why the moment has viral potential
- 3-5 hooks using different formulas
- Ready-to-post content for each platform
- A summary table ranking all moments

## License

GPL-3.0 — see [LICENSE](LICENSE) for details.
