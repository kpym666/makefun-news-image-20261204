[![make.fun](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/kpym666/makefun-news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/kpym666/makefun-news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204)

# World News in One Image — 4 December 2026

Entry for the [make.fun](https://make.fun) competition
**news-image-20261204**: sum up Friday 4 December 2026's world news
in a single image.

![entry](entry.png)

## What the image shows

The banner names the day — **4 DECEMBER 2026** — above a timeline of the
day and a six-panel illustration, with six stories listed below it:

1. **Three tankers hit mines** — Iran's Revolutionary Guards Navy says
   three oil tankers struck naval mines in the Strait of Hormuz since
   Thursday night (two north of Oman's Khasab port, one off Musandam);
   explosions and fires stopped them and two more tankers turned back.
   (Reuters / AP / Xinhua, 4 Dec 2026)
2. **Syrian navy chief killed** — A Houthi strike on a Saudi military
   base kills Syria's navy commander and three other Syrian officers;
   the Houthis say they hit two Saudi bases. First reported 4 Dec 2026.
   (AP, 4 Dec 2026)
3. **Sarov blast kills five** — A fire at Russia's Federal Nuclear Center
   in Sarov kills five staff; authorities say radiation levels are
   normal and there is no threat to the public. Incident Thursday
   evening, announced Friday. (Reuters, 4 Dec 2026)
4. **González returns home** — Edmundo González, widely recognised as the
   winner of Venezuela's 2024 presidential election, returns from more
   than two years' exile in Spain, greeted by María Corina Machado and
   crowds at Caracas airport. (AP / NPR, 4 Dec 2026)
5. **Fake transcript row grows** — Britain's ambassador in Moscow calls
   the alleged Macron–Burnham transcript a fake as he answers the
   summons; France summons a senior Russian diplomat in Paris in reply.
   (Reuters, 4 Dec 2026)
6. **Papua toll rises to 62** — Indonesian police say at least 62 people
   have been killed in Papua unrest this week (39 in Wamena), 69 injured
   and over 11,000 displaced. (Reuters / Xinhua, 4 Dec 2026)

A locator strip at the bottom places all six events on a longitude scale:
Caracas, Moscow, Sarov, southern Saudi Arabia, Hormuz, Wamena. Sarov and
the Saudi base sit less than a degree apart, so their dots are drawn at
slightly different heights with their longitudes kept exact.

## How it was made

The six-panel illustration was generated as one image (no text in the
artwork); the date banner, timeline, headlines, captions, locator strip
and footer were overlaid with Python PIL, so all text is crisp. `main.ts`
(Node 22, stdlib only) writes `entry.png` to
`$MAKEFUN_OUTPUT_DIR/entry.png` — deterministic, byte-identical on every
run, no network, no randomness — and verifies the PNG magic bytes, the
1 MiB size limit and the 1024x1024 dimensions before writing.
