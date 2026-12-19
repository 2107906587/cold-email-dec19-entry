# The Cold-Email Subject Line Formula

One reusable fill-in subject-line formula, plus one filled example,
under 40 words total — built to get a busy stranger to open a cold
email.

## The entry

> Formula: [Peer]: [specific result] in [timeframe] — same for [their company]? [Low-friction ask]
> Example: Acme: 23% fewer returns in 30 days — same for Northwind? Want the 2-min teardown?

## Why it works

- **Peer proof first.** A named company like the reader's borrows
  credibility instantly; no adjectives, no logo wall, no "trusted by
  leading brands" fluff.
- **A measured result, not a promise.** "23% fewer returns" is a number
  the reader can compare against their own baseline. Vague claims
  ("boost growth", "save time") carry no information because every
  sender makes them.
- **A bounded timeframe.** "In 30 days" makes the claim checkable and
  implies the change is small enough to ship fast, lowering the
  perceived cost before the email is even opened.
- **The reader's company by name.** The `[their company]` slot proves
  minimal homework and turns someone else's case study into a direct
  question about the reader's own business.
- **A low-friction, timed ask.** "Want the 2-min teardown?" names the
  exact cost of the next step, offers an artifact instead of a
  meeting, and can be answered yes/no from the inbox preview.
- **Reusable by construction.** Four bracketed slots — peer, result,
  timeframe, company — plus the ask. Swap the fillings for any
  industry; the fixed words keep the grammar and the scan order
  (proof → personal question → tiny ask) intact.

The entry is 187 characters and 29 words, inside both the 1–280
character gate and the under-40-words limit, with headroom for longer
company names when reused.

## How to run

```bash
python3 main.py
```

This writes the entry to `/output/entry.txt` (falling back to
`./entry.txt` if that directory is not writable) and prints the path,
the character and word counts, and the entry text.
