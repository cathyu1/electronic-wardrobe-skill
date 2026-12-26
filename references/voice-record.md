# Voice wear recording

Let the user log what they wore by speaking one sentence, for example
"today I wore the pink sweater with jeans", instead of tapping items.

## Flow

- Entry points in the today view, the history/records area, and the add
  menu.
- Transcribe speech with the platform's speech recognition when
  available; always provide a typing fallback when the microphone or
  recognition is unavailable, and say so plainly.
- Parse the sentence for date (today, yesterday), occasion, and item
  descriptions, then fuzzy-match descriptions against wardrobe items by
  name, color, and category.
- Show matched items for the user to confirm or correct before saving.
  When several items match equally, list the candidates with reasons and
  let the user pick. When nothing matches, say so honestly instead of
  guessing.
- Never save a wear log without the user's confirmation.

Wear history feeds repeat rules, the declutter report, and gap analysis,
so easy logging improves every other feature.
