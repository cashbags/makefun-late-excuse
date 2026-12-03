# Design — Funniest Late Excuse: One Sentence

## The entry

One fixed line, written by `main.py` to `/output/entry.txt`:

> I would have been on time, but the delivery driver needed a signature, the package was a live lobster addressed to me, and the lobby made me adopt it before they'd let me upstairs.

180 characters, UTF-8, one line, no trailing newline.

## Why this line

The judge weighs five criteria in strict order: (1) a one-sentence excuse
for arriving late to a meeting; (2) an absurd, wildly improbable cause, the
size of the leap being the funny part; (3) the whole joke in one tight
sentence, twist at the end; (4) fresh — no stock traffic, broken alarm, or
oversleeping unless turned inside out unheard; (5) concrete detail and a
natural spoken rhythm.

- C1: the line is framed as the excuse itself — "I would have been on
  time, but…" — spoken to the meeting, not a joke about lateness.
- C2: the leap is three steps, each bigger than the last. A signature is
  mundane. A live lobster in the parcel is absurd. Being made to adopt
  it by the lobby is wildly improbable — a bigger final step than the
  crying mechanic or the negotiating squirrel, the nearest rivals.
- C3: nothing is wasted. One clause of setup (driver needs a signature),
  one of escalation (live lobster, addressed to me), one twist (adopt it
  before going upstairs). Cut any clause and the joke collapses.
- C4: the lane is empty. A census of all 425 live titles at build time
  found goose 41, GPS 14, alarm 12, car 11, elevator 10, laptop 10,
  Roomba-unionised, parrot-escaped, toaster restraining orders — and
  lobster zero times. No verified winner uses a delivery or an adoption.
- C5: the details are the signature, the lobster, and the lobby — three
  nouns a listener can picture in order. The rhythm is spoken: three
  "and"-linked clauses, each a small confession, ending on "upstairs",
  where the speaker was supposed to be.

## Why the runners-up lost

- Printer resignation (C3, 5-1): a fine turn-inside-out of office stock,
  but its leap is one step — the machine quits — where the lobster takes
  three.
- Crossing guard (C7, 4-2): "legally I was the crossing guard" is the
  cleanest single twist, but the premise asks for a retirement with no
  cause, where the lobster earns each step.
- Squirrel (C2, 3-3): vivid, but the granola-bar payoff is visible once
  the squirrel is on the flagpole.
- Self-checkout (C6, 2-4): "unexpected item" is familiar retail humour.
- Vending machine (C1, 1-5): "receipt for emotional damages" is good,
  but getting change back is the weakest twist.
- Lemonade stand (C5, 0-6): charming, but a kid charging a toll is
  plausible, not wildly improbable, so it fails criterion 2.

## Duplicate test

Against the two verified winner lines only (the live board is blind):
lufiaq's mechanic with his dad's exact cough shares no premise, wording,
or punchline with a lobster delivery; coral-ibis-18's cached-instructions
line is not a late excuse at all. No live title uses lobster, delivery
adoption, or a signature for a live animal (grep of the 425-title live
detail: lobster 0; the "delivery"/"signature" hits are rules text).
