# AGENTS.md — Lecture project: Big Data in Pharmacovigilance

Read this file first. It explains what the project is, what the owner wants,
where the material lives, how the deck is built, how to change it, and how to
check the result.

## What this project is

A lecture for the School of Medicine of the Aristotle University of Thessaloniki
(AUTH). The owner is Dimitris Spachos (Laboratory of Medical Physics). The
lecture must be in English and state of the art.

The old lecture is `Big Data - D.Spachos.pdf` (42 slides, Google Slides, 2020).
The new lecture is `big-data-pharmacovigilance.html` (40 slides, version 3).
It keeps the PhD results of the old lecture and adds the field from 2020 to
2026.

The skill `.agents/skills/lecture-deck/SKILL.md` has the component catalog,
the chart signatures, and the list of the terms already defined. Load it when
you edit the deck.

The owner asked for the lecture first as one standalone HTML file. Other
formats (PDF, maybe PPTX) may follow later.

## What the owner wants (given as feedback on version 1)

These rules come from the owner. Keep them.

1. **Little text on a slide.** A title that states the message, one chart or
   a few numbers, at most three short lines. All details go to the speaker
   notes. Version 1 had too much text and was rejected for it.
2. **Three parts, in this order:**
   - Part 1: The Google Flu case.
   - Part 2: My PhD work.
   - Part 3: What is happening today (general, not only the owner's field).
3. **No text animations.** Nothing appears step by step on a key press.
   Animations must be functional: a chart draws when its slide opens, the
   counts of the 2 × 2 table fill in reading order. That is all.
4. The Twitter study of the thesis is obsolete for the owner. The owner
   removed its slide. Do not bring it back. The models timeline of Part 3
   starts with the 2017 Naive Bayes classifier, and that is the only bridge.
5. Part 1 must tell the story in this order: the 2009 flu epidemic, the CDC and
   its tracking (with the timeline diagram), the problems of the traditional
   tracking, the change of the axis to search queries, and what Google did.
6. The owner wants a map of the United States with the 2009 outbreak points,
   animated (slide 3).

## Files in this folder

| File | Purpose |
|---|---|
| `Big Data - D.Spachos.pdf` | The old lecture. Source of the topic and of one figure (Google Flu Trends, Nature 2009). |
| `big-data-pharmacovigilance.html` | The new lecture. One file, no external libraries, works offline. |
| `index.html` | Redirects to the deck. Entry point for GitHub Pages. |
| `README.md` | The public description: what the lecture is, the keys, the sources. |
| `.agents/skills/lecture-deck/` | The general skill for this kind of deck, with `assets/template.html`. Project-local only. |
| `AGENTS.md` | This file. |

## Where the source material lives

The PhD material is in iCloud:
`/Users/dimitris.spachos/Library/Mobile Documents/com~apple~CloudDocs/PhD`

| Path (inside the PhD folder) | Content |
|---|---|
| `ΔΙΑΤΡΙΒΗ - Final/06.2020 - Final/ΔΙΑΤΡΙΒΗ_Δ.ΣΠΑΧΟΣ-05.2020-Updated.pdf` | The final thesis (144 pages, Greek; English abstract on pages 11–12). Chapter 4: mirtazapine. Chapter 5: pregabalin, quetiapine. Chapter 6: Twitter. Chapter 7: conclusions and limits. |
| `JHI901232.pdf` | Spachos et al., Health Informatics Journal 2020;26(4):2265–2279. Mirtazapine study. All numbers of slides 9 to 18 come from it. |
| `fpsyt-12-640264.pdf` | Papazisis et al., Frontiers in Psychiatry 2021;12:640264. Pregabalin and gabapentin study (slide 19). |
| `Mirtazapine.Oct.2018/correlation/COMPARISON GOOGLE-FAERS.xlsx` | The real quarterly dataset (Google and FAERS, 3 drugs, 54 quarters, 2004Q1–2017Q2). It is embedded in the HTML as the array `Q`. |
| `ISOP2018 - Quetiapine/` | Quetiapine study (score 20, ROR 4.1, r = 0.624). Thesis chapter 5.3.1. |
| `Pharmacoepidemiology and Drug Safety/papers/2389707.2389713.pdf` | A paper by another group (Bian et al. 2012). Not the owner's work. |

The thesis text can be extracted with `pdftotext -layout`. Do this again if you
need it; the session copy in `/tmp` is gone.

## Decisions already made

- **Presentation layer.** A small custom engine in plain HTML, CSS and
  JavaScript inside the one file. No Reveal.js, no CDN. Reason: the lecture
  hall may have no internet, and the owner can send one file.
- **Co-presenter.** Panagiotis Bamidis, Professor (title from the 2020 thesis
  committee page). The owner did not confirm this. Ask before a change.
- **Colors carry meaning.** Teal = positive control (clonazepam) or the main
  series. Amber = the index drug (mirtazapine, pregabalin). Slate = negative
  control (escitalopram, levetiracetam). Red = a problem (under-reporting, a
  trap). Keep this mapping in every new chart.
- **Slide text follows the owner's writing rules**: short sentences, plain
  English, active voice, no idioms. Every slide has a one-line source
  (`<p class="src">`), except the two source slides.
- **Definitions use one component.** `<div class="def"><p>...</p></div>`, with
  `.def.bottom` for the band at the bottom of the slide and `.def.quote` for a
  quoted definition. Every abbreviation gets a definition at its first use on
  a slide. Expand a short form inline when it sits inside a sentence. Author
  initials and journal names in a citation need no definition.

Terms already defined, in order of the deck:

| Slide | Term |
|---|---|
| 4 | H1N1, CDC, ILINet, FluView |
| 9 | r, the Pearson correlation |
| 12 | big data (quote), FDA, VigiBase |
| 15 | NaSSA |
| 16 | FAERS |
| 18 | ROR, signal |
| 19 | p, the p-value |
| 23, 29 | MedDRA |
| 25 | Google score, correlation (the columns of the table) |
| 28 | BERT, RoBERTa, GPT-4, F1 |
| 29 | SMM4H |
| 31 | GLP-1, AI |
| 32 | API |
| 33 | EMA, EudraVigilance, AEMS, InfoViP |
| 34 | EU, AI Act |

When a new slide brings a new term, add a band and add the term here.
- **Facts come from sources read in the session.** The Part 3 facts were
  researched on 2 December 2026. Re-check the fast-moving items (FDA, EMA, EU
  law, X API prices) before a later delivery.

## Structure of the deck (40 slides)

| Slides | Content |
|---|---|
| 1 | Title |
| 2–12 | Part 1, The Google Flu case: opener, the 2009 spread map (animated, dots sized by the cases of each state), the CDC and its tracking (pipeline diagram), the problems, the change of axis (lead-time diagram), what Google did, the Nature 2009 figure, the missed first wave of 2009, the 2014 failure, three lessons (with three pictograms), big data in three dimensions |
| 13–26 | Part 2, Search data in drug safety: opener, 94% under-reporting, mirtazapine overview, design diagram, method 1 (search analytics), method 2 (ROR), results (popularity, words, forest plot, two line charts from real data, scatter), four-drug table, limits (with the signal process diagram) |
| 27–36 | Part 3, What is happening today: opener, models timeline, SMM4H ladder, reviews, GLP-1 example, X API 2023, regulators, EU law, six traps, ethics |
| 37–40 | Five messages, sources (2 slides), thanks |

Timing: about 45 minutes. The speaker notes carry the detail.

## How the HTML file is built

The file has three parts: styles, slides, script.

### Styles (inside `<style>`)

- `:root` holds the colors and the font.
- `.slide` is a fixed 1600 × 900 canvas. The engine scales it to the window.
- `.step` is the only reveal class. It fades in by itself when the slide
  opens, after the delay in `--d` (for example `style="--d:.3s"`). Use it only
  to set a reading order inside one diagram. Do not use it on plain text.
- `.card.top.t-amber` (also `t-slate`, `t-red`) sets the top border of a card.
  Never put `amber`, `slate` or `red` on a whole card: they are text colors.
- `@media print` puts one slide per page and shows everything.

### Slides (inside `<div class="stage" id="stage">`)

```html
<section class="slide" id="s14" data-section="Part 2 · Search data in drug safety">
  <div class="kicker">Part 2 · Search data in drug safety</div>
  <h2>The message of the slide, as a sentence</h2>
  ... one chart, or up to three short lines ...
  <p class="src">Source, one line.</p>
  <div class="notes">Speaker notes with the details.</div>
</section>
```

- `data-section` is shown in the bottom bar.
- A slide with class `dark` has the navy background (title, part openers,
  messages, thanks).
- Charts are empty containers, `<div class="chart" id="c-xxx" style="height:..px"></div>`.
  The script fills them.

### Script (the last `<script>`)

Order of the code:

1. `const Q = {...}`: the 54 quarters of real data. Keys `gC/gM/gE` = Google
   interest (divided by 4, as published), `fC/fM/fE` = FAERS reports.
   C = clonazepam, M = mirtazapine, E = escitalopram.
2. Helpers: `el`, `txt`, `svgIn`, `legend`.
3. Chart functions: `hbar`, `grouped`, `forest`, `lines`, `scatter`, `waffle`,
   `timeline` (the day-axis diagrams of slides 4 and 6; `opts.H` sets the
   height), `map2009` (the spread map of slide 3), `lessons` (the pictograms
   of slide 11), `limits` (the signal process of slide 26).
4. One call per chart container: `c-map`, `c-cdc`, `c-lead`, `c-waffle`,
   `c-sps`, `c-freq`, `c-forest`, `c-lines-google`, `c-lines-faers`, `c-scatter`,
   `c-ladder`, `c-lessons`, `c-limits`.

The map uses `const US = {...}` (131 KB): the paths of the 51 states and the
nation outline, simplified. Source: us-atlas `states-albers-10m.json` (public
 domain, TopoJSON), decoded to SVG paths with a short Python script in the
session. The dots sit on the centroid of the largest polygon of each state.
The first-case dates by state are in the object `D` inside `map2009` (days after
15 April 2009, from the CDC daily updates). The case counts by state are in
the object `K` (confirmed and probable cases on 24 July 2009, the last CDC
 count of individual cases). The dot area follows the count, through `rad`.
The legend under Texas shows the scale.

A chart with a script-driven animation gets `data-anim="name"` and an object
with `play()` and `reset()` in `el._anim`. The engine calls `runAnims` in `go()`.
5. The engine: `go`, `next`, `prev`, `fit`, `buildOverview`, keys, click,
   touch, timer, start from the URL hash (`#/14` opens slide 14).

Chart animations are CSS transitions that run once when the slide gets the
class `active`: bars grow, lines draw, points pop.

### Keys for the presenter

| Key | Action |
|---|---|
| → ↓ Space PgDn | Next slide |
| ← ↑ PgUp Backspace | Previous slide |
| Home / End | First / last slide |
| F | Full screen |
| S | Speaker notes with a timer |
| O or Esc | Overview grid (click a thumbnail to jump) |
| P | Print, or save as PDF (one slide per page) |
| ? | Help |

## How to make changes

- **Edit text**: keep it short. Put the detail in `notes`.
- **Add a slide**: copy one `<section>`, give it a new `id` and a
  `data-section`, place it, add `notes` and `src`.
- **Add a chart**: add a container, add one chart call, use the colors of `C`
  so the meaning stays the same. Points that appear in a reading order use
  `svg .pt` with a `--d` delay. Keep one rate for one diagram (the map uses
  0.07 seconds per day).
- **Add a definition or an abbreviation**: use `.def`. Put the band at the
  bottom (`.def.bottom`) when the lower half is free, else in the flow. Check
  the space in the print PDF first.
- **Change the map dates**: edit the object `D` in `map2009`. The days are
  counted from 15 April 2009. The animation speed is the `0.07` seconds per day
  in the dot delays.
- **Change the quarterly data**: edit `Q`. The sums of `fC`, `fM`, `fE` must
  stay 2,144, 880 and 842. The zero-lag correlations must stay 0.37, 0.38 and
  0.05.
- **Embed an image**: convert it to a data URI and put it in the `src` of the
  `<img>`. Set a fixed height (`height:640px;width:auto`). An image that is
  too tall makes the print engine drop the whole block. Do not reuse the
  tablet photo from the old deck: it is a watermarked stock image.

## How to check the result

Run these checks after every change.

1. **Syntax of the script.** One syntax error stops the whole deck.

   ```bash
   cd /Users/dimitris.spachos/Projects/big-data-pharmacovigilance
   python3 -c "import re;s=open('big-data-pharmacovigilance.html').read();open('/tmp/deck.js','w').write(re.findall(r'<script>(.*?)</script>',s,re.S)[-1])"
   node --check /tmp/deck.js
   ```

2. **Tag balance of every slide.** A wrong end tag breaks the document with no
   error message (version 1 had `</div>` for `</h2>`). Count open and close
   tags of each slide section with a short Python script.

3. **Structure and console.**

   ```bash
   CH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
   "$CH" --headless=new --disable-gpu --virtual-time-budget=3000 --enable-logging=stderr --v=1 --dump-dom "file:///Users/dimitris.spachos/Projects/big-data-pharmacovigilance/big-data-pharmacovigilance.html#/1" > /tmp/dom.html
   grep -ci CONSOLE /tmp/chrome.log            # must be 0 (use 2>/tmp/chrome.log)
   grep -o 'class="thumb' /tmp/dom.html | wc -l  # must equal the number of slides
   ```

4. **Look of every slide.** Use the print path, which shows all content:

   ```bash
   "$CH" --headless=new --disable-gpu --no-pdf-header-footer --print-to-pdf=/tmp/deck.pdf --virtual-time-budget=6000 "file:///Users/dimitris.spachos/Projects/big-data-pharmacovigilance/big-data-pharmacovigilance.html"
   pdftoppm -r 60 -png /tmp/deck.pdf /tmp/p
   ```

   A plain `--screenshot` catches the slide in the middle of its transitions,
   so it is not a good test of the final look.

5. **Numbers.** Compare each number with its source before you deliver.

## Open items

- The owner did not confirm the co-presenter line on slide 1.
- The three reasons for not reporting in the notes of slide 14 (lack of time,
  workflow, uncertainty) come from the old deck's reading of PMC5045838. No
  session read the original paper. Verify them or remove them. The old
  percentages (63%, 53%, 52%) are out of the deck.
- The CDC timeline facts and the 2009 totals were read on 2 December 2026 from
  the CDC pages and from Shrestha 2011. The first-case dates by state come from
  the CDC daily updates of April to June 2009, as compiled in the Wikipedia
  table "2009 swine flu pandemic in the United States". If the owner wants a
  stricter citation, check the archive.cdc.gov daily updates directly.
- A PDF export and a PPTX version may be requested. For PDF, press P in the
  browser (landscape, no margins, background graphics on).
- Slide 11 names the first pictogram "the regulator's report database", not
  FAERS, because slide 11 comes before the FAERS definition on slide 16. The
  owner can ask for the name.
- The dot sizes on slide 3 come from the CDC table of 24 July 2009. The CDC
  writes that state health departments reported different totals; the map
  keeps the CDC table for one consistent source.
- The skill is project-local by the owner's decision: no copy in
  `~/.agents/skills/`. A second copy lives in `ai-agents-pharmacovigilance`.
  Edit the copy here and copy it there, so the two do not drift apart.
- `.pi/` holds local taskplane state and is not tracked. Decide to ignore it
  or to commit it.
- If the owner wants a Greek version, keep the English file as the master.
