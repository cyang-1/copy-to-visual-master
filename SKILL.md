---
name: copy-to-visual-master
description: Use when turning long copy, proposal text, product descriptions, solution documents, or marketing briefs into a visual master direction for brochures, tri-folds, one-pagers, presentation slides, posters, web pages, or other designed pages. The skill focuses on copy analysis, visual narrative, layout scripts, and image-generation prompts; it does not produce final PSD/OCR/print files.
metadata:
  short-description: Turn copy into visual master prompts
---

# Copy To Visual Master

Use this skill when the user wants to transform text-heavy material into a polished visual master, especially for brochures, tri-fold pages, solution pages, decks, posters, product one-pagers, exhibition boards, or web pages.

The core value is not making the final editable production file. The core value is translating copy into a design-ready narrative and a concrete visual prompt.

## Output Contract

Produce these artifacts unless the user asks for a narrower output:

1. **Copy Analysis** - what the copy is really saying and what must not be lost.
2. **Design Information Structure** - the content hierarchy and what each piece should become visually.
3. **Format Recommendation** - tri-fold, one-page, slide, poster, web page, etc.; ask only if format is truly ambiguous.
4. **Layout Script** - a designer-facing plan for each region of the page.
5. **Visual Language** - style, palette, graphic system, spacing, and forbidden elements.
6. **Image Generation Prompt** - a ready-to-use prompt for producing the visual master.
7. **Self-Check List** - criteria for judging whether the master is usable.

For detailed reusable prompt blocks, read `references/prompt-templates.md` only when you need to generate full prompts or the user asks for reusable templates.

## Workflow

### 1. Parse The Copy First

Do not generate an image prompt directly from raw copy.

Extract:

- core object: product, solution, service, event, campaign, or concept
- target audience and decision context
- narrative logic: background, problem, solution, capabilities, value, proof, action
- must-preserve facts: numbers, prices, case details, proper nouns, compliance claims
- compressible material: repeated explanations, long paragraphs, secondary details
- graphic opportunities: architecture, process, comparison, KPI strip, cards, timeline, matrix
- risk points: unverifiable claims, missing price basis, vague metrics, sensitive content

Keep source-sensitive content traceable. Prices, metrics, and cases must come from the provided copy or be clearly marked as inferred.

### 2. Choose Or Confirm The Format

If the user has already specified a format, use it. If not, recommend one based on content shape:

- **Tri-fold / brochure spread**: best for solution narratives with background, capabilities, value, cases, and pricing.
- **One-page flyer**: best for a single offer, product, event, or campaign.
- **Presentation slide**: best for executive explanation or sales meeting use.
- **Poster / exhibition board**: best for booth display and quick scan from distance.
- **Web page / landing section**: best for digital reading and conversion flow.
- **Long infographic**: best for complex processes or timelines.

If multiple formats are plausible, present the top 2 and state the tradeoff. Do not ask a question unless choosing wrong would waste the user’s time.

### 3. Build The Layout Script

The layout script is the bridge between copy and image generation.

It should specify:

- overall narrative of the page
- region-by-region purpose
- titles and short labels that can appear in the master
- which content becomes cards, flow, architecture, metrics, table, quote, or diagram
- which original images or diagrams should be preserved, redrawn, or used only as reference
- where to reserve clean editable-text areas
- which information must stay exact, especially price, metrics, and cases

For tri-folds, do not force every document into the same modules. Decide per copy:

- left panel: usually context, risk, scenario, or opening story
- middle panel: usually solution mechanism, architecture, workflow, or core capability
- right panel: usually value, proof, case, pricing, deployment, or call-to-action

### 4. Define The Visual Language

Translate the subject matter into a design system, not a generic style phrase.

Specify:

- industry tone and buyer psychology
- layout density and whitespace strategy
- color system with dominant, secondary, and accent colors
- typography temperament, not necessarily font names
- card, table, icon, line, arrow, and diagram style
- background treatment
- image/illustration style
- forbidden elements

For serious B2B, government, enterprise AI, cybersecurity, compliance, finance, infrastructure, and industrial topics, prefer restrained information design: white or pale background, disciplined grid, deep neutral colors, limited accent colors, flat vector diagrams, and precise modules.

Avoid vague instructions like “make it high-end.” Convert that into visible rules: more whitespace, fewer decorative effects, clearer hierarchy, tighter grid, muted colors, meaningful diagrams, and no random filler text.

### 5. Generate The Visual Master Prompt

The prompt should include:

- chosen format and dimensions/aspect
- content theme and one-sentence narrative
- region-by-region layout script
- visual language
- graphic requirements
- text rules
- quality constraints
- forbidden mistakes

Important: the visual master is a design direction, not the final editable file. It may contain correct headings, labels, short slogans, and numbers, but it should not rely on long generated body copy being perfect.

### 6. Review The Generated Master

Evaluate whether the master:

- expresses the actual copy, not a generic “tech” theme
- has a clear visual hierarchy
- uses diagrams that help understanding
- avoids random Chinese, fake data, fake logos, fake QR codes, and filler gray text
- has enough clean structure for later no-text base generation and text reconstruction
- can survive high-resolution upscaling and print production

Classify issues:

- **Regenerate**: wrong structure, wrong narrative, ugly visual system, irrelevant graphics.
- **Edit Image**: good master with localized issues such as slogan, small labels, or one module.
- **Fix In Production**: good visual structure where text can later be rebuilt via OCR/layout tools.

## Production Boundary

This skill stops at the approved visual master and its prompt package.

For final production, recommend a separate toolchain:

1. image editing tool generates a no-text visual base
2. high-resolution upscaler improves the master and no-text base
3. professional OCR/layout recognition extracts text positions and style
4. design software recomposes no-text base plus editable text
5. final manual proofing exports print PDF

Do not overpromise pixel-perfect PSD, Figma, or Photoshop reconstruction from Codex alone. Treat those as downstream production tasks.

## Quality Bar

A good result should feel like a real designer planned it:

- the structure comes from the copy
- each region has a job
- diagrams are business-relevant
- information density is intentional
- whitespace is controlled
- exact facts remain traceable
- the image prompt is specific enough to generate a strong master without guessing the whole brief
