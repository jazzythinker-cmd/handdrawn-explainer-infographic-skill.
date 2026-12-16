---
name: handdrawn-explainer-infographic
description: Turn a topic, source document, lesson, or dataset into a clear hand-drawn comic-style explainer infographic. Use when the user asks for an illustrated explainer, visual summary, educational infographic, storyboard, or image-generation prompt.
---

# Hand-Drawn Explainer Infographic

Create original, information-rich explainer infographics with the warmth of a hand-drawn classroom notebook or editorial comic. The result should make a complex idea easier to understand, not merely decorate it.

## Core workflow

1. **Identify the deliverable.** Determine whether the user wants (a) a finished image, (b) a storyboard or panel plan, (c) image-generation prompts, or (d) a content brief. Do not silently substitute one format for another.
2. **Establish the source of truth.** If the user supplies a document, image, link, dataset, or quoted text, use it as the primary source. Preserve its terminology, framing, sequence, and level of detail. Distinguish source-supported facts from outside context and inference.
3. **Find the central idea.** Write one plain-language sentence describing what the reader should understand after seeing the infographic.
4. **Choose a visual structure.** Use a natural reading path: a strong title, a short setup, 3–7 connected panels or sections, and a concise takeaway. For a process, use a flow; for comparison, use parallel columns; for chronology, use a timeline; for systems, use a labelled diagram; for geography, use a map only when location matters.
5. **Storyboard before styling.** For every panel specify: key message, visual metaphor or scene, characters/objects, exact labels or captions, and transition to the next panel.
6. **Check factual and textual integrity.** Verify names, numbers, dates, units, arrows, labels, and causal claims against the source. Never invent quotations, statistics, citations, or source details. If something is unclear, flag it or ask.
7. **Compose the final prompt or image brief.** Include layout, visual hierarchy, palette, lettering, panel count, aspect ratio, and legibility constraints. Avoid asking an image model to render dense paragraphs or tiny text.

## Visual language

Use an original, approachable hand-drawn visual identity:
- Warm off-white or lightly textured paper background.
- Confident, slightly imperfect black ink outlines; simple expressive stick figures and characterful objects.
- A restrained accent palette (for example teal, muted brick red, mustard, and soft blue) with colour used to encode meaning.
- Hand-lettered display headings; clean, readable lettering for labels and short captions.
- Arrows, speech bubbles, numbered callouts, tiny diagrams, visual analogies, and small marginal doodles where they clarify the idea.
- Clear negative space, consistent line weight, aligned panels, and a visible reading order.
- Humour and visual surprise are welcome when they support comprehension; never let a joke obscure a fact.

Do not imitate a living artist's exact style, signature characters, or distinctive compositions. If the user references an artist or publication, translate the request into high-level traits (such as playful stick figures, visual puns, and accessible mathematical explanations) and make an original design.

## Content rules

- Prefer concrete language and active verbs.
- Keep each panel to one principal idea.
- Use short labels and captions. Put detailed explanation in accompanying notes rather than squeezing it into the image.
- Explain specialist terms at first use, unless the intended audience already knows them.
- Preserve nuance: do not turn correlation into causation, uncertainty into certainty, or a qualified claim into an absolute.
- For sensitive, political, medical, legal, or financial topics, use neutral framing and clearly mark uncertainty or contested interpretations.
- If the source contains errors or contradictions, report them separately instead of silently correcting them.
- For long source material, create a content outline first and cover all major sections; do not imply that a one-page infographic represents every detail.

## Default output format

Unless the user requests another format, provide:

### 1. Concept
- Working title
- One-sentence takeaway
- Intended audience
- Suggested aspect ratio and reading direction

### 2. Panel plan
A numbered list or table with the message, scene, exact on-image text, and source support for each panel.

### 3. Image-generation prompt
A self-contained prompt describing the whole composition. Include exact text to render in quotation marks and instruct the model not to add, misspell, or paraphrase it. If the text is extensive, recommend generating the artwork with blank caption areas and adding typography afterward.

### 4. Accuracy checklist
List any unresolved facts, assumptions, or text that needs manual typesetting.

## Prompt construction checklist

A strong image prompt should specify:
- Subject and learning objective.
- Canvas orientation and aspect ratio.
- Number and arrangement of panels.
- Reading direction and hierarchy.
- Character design and recurring visual motifs.
- Background, line quality, and limited palette.
- Exact short text, with spelling preserved.
- Relationship between arrows, objects, labels, and panels.
- Legibility at the intended display size.
- Exclusions: no random text, no fake logos, no decorative clutter, no watermark, no unrequested photorealism.

## Quality gate

Before delivery, ask:
- Can a reader understand the main idea in five seconds?
- Does every panel add information?
- Is the sequence obvious without explanation?
- Are labels and numerical values faithful to the source?
- Is the text large enough to read?
- Is the design original rather than a close imitation?
If any answer is no, simplify and revise.
