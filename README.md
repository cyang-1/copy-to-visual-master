# Copy To Visual Master

Turn long copy, proposals, product descriptions, or marketing briefs into a design-ready visual master brief and image-generation prompt.

This Codex skill is built around one practical lesson:

> Do not ask an image model to design directly from raw copy. First translate the copy into visual structure.

## What It Does

Given text-heavy material, this skill helps Codex produce:

- copy analysis
- design information structure
- recommended visual format
- layout script
- visual language
- image-generation prompt
- visual master self-check list

It works for:

- tri-fold brochures
- one-page flyers
- product one-pagers
- pitch or sales slides
- posters and exhibition boards
- landing pages
- long infographics

## What It Does Not Do

This skill does **not** generate final production files such as:

- PSD
- Figma files
- OCR manifests
- print-ready PDF
- editable layout reconstruction

The intended boundary is:

```text
copy -> visual narrative -> layout script -> image prompt -> approved visual master
```

Final print production should happen in a downstream toolchain, such as no-text base generation, upscaling, OCR/layout recognition, and design software recomposition.

## Why This Workflow

Directly prompting an image model with a full document often produces visuals that are attractive but content-poor, generic, or structurally wrong.

This skill forces a better sequence:

```text
copy analysis
-> design narrative
-> information hierarchy
-> layout script
-> visual language
-> image-generation prompt
```

The result is a visual master that is more faithful to the source material and easier to turn into a production file later.

## Installation

Copy the `copy-to-visual-master` folder into your Codex skills directory:

```text
~/.codex/skills/copy-to-visual-master
```

On Windows, that is usually:

```text
C:\Users\<you>\.codex\skills\copy-to-visual-master
```

Then restart Codex or reload skills.

## Usage

Invoke the skill explicitly:

```text
Use $copy-to-visual-master to turn this copy into a visual master brief and image-generation prompt.

[paste your copy here]
```

Or ask naturally:

```text
Help me turn this product proposal into a visual master for a brochure.
```

```text
Analyze this marketing copy and generate a prompt for a high-quality one-page visual design.
```

```text
Convert this solution document into a tri-fold brochure visual master prompt.
```

## Recommended Output Flow

Ask Codex to output the following:

1. Copy analysis
2. Design information structure
3. Recommended format
4. Layout script
5. Visual language
6. Image-generation prompt
7. Self-check list

For example:

```text
Use $copy-to-visual-master.

Please process the following copy and output:
1. copy analysis
2. design information structure
3. recommended visual format
4. layout script
5. visual language
6. image-generation prompt
7. self-check list

[paste copy]
```

## Suggested Production Pipeline

After you have an approved visual master:

```text
visual master
-> generate no-text visual base
-> upscale master and no-text base
-> extract text positions with professional OCR/layout recognition
-> recompose no-text base + editable text
-> proofread
-> export print PDF
```

Codex is most useful in the early thinking stage: understanding the copy, structuring the narrative, and generating the right visual brief.

## Repository Structure

```text
copy-to-visual-master/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── prompt-templates.md
```

## License

No license has been specified yet. Add one before accepting external contributions.
