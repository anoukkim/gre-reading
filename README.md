# GRE writing: daily shadow

A phone-first reader for GRE Analytical Writing practice. Each day adds one argumentative article,
labelled by structure (intro, thesis, reasons, examples, other side, conclusion), with sentences to
shadow and a GRE Issue prompt to write on.

Live at https://anoukkim.github.io/gre-reading/

## Adding a day
1. Add `data/YYYY-MM-DD.json` in the same shape as an existing day.
2. Add `{date, theme, title, source}` to `data/index.json`.

Full article text is only included when its licence allows republishing (e.g. The Conversation,
CC BY-ND 4.0): text stays word-for-word, with the author, source link and licence credited.
Structure labels sit alongside the text, never inside it.
