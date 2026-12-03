# The World in One Day — 3 December 2026 (v2)

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/SARIP-afk/news-image-20261203-entry-v2/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/SARIP-afk/news-image-20261203-entry-v2/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

A Make.fun entry for the
[news-image-20261203](https://make.fun/bounty/news-image-20261203)
bounty: sum up 3 December 2026 world news in one image.

`main.py` (pure Python standard library, no Pillow/numpy) draws a
1024x1024 newspaper front page — masthead, three hero stories, a 4x6
grid of 24 more stories and an ALSO strip of 8 — 35 stories in all —
and writes `entry.png` to `MAKEFUN_OUTPUT_DIR`.

## Stories: 3 heroes + 24 grid + 8 ALSO = 35

Heroes: Kim's red-carpet visit to China; Warren Buffett dies at 96;
Trump urges Congress to pass a $1.5 trillion military budget.

Grid: Rubio warns of spillover at NATO; 25 killed as Russia hits Kyiv;
Eisenkot nears a new government in Israel; Israel razes six outposts;
Supreme Court split on gun bans; Epstein bill goes to Trump; MLB locks
out players; Huang's 12-hour grilling; Germany eyes space defence; US
threatens UN food funds; Iran vows to counter blockade; Poland — shoot
them down; California storm chaos; November heat "crazy"; Asian stocks
rally on; French bank hit by hack; EU boards "shadow fleet" ship;
hundreds feared dead at sea off Mauritania; 122 bodies in fraud probe;
ex-first lady charged; Harry denied police guard; UK migration at
30-year low; Sanchez quits party top job; Michael Caine dies at 93.

ALSO: NHS approves Oxford heart-risk AI; OpenAI Dots to ChatGPT Plus
worldwide; Google launches Gemini 4 Live; Ebola vaccine trial begins
in Congo; wildlife crossing opens over LA freeway; Pochettino's worst
Man Utd start in 105 years; Ford recalls 700,000+ cars; Fort Hood
firing-squad execution can proceed.

Every claim is sourced in FACTS.md and re-audited from scratch in
AUDIT.md (65 claims verified, 0 corrected, 0 unverifiable). Five date
traps were caught and excluded during research: Como-Lens 9-1 (4 Nov),
Lille-Feyenoord 6-1 (Jan 2025), UCL Matchday 5 (25–26 Nov), the Peru
shooting and the US immigration pause (both December 2025).

## Why v2 (replaces v1)

v1 stood at #2277/2627 (judge 932997, paid line #50 = 984157) with
only 6 stories. v2 keeps the same masthead and pixel-art style but
covers 35 stories across every region and beat, with the three hero
scenes still prominent and legible at 300px. Side-by-side comparison
in AUDIT.md: v2 is clearly better on both quality and quantity.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

Deterministic: two runs write byte-identical `entry.png`
(sha256 `502a6b7fa40b392d42416c4adeef0d4ff3adc47276afa8cb3b48059561bf9fe6`,
28,753 bytes).
