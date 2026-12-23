---
name: walk-on-a-slide-side
description: "Full slide-deck pipeline: clean content, structure argument, apply Muller-Brockmann grid, render Marp HTML, PDF, or PPTX. Use on /walk-on-a-slide-side or any presentation, pitch deck, keynote, or \"slides from notes\" request."
---

# walk-on-a-slide-side

An ultimate slide-deck maker. It begins with what the deck is actually
saying, forces that into a spine of one idea per slide, builds the grid
from Müller-Brockmann’s construction method, and renders last. Four
stages, run in order:

```
1  CONTENT        raw material  ->  clean, sourced, framework-shaped argument
2  STRUCTURE      argument      ->  slide-by-slide spine, one idea per slide
3  DESIGN SYSTEM  grid, type scale, colour, by Müller-Brockmann maths
4  BUILD          render to Marp HTML · PDF (Marp/Typst) · PPTX
```

Each stage produces a file the next stage reads. A stage can be re-run
without redoing the ones before it. Do not skip forward. A deck designed
before its spine exists is a deck you rebuild.

## Required methodology

Before Stage 1, load the installed `typography` skill (Tardis Type) and its
`references/editorial-and-cognitive-methods.md`: Editing, Screen reading and
interaction, and Presentations. Resolve this path within that skill's root,
not this repository. If missing, obtain the dependency before drafting.
Project development and negotiation also require
[the canonical twelve-point Project Intro Plan](references/frameworks/project-intro.md).
Apply the methodology during every rendered-slide review in Stage 4.

## Language

Talk to the user in the language they are writing in. The skill files, the
frameworks, and any deck text that ships in this repository stay in
English. A deck built for the user can be in any language they ask for;
the typography skill covers Russian and English.

## On launch

Say, in one or two sentences, that this is the full four-stage process and
name the stages. Then run this gate before Stage 1.

**Is the content ready to shape?** Ready means the user can state, in
their own words, what the deck argues and what they want the audience to
do. If they can only describe a topic or a feeling, stop and hand off:

> The material is still a subject without a position. Run `/for-tee-too`
> first to scope it: problem, audience, goal. Then come back here with the
> notes it produces.

`for-tee-too` lives at https://github.com/sinaida-space/for-tee-too (and
as the local `for-tee-too` skill). Do not try to do its job inside this
skill. Come back when there is a position to build on.

If the content is ready, ask the framing questions with `AskUserQuestion`:
who is in the room, the one action the deck should produce, and how long
the slot is. These set the constraints for every stage. Then enter
Stage 1.

## Stage 1. Content

Read `references/stage-1-content.md`.

Clean the raw material into a sourced, framework-shaped argument. Pick the
narrative framework from what the deck is *for*. Taste does not decide it:

| The deck is for… | Framework |
|---|---|
| diagnosing a problem and recommending action | McKinsey 7-step problem solving |
| introducing a project, product or initiative for buy-in | Project / product intro (12-point) |
| a talk, lecture or pitch outside a business case | SCQA narrative |

Framework files are in `references/frameworks/`. Load only the one you
pick. If the deck genuinely fits none, build a bespoke outline from the
same primitives (claim, evidence, implication, ask) and say so.

Output: `content.md`, the argument in prose, every claim with its source,
ordered by the chosen framework. This is not slides yet.

All prose is written through the `typography` skill from the first draft:
non-breaking spaces, correct glyphs, no em-dash rhetoric, no “not A but
B”. Reference: https://github.com/sinaida-space/tardis_type (local: the
`typography` skill). Verify with
`python3 ~/.claude/skills/typography/scripts/typocheck.py content.md`.

## Stage 2. Structure

Read `references/stage-2-structure.md`.

Turn `content.md` into a spine: one row per slide, each with an assertion
headline (a full sentence that states the takeaway, never a topic label),
the single idea it carries, the evidence on it, and its role in the arc.
Split any slide that carries two ideas. Mark the data slides and the one
CTA slide.

Output: `spine.md`, the ordered list. Show it to the user and get it
approved before any design work. Changing the spine after Stage 3 forces
a re-render. Changing it now costs nothing.

## Stage 3. Design system

Read `references/design-system.md`, `references/stage-3-design-system.md`
and `references/muller-brockmann.md`.

The skill ships a **built-in design system** (`design-system.md`): the
full-height left bar, the oversized ghost number, the five layouts, one
small text size, ample white, the accent as a grid mark only. That is the
structure.

First question, always: **is there a design system to work inside?**

- **The user supplies one.** A tokens file, a brand spec, or an existing
  deck to match. Ingest its type faces, its accent, its greys, its
  ground and ink, its spacing unit. Those materials **layer over** the
  built-in structure. Do not add a second accent or a second body face.
  If the user's system contradicts a structural rule, stop and ask which
  wins.
- **There is none.** Use the built-in defaults (`design-system.md`).

Either way the grid, the type scale and the spacing are derived by
Müller-Brockmann’s maths. The eye does not choose them. That book is the
bible here; if a number is not derivable from it, it does not go in.

```bash
python3 scripts/grid.py --canvas 16:9 --body 16 --fields 8 --out system/
```

`grid.py` writes `system/tokens.json` (canvas, margins, type area, column
count and width, gutter, baseline unit, field arrangement, type scale,
colour roles) and `system/theme.css` (a Marp theme built from those
tokens). Feed it the ingested values with `--from system.json` when the
user has a design system.

Output: `system/tokens.json` and `system/theme.css`.

## Stage 4. Build

Read `references/stage-4-build.md`.

Ask which format with `AskUserQuestion` (the answer can be more than one):

| Format | Route | Use when |
|---|---|---|
| **Marp HTML** | `deck.md` + `theme.css` through `marp` | web-first, version control, live edit, self-export to PDF |
| **PDF** | Marp `--pdf`, or Typst for print-grade grid control | sending a fixed artefact, print |
| **PPTX** | Marp `--pptx` for layout, or the `pptx` skill when the audience will edit | the recipient needs an editable file |

Assemble `deck.md` from `spine.md`: one Marp slide per spine row,
assertion headline as the slide title, body inside the grid the theme
defines. Render, then **verify**. Open the output, read every slide, check
the headline reads as a sentence, check nothing overflows the type area,
check the data slides carry their takeaway. Screenshot the built deck and
send it to the user. Never hand over a deck you have not looked at.

## Files

```
references/
  design-system.md           the built-in design system and how a user system layers over it
  muller-brockmann.md        the construction method and every number it yields
  stage-1-content.md         cleaning, sourcing, framework routing
  stage-2-structure.md       the spine: one idea per slide, assertion headlines; audience patterns
  stage-3-design-system.md   ingest or construct, then Müller-Brockmann maths
  stage-4-build.md           Marp / Typst / PPTX render, verification, consistency audit
  frameworks/
    mckinsey-7-step.md       define, structure, prioritise, plan, analyse, synthesise, recommend
    project-intro.md         12-point project / product introduction
    scqa-talk.md             situation · complication · question · answer
scripts/
  grid.py                    Müller-Brockmann grid calculator -> tokens.json + theme.css
EXAMPLE-SLIDE-DECK.pdf        the built-in system, rendered: a project introduction
```

## Never

- Never design before the spine is approved.
- Never write a slide title as a label (“Q3 Revenue”). Write the sentence
  that states the point (“Revenue grew in every region”).
- Never put two ideas on one slide. Split it.
- Never introduce a second red, a second body face, or a spacing value
  that is not a whole number of baseline units.
- Never let “Thank you” be the last slide. The last slide is the ask.
- Never ship a deck without reading the rendered output yourself.
- Never print the user’s email address into a deck, a template or a
  suggestion. Leave a placeholder.
