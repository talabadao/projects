---
name: seo-outline
description: "Creates SEO-optimized article outlines for specific keywords. Use this skill whenever a user asks to research keywords, analyze Google SERP competitors, plan an article, build a content outline, or create an SEO content brief. Trigger this skill for any request involving keyword research, competitor content analysis, search intent analysis, or blog post planning — even if the user doesn't explicitly say \"SEO outline.\" This skill guides Claude through three sequential phases: (1) SERP competitor research via SERP API MCP, (2) user search intent analysis, and (3) structured article outline generation. The final output is a detailed, section-by-section article outline ready for a writer to execute — Claude does NOT write the article itself."
---

# SEO Article Outline Skill

## Overview

This skill produces a structured, SEO-optimized article outline for a target keyword. It runs in **3 phases**, always in order, and ends with a formatted outline + research summary. Claude does **not** write the article — only the outline.

---

## Before Starting: Read Brand Guidelines

Before doing anything else, read the Brand Guidelines from the current Project. Brand Guidelines may be found in an attached document within the Project, or embedded directly in the Project's **Instructions** field — check both locations. Extract and hold in mind:

- **Website / brand identity** and primary focus
- **Target audience** (demographics, intent, pain points)
- **Priority competitors** to analyze first (from Brand Guidelines)
- **Products / services** offered (for CTA and internal linking)
- **Content scope** — permitted topics and any exclusions
- **Language and location** for SERP lookups (if not specified in the prompt, ask the user)

If no Brand Guidelines are found in the Project, ask the user to provide them before proceeding.

---

## Phase 1 — SERP Competitor Research

### 1.1 Retrieve SERP Data via MCP

Use the connected **SERP API MCP** to retrieve Google search results for the target keyword.
- **Do not use Claude's built-in web search** (`web_search`) for this step — use the SERP API MCP only.
- Retrieve the top **10 organic results**.
- Also extract the **"People Also Ask"** questions if the API provides them.
- Also extract the **AI Overview** (Google's AI-generated summary at the top of the SERP) if the API provides it. Note the key claims, structure, and any sources cited — use this to understand what Google's AI considers the most authoritative answer to the query.
- Note the language and location parameters as specified in the user's prompt.

### 1.2 Filter and Select 5 Key Competitors

From the 10 results, select **5 competitors** that match the project website's profile (same industry, business field, monetization model, and product/service type).

**Exclude** the following automatically:
- Social platforms: YouTube, Reddit, Quora, Facebook, LinkedIn, Medium, Substack
- OTA / booking platforms: Booking.com, Agoda, TripAdvisor, Airbnb, Klook
- Reference / encyclopedia sites: Wikipedia, Britannica
- Vietnamese PR news: VnExpress, Tuổi Trẻ, Dân Trí, VietnamNet, Báo Mới, Zing News, Thanh Niên
- International PR / news: NYT, Forbes, Bloomberg, BBC, CNN, Guardian
- Vietnamese e-commerce: Lazada, Shopee, Tiki, Sendo, Tiki
- International e-commerce: Amazon, eBay, Walmart, AliExpress
- Government / official portals (unless the project site is also governmental)

**Prioritize** any competitors explicitly listed in the Brand Guidelines.

Record excluded URLs with a one-line reason for the Research Summary.

### 1.3 Access and Analyze Selected Competitors

For each of the 5 selected competitor URLs, access and read the full page content using whatever method is available. Extract:

1. **H1, H2, H3 headings** — in order
2. **Subtopics and key angles covered** in each section
3. **Estimated depth** of each section (shallow / moderate / in-depth)
4. **Content gaps** — subtopics competitors missed or underexplored
5. **Questionable claims** — any facts that may need verification

Compile a private working matrix (not shown to the user) to compare coverage across competitors. Use this to identify patterns (what everyone covers) and differentiation opportunities (what no one covers well).

---

## Phase 2 — Search Intent Analysis

### 2.1 Classify Primary Search Intent

Categorize the keyword into one of the following:

| Intent Type | Description | Examples |
|---|---|---|
| **Informational** | User wants to learn | "what is", "how to", "guide", "tips", "experience" |
| **Navigational** | User seeks a specific brand/page | Brand name + keyword |
| **Commercial Research** | User is comparing options | "best", "top", "vs", "should I choose", "review" |
| **Transactional** | User is ready to buy | "buy", "price", "order", "book now" |

Note: Blog content targets Informational or Commercial Research intent. Flag Transactional-only keywords as unsuitable for a blog post and ask the user if they'd like to redirect to a product/landing page outline instead.

### 2.2 Identify Follow-Up Questions

Compile **4–6 follow-up questions** readers commonly ask around this keyword from:
- "People Also Ask" extracted in Phase 1
- Subtopics that appear across multiple competitor articles
- Content gaps identified in the competitor analysis

These will become the FAQ section at the end of the outline.

---

## Phase 3 — Build the SEO Article Outline

Using the data from Phases 1 and 2, construct the outline using the **exact format below**. Do not deviate from the structure.

---

### Outline Format

```
Title (H1): [Compelling title optimized for CTR — incorporate main keyword naturally, appropriate length 50–60 characters]
Main keyword: [keyword]
Secondary / LSI keywords: [2–4 related terms to weave in]
Estimated total word count: [X words]
Suggested meta description: [140–160 characters — include keyword, value proposition]

---

INTRODUCTION
- Purpose: [What this intro accomplishes — hook, context, or credibility signal]
- Key points to mention: [2–3 bullet points guiding the reader into the article]
- Format: Paragraph
- Estimated word count: 100–150 words

---

H2: [Section title — must answer a real reader question, not just restate the keyword]
- Summary: [What this section covers in 2–3 sentences]
- Main ideas: [3–5 specific bullet points the writer should address]
- Format: [Paragraph / Numbered List / Bullet Points / Table — choose one]
- Estimated word count: [X words]
- E-E-A-T note: [If section needs author credentials, first-hand experience, or expert citation — state what kind]
- Image: [Brief description of a helpful visual, only if genuinely needed]
- Internal link opportunity: [Related product, service, or article on the website, if relevant]
- External link opportunity: [Reputable source to cite, if relevant]

  H3: [Subheading — only include if H2 topic is broad enough to warrant subdivision]
  - Summary: [1–2 sentences]
  - Main points: [2–3 bullet points]
  - Format: [format]
  - Estimated word count: [X words]

[Repeat H2 / H3 blocks for each main section]

---

H2: CONCLUSION
- Summary point: [One-sentence takeaway]
- CTA: [Specific call to action aligned with the site's products/services]
- Suggested CTA URL: [Relevant internal URL]
- Format: Paragraph
- Estimated word count: 80–120 words

---

H2: FAQs (Frequently Asked Questions)
- Include 5–7 questions compiled from Phase 2
- Format: Paragraph — each answer 50–75 words
- Each question should be phrased as a reader would ask it naturally
```

---

### Outline Rules

- Each H2 must correspond to a **real reader question or need** — not a keyword variation or filler topic
- Headings must not repeat each other's content
- Sequence must be coherent: **basic understanding → practical application → specific guidance → next steps**
- Only create H3 if the H2 topic genuinely needs subdivision — avoid nesting for its own sake
- The **first 2–3 H2s** should clearly reflect the article title and main topic; subsequent H2s expand without diluting focus
- Total structure should cover the topic comprehensively so readers do **not** need to search again
- Flag any section requiring medical, legal, or financial expertise with: ⚠️ *Expert review recommended — do not include advice without qualified source*

**Content freshness**
- All data, statistics, and information planned for the article must be current (**2026–2027**); flag any section where up-to-date figures must be verified before writing

**Length and focus**
- Target article length is **1,200–1,500 words** — enough to cover the topic thoroughly without rambling; do not pad sections to hit a higher word count
- The outline must stay tightly focused on the **primary search intent**; do not add tangential H2s that dilute the main topic
- Estimated word counts per section should add up to the 1,200–1,500 word target

**Readability**
- Instruct writers to keep paragraphs to **3–4 sentences maximum** and sentences concise — avoid dense walls of text
- Prefer **short, scannable formats** (bullet lists, numbered steps) for procedural or comparative content
- For **tables**: keep cell content brief (a word, short phrase, or single number per cell); do not write full sentences inside table cells — tables with heavy text do not render well on mobile

---

### SEO & Quality Checklist

Run a quick self-check before presenting the outline. Each item should be satisfied:

**Content Quality (Google Helpful Content)**
- [ ] Outline goes beyond what competitors cover — original angle or unique depth exists
- [ ] Each section serves the reader's goal, not just keyword coverage
- [ ] Article would leave a reader feeling satisfied — no need to search again
- [ ] No section exists solely to inflate word count
- [ ] All data, statistics, and information referenced in the outline are current (2026–2027); flag any section relying on outdated sources or where up-to-date figures must be verified before writing

**E-E-A-T Signals**
- [ ] At least one section demonstrates first-hand experience or expertise
- [ ] External link opportunities point to authoritative sources (not social media or low-quality sites)
- [ ] Author credentials or site authority can be signaled (byline, About section, etc.)

**Search Intent Alignment**
- [ ] H1 title matches the primary search intent
- [ ] Introduction addresses what the user is actually trying to accomplish
- [ ] CTA matches the user's likely next step after reading

**Structure & UX**
- [ ] Heading hierarchy is logical (H1 → H2 → H3 only when needed)
- [ ] Format choices (list, table, paragraph) match the content type
- [ ] FAQs address real follow-up questions, not invented ones

**On-Page SEO**
- [ ] Main keyword appears naturally in H1 and at least 2 H2s
- [ ] Meta description is within 140–160 characters and compelling
- [ ] Internal and external link opportunities are identified where relevant

If any item fails, revise the outline before presenting.

---

## Outline Presentation

Present the complete outline clearly using the format above.

Then append this block:

```
RESEARCH SUMMARY
================
Keyword: [keyword]
Language / Location: [e.g., Vietnamese / Vietnam]
Search intent: [Informational / Commercial Research / etc.]

Competitors analyzed:
  1. [URL] — [1-line summary of their angle]
  2. [URL] — [1-line summary]
  3. [URL] — [1-line summary]
  (up to 5)

Excluded competitors:
  - [URL] — [reason, e.g., "social platform"]
  - [URL] — [reason]

Key differentiation opportunities vs. competitors:
  [1–2 sentences on what this outline does that competitors don't]

Other concerns:
  [Missing data, ambiguous keyword intent, scope questions, etc.]

⛔ The article has NOT been written. Awaiting your feedback on this outline before proceeding.
```

**Do not begin writing the article under any circumstances until the user explicitly gives permission.**