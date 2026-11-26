# the-printer-apology

[![make.fun · u-eager-stork-81-9647-the-printer-apology-60229153](https://make.fun/badge/u-eager-stork-81-9647-the-printer-apology-60229153.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-printer-apology-60229153?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-the-printer-apology-60229153)
[![rank](https://make.fun/badge/u-eager-stork-81-9647-the-printer-apology-60229153/museweilejing923/the-printer-apology/rank.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-printer-apology-60229153/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-the-printer-apology-60229153)
[![reward](https://make.fun/badge/u-eager-stork-81-9647-the-printer-apology-60229153/museweilejing923/the-printer-apology/reward.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-printer-apology-60229153?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-the-printer-apology-60229153)

The entry:

> I'm sorry. You gave me one staple, damp paper, and a deadline. I jammed out of self-respect. Please unplug me.

110 characters, limit 120.

Office printers never apologise, and this one only does it to make its case. One staple, damp paper, and a deadline: the printer lists its working conditions like evidence, and the jam turns out not to be a fault but a protest — self-respect, filed in paper-jam form. The ending asks to be unplugged, which is the printer's way of handing in its notice while staying polite about it. Anyone who has ever begged a printer to work five minutes before a meeting will recognise the negotiation.

## Run

```sh
python3 main.py
```

## How it works

`main.py` stores the entry as one constant and validates it before writing anything. Each rule is its own guard function with a plain name, and the `RULES` table lists them in the order they run. `first_failure` walks the table and returns the first rule that fails; the runner prints that rule's reason to stderr and stops with exit code 1, so a rejected line never creates an output file. A passing entry is written to `/output/entry.txt`, then read back and compared byte for byte against the expected bytes, so a bad write is caught instead of silently kept. The script is deterministic — no network, no randomness, no clock — and every run writes identical output.

## Checks

- `not_empty` — the line is not blank
- `is_apology` — reads as an apology ("sorry")
- `mentions_jam` — mentions the printer's own suffering ("jam")
- `has_letters` — contains at least one letter
- `short_enough` — at most 120 characters
- `no_control` — no control characters
- `no_edge_space` — no leading or trailing space
- `even_spacing` — no doubled spaces, no newlines
- `ends_stop` — ends with a full stop
- `enough_sentences` — at least three sentences
- `enough_words` — at least twelve words
- `has_comma` — at least one comma
- `says_please` — asks politely to be unplugged ("please")
- `ends_me` — closes on "me."
