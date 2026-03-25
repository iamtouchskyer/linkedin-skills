---
name: content-performance
description: "Use when analyzing which content types work on Twitter/X — covers A/B testing tweets, format comparison, topic analysis, and data-driven content decisions"
---

# Twitter/X Content Performance Analysis

## Overview

Content performance analysis goes beyond basic analytics. It's the systematic process of understanding WHY certain tweets outperform others — by format, topic, hook style, timing, and audience segment. Twitter's high volume (3-5 tweets/day) gives you more data points than any other platform. The key is running structured experiments, not just looking at numbers after the fact.

## When to Use

**Use when**:
- Deciding what content types to create more of
- Running A/B tests on tweet formats, hooks, or topics
- Comparing threads vs. single tweets vs. image tweets
- Making data-driven decisions about content strategy

**Do NOT use when**:
- Reading basic analytics (use twitter-analytics for the fundamentals)
- Writing content (use tweet-writing — analyze after, not during)

## Core Pattern

**Before**:
❌ "My thread did well, so I'll write more threads" (sample size of 1)
❌ Never comparing formats — just posting whatever feels right
❌ Assuming what worked for someone else will work for you

**After**:
✅ "Over 30 tweets, my contrarian hot takes average 3.2% engagement vs 1.8% for how-to content. I'm allocating 50% of content to hot takes."
✅ Structured A/B tests: same topic, different hooks — measuring which performs
✅ Monthly format review with data-backed content allocation decisions

## Quick Reference

| Analysis Type | Method | Minimum Sample |
|--------------|--------|---------------|
| Format comparison | Compare engagement rates by type (text, image, thread) | 10+ tweets per format |
| Hook A/B testing | Same topic, different opening lines | 5+ pairs |
| Topic analysis | Group tweets by content pillar, compare engagement | 10+ tweets per pillar |
| Timing analysis | Compare same content quality across different time slots | 20+ tweets |
| Length analysis | Short (70-100 chars) vs. medium (140-200) vs. long (220-280) | 10+ per bucket |

## Implementation

### Step 1: Set Up Your Tracking System

You need a simple system to categorize and track tweets:

**Track these dimensions for each tweet**:
- Date and time posted
- Format: text-only, image, thread, video, poll, QT
- Topic/pillar: Which content pillar does it fall into?
- Hook type: contrarian, story, stat, question, bold claim
- Impressions, engagement rate, replies, bookmarks
- Follow-ups: did you get DMs, follows, or notable engagement?

**Tools**: A simple spreadsheet works. Track your top 5 and bottom 5 tweets each month.

### Step 2: Run Format Comparisons

After 30+ days of posting, compare formats:

| Format | Avg Impressions | Avg Engagement Rate | Avg Bookmarks | Follower Quality |
|--------|----------------|--------------------|--------------|--------------------|
| Text-only tweets | | | | |
| Image tweets | | | | |
| Threads | | | | |
| Quote tweets | | | | |
| Video tweets | | | | |
| Polls | | | | |

**What to look for**:
- Which format gets the highest impressions? (Reach potential)
- Which format gets the highest engagement rate? (Content resonance)
- Which format gets the most bookmarks? (Deep value)
- Which format drives the most profile visits? (Growth potential)

### Step 3: A/B Test Hooks

The most impactful test you can run: same topic, different hook.

**Method**:
1. Take one topic/insight
2. Write 2 different hooks (e.g., contrarian vs. story)
3. Post them 3-7 days apart at the same time
4. Compare impressions and engagement rate
5. Repeat 5+ times to get meaningful data

**Example**:
- Hook A (contrarian): "Stop writing unit tests." → 12K impressions, 4.1% ER
- Hook B (story): "I deleted 200 unit tests last week." → 18K impressions, 5.3% ER
- Learning: Story hooks outperform contrarian hooks for testing content

### Step 4: Topic/Pillar Analysis

Group your tweets by content pillar and compare:

**Example analysis**:
- Pillar 1 (AI tools): 40 tweets, avg 3.2% engagement rate
- Pillar 2 (open source): 25 tweets, avg 2.1% engagement rate
- Pillar 3 (personal stories): 15 tweets, avg 4.5% engagement rate

**Action**: Increase personal story content from 15% to 25%, reduce open source from 30% to 20%. Test for another 30 days.

### Step 5: Monthly Content Performance Review

Every month, answer these questions with data:

1. **Top 5 tweets**: What do they have in common? (Format, hook, topic, time)
2. **Bottom 5 tweets**: What do they have in common? (Learn from failures)
3. **Format winner**: Which format performed best this month?
4. **Topic winner**: Which content pillar resonated most?
5. **Hook winner**: Which hook style drove the most engagement?
6. **Content allocation next month**: Based on data, what should the mix be?

**The Performance Matrix**:
Plot your content types on a 2x2:

```
           High Impressions
                 |
   Low ER,       |   High ER,
   High Imp      |   High Imp
   (Broad reach  |   (Winners —
    but shallow)  |    do MORE)
  ————————————————+————————————————
   Low ER,       |   High ER,
   Low Imp       |   Low Imp
   (Kill this    |   (Great content,
    content)     |    fix distribution)
                 |
           Low Impressions
```

## Common Mistakes

| Mistake | Why It Hurts | Fix |
|---------|-------------|-----|
| Drawing conclusions from 1-2 tweets | Statistical noise, not signal | Minimum 10+ tweets per comparison |
| Only analyzing successes | Miss patterns in failures | Analyze bottom 5 tweets too |
| Ignoring bookmarks | Bookmarks are the strongest value signal | Track bookmark rate separately |
| Copying what works for others | Different audience, different dynamics | Run your own tests |
| Analyzing but not acting | Data without decisions is wasted time | Every analysis must end with "next month I will..." |
| Over-optimizing for one metric | Impressions ≠ engagement ≠ followers | Balance reach, engagement, and growth metrics |

## Real-World Impact

- Data-driven content allocation increases average engagement rate by 30-50% over 3 months
- A/B tested hooks outperform un-tested hooks by 2x on average
- Monthly performance reviews prevent "content drift" into underperforming topics
- Accounts that systematically analyze performance reach 10K followers 2x faster

**Key metric**: Content allocation match — what % of your content is allocated to your proven top-performing format/topic? Target: 50%+ of content in your top 2 performing categories.

---

**Related Skills**:
- **REQUIRED**: twitter-analytics (foundational metrics for performance analysis)
- hook-techniques (A/B testing hooks is the highest-impact test)
- tweet-writing (performance analysis informs how you write)
- competitor-analysis (benchmark your performance against peers)
- algorithm-understanding (explains why certain formats get more distribution)
