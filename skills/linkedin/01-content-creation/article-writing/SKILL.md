---
name: article-writing
description: "Use when creating LinkedIn Articles or Newsletters — covers long-form structure, rich text formatting limitations, SEO, and article-specific strategies"
---

# LinkedIn Article Writing

## Overview

LinkedIn Articles are long-form content indexed by Google, with a permanent shareable URL. Unlike posts, articles support rich text (headings, bold, italic, images, code blocks) but have significant formatting quirks. Articles get less immediate feed visibility than posts but have a much longer shelf life.

## When to Use

**Use when**:
- Writing long-form content (800+ words)
- Creating SEO-indexable content on LinkedIn
- Publishing newsletter editions
- Sharing deep dives, case studies, or technical walkthroughs

**Do NOT use when**:
- Content is under 500 words (use a post instead)
- You need maximum immediate feed visibility (posts win)

## Core Pattern

**Before**:
❌ Pasting a blog post directly into LinkedIn's article editor without checking formatting, using markdown tables, putting multiple links in one paragraph.

**After**:
✅ Adapting content for LinkedIn's editor: converting tables to arrow-format lists, ensuring each list item is a separate paragraph, placing each link on its own line, previewing before publishing.

**The Article Structure Framework**:
1. **Cover image** — 1200×628, designed for the platform
2. **Title** — Under 70 characters, clear value proposition
3. **Hook paragraph** — First 2-3 sentences that make readers commit
4. **Subheadings** — Every 200-300 words for scannability
5. **Visual breaks** — Images, horizontal rules, code blocks
6. **CTA section** — Links, next steps, call to action
7. **Publish-with-post** — Write an accompanying feed post for distribution

## Quick Reference

| Element | Spec |
|---------|------|
| Cover image | 1200×628 px |
| Title limit | ~100 chars (keep under 70 for clean display) |
| Article length sweet spot | 800-2,000 words |
| Formatting supported | Bold, italic, headings (H1/H2), blockquote, ordered/unordered lists, code blocks, links, images |
| Formatting NOT supported | Tables, inline code, custom HTML, nested lists |
| SEO | Articles are indexed by Google with LinkedIn domain authority |
| Distribution | Lower immediate reach than posts; relies on post + share for visibility |

## Implementation

### Step 1: Write the Content

Structure for maximum readability:
- Hook paragraph (2-3 sentences, make the reader commit)
- Problem statement (why this matters)
- Main content in sections with H2 headings
- Each section: 200-300 words max
- Conclusion with clear takeaway
- CTA section with links

### Step 2: Handle Formatting Limitations

**Critical LinkedIn article formatting gotchas**:

1. **Lists collapse into one paragraph**: If you type multiple `→` items in a row, LinkedIn may render them as a single paragraph. Each list item MUST be entered as a separate paragraph (press Enter between each).

2. **Tables don't work**: LinkedIn articles cannot render tables. Convert tables to:
   - Arrow-format: `→ Key ⟹ Value`
   - Bold-label format: **Label**: Description
   - Numbered lists

3. **Code blocks**: Use LinkedIn's built-in code block button (not markdown backticks). ASCII art may or may not render correctly — always preview.

4. **Links must be on separate lines**: Multiple links in one paragraph become an unreadable wall of text. Each link gets its own paragraph:
   - ✅ One paragraph: "GitHub: https://..."
   - ✅ Next paragraph: "Web Viewer: https://..."
   - ❌ All in one paragraph: "GitHub: https://... Web Viewer: https://..."

5. **Post text box is plain text only**: When you publish an article, the accompanying post text box supports NO formatting — no bold, no italic, no links, no markdown. Use short sentences + line breaks for rhythm.

### Step 3: Add Visuals

- Cover image: 1200×628, high contrast, readable text
- In-article images: 1200×820+ for high-res display
- Use images to break up long text sections
- Screenshots, diagrams, and data visualizations work well
- Always preview how images display on mobile

### Step 4: Publish with a Post

Articles get minimal organic distribution on their own. You MUST write an accompanying feed post:

- The "Tell your network what your article is about..." text box appears when you publish
- This becomes a feed post with the article attached
- Write it as a standalone hook — most people will only see this post, not click through
- Keep it short (3-6 lines), punchy, plain text
- End with a reason to read the full article

### Step 5: Preview Before Publishing

Always use "Share draft" → preview link to check:
- All lists render as separate items (not collapsed)
- Links are clickable and on separate lines
- Images display correctly
- Code blocks render properly
- No formatting artifacts

## Common Mistakes

| Mistake | Why It Hurts | Fix |
|---------|-------------|-----|
| No cover image | Looks unprofessional, lower click-through | Always add 1200×628 cover |
| No accompanying post | Article gets almost zero feed distribution | Write a hook post when publishing |
| Pasting markdown directly | Tables break, formatting is inconsistent | Manually format in LinkedIn editor |
| Too long (3000+ words) | Readers drop off, LinkedIn isn't a blog | Keep to 800-2000 words |
| No subheadings | Wall of text, readers bounce | H2 every 200-300 words |
| Multiple links in one paragraph | Unreadable text blob | Each link on its own line |

## Real-World Impact

- Articles with proper formatting get 2-3x more read-through than raw paste jobs
- Articles with accompanying posts get 5-10x the views of articles published alone
- LinkedIn articles rank on Google, driving long-tail traffic for months
- Newsletter editions with consistent formatting build subscriber trust and retention

**Key metric**: Article views + read ratio (how many who clicked actually read >50%). A well-structured article achieves 40-60% read ratio.

---

**Related Skills**:
- **REQUIRED**: post-writing (for the accompanying feed post)
- **REQUIRED**: hook-techniques (article hook paragraph)
- visual-content (cover image and in-article visuals)
- newsletter-strategy (if publishing as newsletter edition)
