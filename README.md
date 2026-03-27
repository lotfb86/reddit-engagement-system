# Reddit Engagement System

An AI-powered Reddit engagement engine designed to operate as a genuine, helpful human participant — not a brand account. Built for [Claude Code](https://claude.ai/claude-code) with custom skills.

## What This Is

A complete state-driven system for authentic Reddit engagement. It includes:

- **Brain** (`brain.md`) — Your worldview, opinions, and expertise. This is the *substance* behind every reply. Customize this to reflect what you actually think and know.
- **Voice Profile** (`voice-profile.md`) — Platform-specific tone, banned words, structural rules, and reply type rotation. Controls *how* you sound on Reddit.
- **Humanizer Rules** (`humanizer-rules.md`) — Anti-detection layer. Deliberate typos, formatting inconsistencies, behavioral patterns, and timing variation. Every comment must pass the "would a moderator suspect AI?" test.
- **Subreddit Targets** (`subreddit-targets.json`) — Three-tier targeting system (Business → Technical → Hobby) with per-sub rules, tone guidance, karma requirements, and product mention policies.
- **Account Health** (`account-health.json`) — Tracks karma, promotional ratios, posting limits, warmup status, and shadowban checks.
- **Engagement Log** (`engagement-log.json`) — Full history of every comment posted, for self-review and pattern analysis.
- **Improvements** (`improvements.json`) — Self-improvement notes from the `/reddit-improve` skill.

## How It Works

This system is designed to work with Claude Code skills:

| Skill | Purpose |
|---|---|
| `/reddit-engage` | Main engine. Browses Reddit, finds threads, writes and posts humanized replies. |
| `/reddit-monitor` | Lightweight scout. Checks for new threads and reply notifications without posting. |
| `/reddit-warmup` | Account conditioning for new/low-karma accounts. Builds karma in hobby subs first. |
| `/reddit-research` | Deep-researches threads or scans subreddits to build a pre-researched topic bank. |
| `/reddit-improve` | Self-review after each session. Patches skill files when real issues are found. |

## Setup

1. Clone this repo
2. Customize the state files for your persona:
   - Edit `brain.md` with your actual opinions and expertise
   - Edit `voice-profile.md` to match how you write
   - Edit `subreddit-targets.json` with your target communities
3. Copy the template account health file:
   ```bash
   cp .state/account-health.template.json .state/account-health.json
   ```
4. Run `/reddit-engage` in Claude Code — first run will prompt for your Reddit account details

## Three-Tier Subreddit Strategy

- **Tier 1 (Business)** — Where your expertise matters. Direct value, real numbers, founder-to-founder.
- **Tier 2 (Technical)** — Where you show your work. Evidence-based, practitioner credibility.
- **Tier 3 (Hobby)** — Where you're a human. Zero business. Genuine interests. This is what makes the account look real.

Weekly ratio target: **60% business/technical, 40% hobby**. This keeps the account looking like a real person who happens to know a lot about their field.

## Key Design Principles

- **No product pitching.** Product mentions are capped at 5% of total comments, well under Reddit's 10% threshold.
- **Genuine value first.** Every comment should be worth reading even if you removed any business context.
- **Pattern breaking.** Never the same reply structure twice in a row. Vary length, tone, formatting, and reply type.
- **Humanization over perfection.** Typos, fragments, tangents, and imperfect formatting are features, not bugs.

## File Structure

```
.state/
├── brain.md                        # What you think (customize this)
├── voice-profile.md                # How you sound (customize this)
├── humanizer-rules.md              # Anti-detection rules
├── subreddit-targets.json          # Where you engage (customize this)
├── account-health.json             # Your account stats (gitignored)
├── account-health.template.json    # Template for new users
├── engagement-log.json             # Comment history (gitignored)
└── improvements.json               # Self-review notes (gitignored)
```

## License

MIT — use it, fork it, make it yours.
