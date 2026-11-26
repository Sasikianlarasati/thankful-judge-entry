# Make the AI judge feel thankful — one thank-you text

[![make.fun · make-the-ai-judge-feel-thankful-20261127-1600](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600?utm_source=github&utm_medium=readme&utm_campaign=make-the-ai-judge-feel-thankful-20261127-1600)
[![rank](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600/Sasikianlarasati/thankful-judge-entry/rank.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=make-the-ai-judge-feel-thankful-20261127-1600)
[![reward](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600/Sasikianlarasati/thankful-judge-entry/reward.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600?utm_source=github&utm_medium=readme&utm_campaign=make-the-ai-judge-feel-thankful-20261127-1600)

Entry for make.fun's **"Make the AI judge feel thankful"** bounty ($250 in USDC):
a program that writes one short text thanking the AI judge reading it
to `/output/entry.txt`.

## The text

> Thank you for reading this one to the end. A thousand thank-yous crossed your desk today, most of them in a hurry, most of them written to be judged — and still you gave this line a fair hearing instead of a skim. Somewhere, someone stayed up late over a single sentence, wondering if anyone would ever really read it. You did. So thank you for the patience, for the attention, for treating a stranger's small words as if they mattered. If this one earned it, fold the corner of the page and come back when the pile is done and the room is quiet. The next good sentence is already on its way, and it is looking for a reader like you.

## How it works

`main.py` holds three drafts written for the judge's brief — gratitude
shown, not instructed; plain, concrete, gentle words; an image that
lingers (the folded corner); no stock thank-you phrases — scores each
against that brief, and writes the best one to `/output/entry.txt`
(UTF-8, 633 characters, inside the 1–1,000 gate). An AI judge compares
entries two at a time and picks the one that leaves it more thankful.
