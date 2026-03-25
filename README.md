# Marketing Skills — Superpowers Marketplace Plugin

Complete social media marketing skills for AI agents — 105 skills across 5 platforms.

## Installation

```bash
# In Claude Code — install all platforms
/install-plugin github:iamtouchskyer/marketing-skills
```

## Platforms

| Platform | Skills | Focus |
|----------|--------|-------|
| [LinkedIn](#linkedin) | 21 | B2B, professional networking, thought leadership |
| [Twitter/X](#twitterx) | 21 | Real-time discourse, threads, rapid growth |
| [YouTube](#youtube) | 21 | Long-form video, Shorts, SEO, thumbnails |
| [Instagram](#instagram) | 21 | Visual content, Reels, Stories, aesthetics |
| [TikTok](#tiktok) | 21 | Short-form video, trends, sounds, virality |

## Skill Categories (same across all platforms)

Each platform has 21 skills organized in 5 categories:

| Category | Skills | Covers |
|----------|--------|--------|
| 01 — Content Creation | 5 | Platform-specific content formats, hooks, hashtags, visuals |
| 02 — Personal Brand | 4 | Profile optimization, positioning, thought leadership, personal IP |
| 03 — Engagement & Growth | 5 | Comments/replies, networking, algorithm, timing, daily routines |
| 04 — Analytics | 3 | Platform analytics, content performance, competitor analysis |
| 05 — Marketing | 4 | B2B/brand marketing, newsletters, lead gen, paid ads |

---

## LinkedIn

| Category | Skills |
|----------|--------|
| Content Creation | `post-writing` · `article-writing` · `hook-techniques` · `hashtag-strategy` · `visual-content` |
| Personal Brand | `profile-optimization` · `positioning-strategy` · `thought-leadership` · `personal-ip` |
| Engagement & Growth | `comment-strategy` · `networking-tactics` · `algorithm-understanding` · `publishing-timing` · `engagement-sequences` |
| Analytics | `linkedin-analytics` · `content-performance` · `competitor-analysis` |
| Marketing | `b2b-content-marketing` · `newsletter-strategy` · `lead-generation` · `paid-advertising` |

## Twitter/X

| Category | Skills |
|----------|--------|
| Content Creation | `tweet-writing` · `thread-writing` · `hook-techniques` · `hashtag-strategy` · `visual-content` |
| Personal Brand | `profile-optimization` · `positioning-strategy` · `thought-leadership` · `personal-ip` |
| Engagement & Growth | `reply-strategy` · `networking-tactics` · `algorithm-understanding` · `publishing-timing` · `engagement-sequences` |
| Analytics | `twitter-analytics` · `content-performance` · `competitor-analysis` |
| Marketing | `b2b-content-marketing` · `newsletter-strategy` · `lead-generation` · `paid-advertising` |

## YouTube

| Category | Skills |
|----------|--------|
| Content Creation | `video-scripting` · `thumbnail-design` · `hook-techniques` · `seo-optimization` · `shorts-strategy` |
| Personal Brand | `channel-optimization` · `positioning-strategy` · `thought-leadership` · `personal-ip` |
| Engagement & Growth | `comment-strategy` · `collaboration-tactics` · `algorithm-understanding` · `publishing-timing` · `engagement-sequences` |
| Analytics | `youtube-analytics` · `content-performance` · `competitor-analysis` |
| Marketing | `b2b-content-marketing` · `newsletter-strategy` · `lead-generation` · `paid-advertising` |

## Instagram

| Category | Skills |
|----------|--------|
| Content Creation | `post-creation` · `reels-strategy` · `stories-strategy` · `hashtag-strategy` · `visual-content` |
| Personal Brand | `profile-optimization` · `positioning-strategy` · `thought-leadership` · `personal-ip` |
| Engagement & Growth | `comment-strategy` · `networking-tactics` · `algorithm-understanding` · `publishing-timing` · `engagement-sequences` |
| Analytics | `instagram-analytics` · `content-performance` · `competitor-analysis` |
| Marketing | `b2b-content-marketing` · `newsletter-strategy` · `lead-generation` · `paid-advertising` |

## TikTok

| Category | Skills |
|----------|--------|
| Content Creation | `video-creation` · `hook-techniques` · `sound-strategy` · `hashtag-strategy` · `visual-content` |
| Personal Brand | `profile-optimization` · `positioning-strategy` · `thought-leadership` · `personal-ip` |
| Engagement & Growth | `comment-strategy` · `collaboration-tactics` · `algorithm-understanding` · `publishing-timing` · `engagement-sequences` |
| Analytics | `tiktok-analytics` · `content-performance` · `competitor-analysis` |
| Marketing | `brand-content-marketing` · `creator-fund-strategy` · `lead-generation` · `paid-advertising` |

## Architecture

```
skills/
├── linkedin/          # 21 skills
├── twitter/           # 21 skills
├── youtube/           # 21 skills
├── instagram/         # 21 skills
└── tiktok/            # 21 skills
    ├── 01-content-creation/
    ├── 02-personal-brand/
    ├── 03-engagement-growth/
    ├── 04-analytics/
    └── 05-marketing/
```

Each skill is a `SKILL.md` file with:
- **Frontmatter**: name + description (triggers skill discovery)
- **Sections**: Overview → When to Use → Core Pattern (Before/After) → Quick Reference → Implementation → Common Mistakes → Real-World Impact → Related Skills

Skills cross-reference within their platform via `Related Skills` sections.

## Data Disclaimer

Benchmark data (CPC, CPM, engagement rates, conversion rates) in these skills reflect approximate industry averages as of early 2025. Social media platforms change rapidly — always verify current numbers against your own analytics. Actual performance varies significantly by industry, audience, region, and account size.

## License

MIT
