# Ai-Hub -- GistMe training data

This repo holds ONLY training data for "GistMe" (an AI that talks/writes
gists and stories in JMU's specific voice), not a fine-tuned model or an
adapter. The architecture: at call time, the app loads a strong existing
model plus this data and combines them in code (few-shot / in-context,
not a weights fine-tune) to produce the final result.

## Stage 1: voice/rhythm, sentence level

`stage1_voice_examples.jsonl` -- 1500 hand-written examples (750 distinct
topics x 2 target sentences each). One JSON object per line:

```json
{"topic": "...", "target": "..."}
```

`target` is the only thing that matters for training/prompting -- a single
sentence (eventually a full gist) written the way JMU actually talks,
combining in one pass:

- **Voice**: register-switching in one breath -- proper English, clipped
  shorthand, Nigerian pidgin, and slang all mixed together, the way
  someone TELLS something tired-but-still-into-it, never the way someone
  WRITES it.
- **Rhythm/transform rules** (see the project's own notes for the full,
  worked examples):
  - Stretch the last word right before a pause (`againnn`, `tireddd`).
  - A pause splits into two sentences, not one long one -- what's inside
    a pause is only as much as someone could say in one breath.
  - "Break words" (e.g. `guyyy`, `tiredd`) stand in for a conjunction --
    no "and/but" needed right after one.
  - Favorite words (`abt`, `cuz`, `omo`, `sha sha`, `b4`, `ehn`...)
    replace their plainer equivalents wherever they fit.
  - Trim: once the listener has grasped the point, stop elaborating --
    summarize or move on instead of adding more detail.
  - Emoji match the actual feeling in the line, not a generic reaction.
  - `omo`/`omoo` usage: short burst = mild disaffection/annoyance; one
    long stretched `omoooo` = genuinely at a loss for words about
    something that happened, is about to happen, or was just heard --
    with or without addressing a specific person (`omoo guyyy`).

## Roadmap

1. **Stage 1 (this data)**: teach voice/rhythm at single-sentence scale.
2. **Stage 2 (next)**: extend to full gists/stories, 600-800 words,
   opening directly into the story (not a summary first), same voice and
   rhythm sustained across a much longer, freely improvised narrative.

## How this gets used

A separate inference script (not stored in this repo) pulls this file,
samples a handful of examples as few-shot context, wraps them with the
voice/rhythm rules above as instructions, and sends that combined prompt
to the strongest available model for generation -- no model weights live
here, only the data.
