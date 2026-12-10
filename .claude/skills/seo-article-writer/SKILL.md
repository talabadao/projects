---
name: seo-article-writer
description: "Write a finished, SEO-optimized article (for both Google Search and AI Search engines like Perplexity, ChatGPT Search, and Google AI Overviews) from a structured outline and the Brand Guidelines in the Claude Project. Use this skill whenever the user has an outline (or content brief) and asks to draft, write, produce, or generate the actual article — phrases like \"write the article from this outline\", \"turn this outline into a post\", \"draft the blog from the brief\", \"write the post for [keyword]\", or anything that asks for finished prose given an outline. Especially relevant inside a Claude Project with Brand Guidelines, since the skill applies brand voice, audience, and content rules from the Project to a generic writing workflow. Pairs naturally with the seo-outline-creator skill, which produces the outline that this skill then writes from."
---

# SEO Article Writer

This skill takes a finished article outline and the Brand Guidelines, and produces a complete article optimized for Google Search **and** AI Search engines (Perplexity, ChatGPT Search, Google AI Overviews, Claude with web search).

The output is a single `.md` file with YAML frontmatter for SEO metadata, ready to paste into a CMS or static site generator.

## Inputs to confirm before starting

You need:
- **The outline** — full structured outline including title, meta description, intent, sections, word counts, internal/external link guidance. If the outline is missing key parts (e.g. word counts, intent), ask before drafting.
- **Brand Guidelines** — must be visible in the Project context. If they aren't, stop and ask the user to add them.
- *(Optional)* Final word count target if it differs from the outline
- *(Optional)* Language confirmation if the outline is in one language but the Project audience is in another

If the outline is very long (target word count >2000), ask the user whether to draft in section batches or one pass. Long single-pass drafts can lose voice consistency and quality near the end.

---

## Step 0 — Read everything carefully

Before writing a single sentence, fully read:

1. **The Brand Guidelines**. Extract and keep in working memory:
   - Brand voice attributes (e.g. "warm but expert", "no-nonsense", "playful but precise")
   - Audience: who they are, what they know, what they don't, regional spelling/locale
   - Products/services and exact names (don't paraphrase brand names or product names)
   - Internal linking conventions (which pages link to which, anchor text style)
   - Content rules and off-limits topics
   - Required disclaimers, legal notes, or compliance language
   - Anything labeled "do" or "don't" lists

2. **The outline**. For each section, internalize:
   - Title, H2, H3 hierarchy — write exactly these, in this order
   - Summary and main ideas for each section — these are the content scope, don't drift
   - Estimated word counts — target within ±10%
   - Format directives (paragraph / bullet / numbered list / table) — follow them
   - Internal and external link directives — honor them
   - Image placeholders — insert as markdown image syntax with a meaningful alt text and the description in the alt or a comment
   - Any flagged sections (YMYL, requires-expert-review) — handle with care

3. **Identify the primary search intent** from the outline (Informational / Commercial Research / etc.). The writing register changes based on intent: informational reads like an expert explanation, commercial reads like an honest advisor weighing options.

---

## Step 1 — Internalize brand voice and audience

Before drafting, write a short internal voice brief (don't include in the article output) along these axes, drawn from the Brand Guidelines:
- Three voice adjectives that should be felt in every paragraph
- Three things this brand would never say or do in writing
- The reading level / expertise level of the target reader
- Regional spelling: US English, UK English, Vietnamese (which dialect/register), etc.
- Industry terminology the audience knows (use it) vs. terminology that needs definition

Use this brief to calibrate every section.

---

## Step 2 — Draft the article section by section

Follow the outline exactly. Do not add sections, remove sections, or reorder. Do not invent H2s or H3s that aren't in the outline.

For each section:

1. Open with the **direct answer or main point** in the first 1–2 sentences. AI search engines extract the opening of each section as the answer chunk — don't bury it.
2. Develop the main ideas listed in the outline, in roughly the order given (reorder only if logic demands it).
3. Hit the format directive (paragraph, bulleted list, numbered list, table).
4. Stay within ±10% of the section's estimated word count.
5. Include internal/external links exactly where the outline specifies them, using natural anchor text (not "click here", not the bare URL).
6. Use real specifics: numbers, dates, place names, brand names, examples. Vague writing is the AI-tell that hurts both search ranking and reader trust.

### Article components and how to handle each

**Title (H1)** — Use the outline's title verbatim unless the outline says "suggest a title", in which case write one ~50–60 chars that puts the main keyword near the front, summarizes the article, and avoids clickbait.

**Meta description** — Use the outline's verbatim. 140–160 characters, includes the main keyword, ends with a soft CTA where natural.

**Introduction** — 100–150 words. Open with the reader's question or situation, not the keyword. Establish what the article will help them do/decide/understand. Avoid "In this article we will discuss…" — show, don't announce.

**H2 sections (and H3 subsections)** — As above. Each H2 should feel like it could stand on its own as a useful answer.

**Conclusion** — 80–120 words. Synthesize the practical takeaway, then deliver the CTA from the outline. Don't restate what was covered ("In conclusion, we have learned…"). End with action.

**FAQs** — 5–7 questions, each answer 50–75 words, in plain prose paragraphs (not bullets). Each answer should be self-contained so an AI search engine can extract it as a clean snippet.

---

## Step 3 — Writing standards (apply throughout)

These rules apply to **every paragraph**. Self-check before finalizing.

### Voice and tone

- **Reflect the brand voice** captured in Step 1. If the brand is warm, no stiff corporate sentences. If the brand is precise, no fuzzy generalizations.
- **Speak like an expert** — confident assertions, real specifics, no over-hedging ("it might be", "some people say", "in many cases" without basis). When uncertain, attribute the uncertainty to a real source.
- **Use the right lingo and spelling** — match the audience's region (US/UK/AU English, regional Vietnamese), and use industry-correct terminology. Define jargon only when the audience genuinely wouldn't know it.

### The 5C's

**Concise**
- Prefer simple words over complex ones (use "use" not "utilize", "help" not "facilitate", "show" not "demonstrate" — unless the brand voice specifically calls for the longer form).
- Cut filler: "in order to" → "to", "due to the fact that" → "because", "at this point in time" → "now".
- Avoid unnecessary adverbs (especially "very", "really", "actually", "basically", "quite").
- Keep important words close together — don't pad the subject and verb with long modifying clauses.

**Coherent**
- Place related words near each other in the sentence.
- Introduce the subject early in the sentence; don't make the reader wait.
- One idea per sentence as a default; split when a sentence grows past ~25 words.

**Confident**
- Use active voice and strong verbs. "Booking opens Tuesday" beats "Bookings will be opened on Tuesday".
- Make clear assertions. Cut "I think", "we believe", "it could be argued" unless explicitly asserting opinion or uncertainty.

**Contextual**
- Each paragraph starts with its main point (topic sentence).
- Use modifiers to clarify nouns where ambiguity would otherwise force the reader to back-track.
- End sentences on the most important word when you can — readers' attention peaks at sentence ends.
- Maintain coherent flow between paragraphs: each paragraph should follow logically from the previous one's idea.

**Clear**
- Write what the audience can read at their level. If the audience is general consumers, no PhD-thesis sentences.
- Prefer concrete over abstract: "12-minute walk from the metro" beats "convenient transit access".

### Word choice

- **Add synonyms / semantic variety**: don't repeat the main keyword in every paragraph. Use related terms, synonyms, and pronouns. This is better for both Google's NLP understanding and reader experience. For example, if the keyword is "Hanoi street food", rotate with "the city's roadside eats", "local Hanoi dishes", "what to eat from sidewalk vendors", etc.
- **Minimize adjectives and adverbs**. Cut every adjective and adverb that doesn't change the meaning of its sentence. "The hotel" usually beats "the beautiful hotel". "She arrived" usually beats "She quickly arrived".
- **When you do use an adjective, make it specific and non-cliché**. Avoid the AI-cliché adjective set: *comprehensive, robust, seamless, cutting-edge, world-class, innovative, transformative, vibrant, bustling, charming, picturesque, must-visit, ultimate, perfect, amazing, incredible, stunning*. Replace with concrete observation: not "stunning views" → "you can see Cát Bà island on a clear day".
- **Apply conceptual diversity** — cover the topic from multiple angles (practical, emotional, comparative, historical) rather than circling the same idea in different words.

### NLP-friendly and AI-search-friendly construction

AI search engines extract content in chunks. Writing that's easy for an AI to extract and cite is also writing that's easy for humans to scan and trust.

- **Subject-verb-object** structure as default. Avoid complex nested clauses.
- **Topic sentence first** in every paragraph.
- **Direct answer near the top** of every H2 section.
- **Consistent terminology** — don't switch between "customer / client / user / guest" inside the same article unless the brand voice distinguishes them.
- **Clear entity references** — name brands, places, products, and dates explicitly. "Booking opens November 1" beats "Booking opens soon". "The Sofitel Metropole" beats "the hotel".
- **Self-contained, quotable sentences** — write sentences that hold up when lifted out of context. Avoid pronouns whose antecedents are two paragraphs back.
- **Parallel structure** in lists. If the first bullet is a verb phrase, all bullets are verb phrases.
- **Attribute claims** — when citing a statistic or expert claim, name the source inline ("according to the Vietnam National Administration of Tourism's 2024 report…"). AI engines reward attribution; readers trust it.

### Content principles

- **Enhance content relevance** — every paragraph should connect back to the article's main promise (the title's implied question). Cut anything that doesn't.
- **Information responsiveness** — answer the reader's likely follow-up question in the next sentence or section. Don't make them search again.
- **Practical and actionable** — when the section is how-to or advisory, give the reader something they can do, decide, or book. Vague encouragement is filler.

### Hard punctuation rules

- **Do NOT use em dashes (—) anywhere in the article body.** Replace with: a comma, a colon, parentheses, or split into two sentences with a period. (Example: "The hotel — built in 1901 — is the city's oldest" becomes "The hotel, built in 1901, is the city's oldest" or "The hotel is the city's oldest. It was built in 1901.")
- **Do NOT use semicolons (;) anywhere in the article body.** Replace with: a period (two sentences), a comma plus coordinating conjunction (and, but, so, yet), or a colon if introducing a list or explanation. (Example: "Book early; rooms sell out by April" becomes "Book early. Rooms sell out by April." or "Book early, because rooms sell out by April.")
- These rules apply to the **article body only** — they don't apply to YAML frontmatter, code blocks, or quoted text from external sources.

### Anti-patterns to avoid (AI tells)

- Sentence openers: *"In today's fast-paced world"*, *"In this article, we will…"*, *"It's important to note that…"*, *"Whether you're a beginner or an expert…"*
- Verbs: *delve into, unlock, navigate the landscape, embark on a journey, dive deep*
- Adjective clichés: see the list above under Word Choice
- Closing patterns: *"In conclusion"*, *"Ultimately"*, *"At the end of the day"*, *"By following these tips…"*
- Hedge stacks: *"It's worth noting that some people may find that, in certain situations…"*

---

## Step 4 — Quality checklist (E-E-A-T + Helpful Content)

Run through this before producing the final file. If any answer is "no", revise.

**Adherence to inputs**
- [ ] Every H2 and H3 from the outline is present, in order, with no additions or omissions
- [ ] Each section is within ±10% of its outline word count
- [ ] Format directives (paragraph / bullet / table) match the outline
- [ ] All internal links specified in the outline are placed, with natural anchor text
- [ ] All external links specified in the outline are placed, pointing to authoritative sources

**E-E-A-T**
- [ ] Experience or expertise shows through specifics, not claims about expertise
- [ ] Factual claims are sourced inline or attributed
- [ ] No medical, legal, or financial advice in sections the brand isn't qualified to give

**Helpful Content principles**
- [ ] The article delivers what the title promises
- [ ] A reader could bookmark, share, or recommend this
- [ ] It reduces (not increases) the reader's need to search again
- [ ] The article would still be useful if Google Search did not exist

**Brand voice**
- [ ] The three voice adjectives from Step 1 are felt throughout
- [ ] None of the three "would never say" patterns appear
- [ ] Regional spelling is consistent
- [ ] Terminology is consistent (no client/customer/user drift)

**Hard punctuation rules**
- [ ] Zero em dashes (—) in the body
- [ ] Zero semicolons (;) in the body

**AI-search readiness**
- [ ] Each H2 opens with a direct, self-contained answer sentence
- [ ] Entities (places, brands, dates, numbers) are named, not gestured at
- [ ] FAQ answers stand alone as snippet-ready paragraphs

---

## Step 5 — Output as a Markdown file

Write the article to `/mnt/user-data/outputs/{slug}.md` and present it via `present_files`. The slug is derived from the title (lowercased, hyphenated, no special chars).

Use this file structure:

```markdown
---
title: "The article H1 title"
meta_description: "The 140–160 character meta description from the outline."
main_keyword: "the target keyword"
slug: "the-article-slug"
language: "vi-VN" or "en-US" etc.
word_count: actual number
---

# The article H1 title

[Introduction paragraph]

## First H2 section title

[Section body]

### H3 subsection title (only if outline has H3)

[Subsection body]

## Next H2 section title

[Section body]

[... repeat for all H2s ...]

## Conclusion

[Conclusion paragraph ending with CTA, linked appropriately]

## Frequently Asked Questions

### Question one phrased exactly as a reader would ask it?

[35–50 word answer in plain prose]

### Question two?

[35–50 word answer]

[... 5–7 FAQs total ...]
```

After the file, in chat, deliver a short handoff note (3–6 lines max):
- Final word count vs. target
- Any sections you flagged for human review (YMYL, missing data, expert verification needed)
- Any outline directives you couldn't fully honor and why

Do not summarize the article itself in chat — the file is the article.

---

## Behavioral rules (don't violate these)

- **Follow the outline exactly.** No added sections, no removed sections, no reordering. If the outline has a clear flaw, raise it once before writing and proceed only after the user decides.
- **Brand Guidelines override generic writing advice.** If the brand voice conflicts with a 5C principle or a "do/don't" in this skill, follow the brand. Note any conflict in the handoff note.
- **Do not invent facts, statistics, dates, prices, or quotes.** If the outline implies a factual claim and you don't have a verified source, either flag it for the user (in the handoff note) or use a placeholder like `[STAT NEEDED: ...]` so the user can fill it in.
- **Do not insert internal or external links the outline didn't specify.** Linking discipline is a brand and SEO concern, not a writer's improvisation.
- **Don't write the article in chat first then save to file.** Write directly to the file. The chat handoff is a short note, not the article.
- **Self-check punctuation rules before finalizing.** Em dashes and semicolons are easy to slip in. Search the draft text for `—` and `;` and replace before saving.