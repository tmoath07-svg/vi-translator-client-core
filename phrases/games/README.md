# Bundled game phrase packs

Game phrase packs are compiled into the shared core so a small set of translations can be used
immediately, including before the first online layout sync.

Current format:

- Path: `phrases/games/<game-id>/<language-code>.json`
- Content: a JSON object mapping the English phrase template to its translation.
- Controller buttons use numbered placeholders such as `{1}` and `{2}`; the phrasebook restores
  the actual controller icons in the translated sentence.
- Matching ignores case and punctuation and permits a conservative OCR-tolerant match. Keep
  phrases distinct enough that a near-match cannot select the wrong instruction.

The initial `gta6/ar.json` file is a starter pack of generic gameplay prompts, not a complete or
official game transcript. Add only translations that have been checked by a fluent Arabic reviewer.
Reviewed translations in the user's translation memory continue to take precedence; unknown phrases
continue through the configured translation service.
