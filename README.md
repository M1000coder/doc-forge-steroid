# 📄 Doc Forge Steroid

**Real documents planned page by page.**

Built for people producing reports, decks and guides with AI: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Document board** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Doc Forge Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Pages from words: Words = 6500, Words per page = 450 → **14.44 pages**
- Slides needed: Minutes = 18, Minutes per slide = 1.5 → **12.00 slides**
- Reading time: Words = 4200, Words per minute = 200 → **21.00 minutes**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/doc-forge-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Document board board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Pages from words** (pages)
- **Slides needed** (slides)
- **Reading time** (minutes)
- **Table cells** (cells)
- **Chart data points** (points)
- **Image budget** (MB)
- **Appendix share** (%)
- **Review passes** (passes)
- **Export sizes** (MB)
- **Heading depth score** (/100)
- **Caption words** (words)
- **Finish checklist** (%)

## Honest limits

- Planning maths only; check facts, rights and final rendering yourself.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
