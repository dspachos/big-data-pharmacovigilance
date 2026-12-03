---
name: lecture-deck
description: Edit the lecture deck big-data-pharmacovigilance.html (Big Data in Pharmacovigilance). Use when a task changes a slide, adds a definition or a chart, works on the 2009 map or the speaker notes, or asks how the deck's HTML, CSS and script fit together. Covers the component catalog, the chart functions, the owner's rules, and the checks to run after a change.
---

# Lecture deck

The deck is one file, `big-data-pharmacovigilance.html`, in the repository root.
`AGENTS.md` at the root explains the project, the owner's rules, and the
checks. Read it first. This skill adds the parts you need while you edit:
the components, the chart functions, and the way to add a definition.

## File anatomy

| Part | Where | What |
|---|---|---|
| Styles | the last `<style>` | colors in `:root`, components, print rules |
| Slides | `<div class="stage" id="stage">` | 40 `<section class="slide">` |
| Script | the last `<script>` | data, helpers, chart functions, the engine |

The script ends with the engine (`go`, `next`, `fit`, `buildOverview`). Put a
new chart function before the comment `/* ---------- engine ---------- */`
and its call next to the other calls, after `lessons(...)`.

## Slide recipe

```html
<section class="slide" id="s41" data-section="Part 3 · Evidence">
  <div class="kicker">Part 3 · Evidence</div>
  <h2>The message of the slide, as a sentence</h2>
  <div class="chart" id="c-new" style="height:400px"></div>
  <div class="def bottom"><p>Definition of the key term.</p></div>
  <p class="src">Source, one line.</p>
  <div class="notes">Speaker notes with the details.</div>
</section>
```

## Components

| Class | Use | Rules |
|---|---|---|
| `.kicker` | part name above the title | copy `data-section` |
| `h2` | the message, one sentence | 46 px, max 1400 px |
| `.card.top` | a term with one or two lines | add `t-amber`, `t-slate` or `t-red` for the top border only |
| `.card h3`, `.card p` | term, then text | 28 px and 21 px |
| `.kpi`, `.kpi.sm` | a large number | add `amber`, `slate` or `red` for the text color |
| `.kpi-label` | the words under a number | one line, 22 px |
| `.grid3`, `.grid2` | three or two columns | gap 28 px |
| `.chip.c`, `.chip.m`, `.chip.e` | drug chips | teal, amber, slate backgrounds |
| `.design`, `.box`, `.mid` | the two-domain diagram of slide 15 | |
| `.def` | a definition | see below |
| `.src` | the source line, fixed at the bottom | one line when possible |
| `.notes` | speaker notes | hidden; shown with the S key |
| `.chart` | empty container for a chart | the script fills it |
| `.step` | reading order inside one diagram only | `style="--d:.3s"`; never on plain text |
| `svg .pt` | a point that pops in | `style:'--d:.4s'` sets the delay |
| `svg .vlabel` | a label that fades in | set `transition-delay` inline |
| `svg .bar`, `.hbar`, `.line` | bars and lines that draw | set by the chart functions |

Colors carry meaning. Teal is the positive control or the main series.
Amber is the index drug. Slate is the negative control. Red is a problem.
Keep this mapping in every new chart. Use the object `C` in the script.

## Definitions and abbreviations

Every definition on a slide uses the same component. The label "Definition"
comes from CSS, so the markup stays short:

```html
<div class="def"><p>FAERS, the FDA Adverse Event Reporting System, is ...</p></div>
```

| Variant | Use |
|---|---|
| `.def` | in the flow, under the content |
| `.def.bottom` | fixed at the bottom, above the source line. Use it when the slide has free space below |
| `.def.quote` | a quoted definition, italic, with the attribution in a `<span class="small muted">` |

Rules:

- One band names one term, or two or three terms of the same slide. Keep each
  sentence under 25 words.
- Define an abbreviation at its first use on a slide. Expand a short form
  inline when it appears inside a sentence, for example "MedDRA, the Medical
  Dictionary for Regulatory Activities".
- Author initials and journal names in a citation need no definition.
- Check the free space before you add a band: print the deck and look. The
  band is about 95 px for one line and 160 px for three lines.

Terms already defined, in order of the deck:

| Slide | Term |
|---|---|
| 4 | H1N1, CDC, ILINet, FluView |
| 9 | r, the Pearson correlation |
| 12 | big data (quote), FDA, VigiBase |
| 15 | FAERS |
| 17 | ROR, signal |
| 18 | p, the p-value |
| 22, 29 | MedDRA |
| 28 | BERT, RoBERTa, GPT-4, F1 |
| 29 | SMM4H |
| 31 | GLP-1, AI |
| 32 | API |
| 33 | EMA, EudraVigilance, AEMS, InfoViP |
| 34 | EU, AI Act |

## Chart functions

All functions take a host element first and draw SVG with the helpers `el`,
`txt`, `svgIn`, `legend`. Sizes are in viewBox units.

| Function | Shape of the data | Used on |
|---|---|---|
| `hbar(host,{W,H,L,R,T,max,items:[{label,sub,value,display,color}],axis})` | horizontal bars | 18, 29 |
| `grouped(host,{W,H,yMax,yTicks,yUnit,labelMin,fmt,cats,rotate,series:[{name,color,values}]})` | grouped bars | 19, 25 |
| `forest(host,{groups:[{title,total,rows:[{label,n,pct,est,lo,hi,color}]}]})` | odds ratios on a log scale | 20 |
| `lines(host,{yMax,yTicks,yTitle,series:[{name,color,values}]})` | line charts from `Q` | 21, 22 |
| `scatter(host,{panels:[{title,color,x,y,xMax,yMax,yTicks,r,p}]})` | one panel per drug | 23 |
| `waffle(host,pct)` | 100 dots | 14 |
| `timeline(host,events,opts)` | a day axis; `opts.days`, `opts.H`, `opts.brackets` | 4, 6 |
| `map2009(host)` | the US map; returns `play()` and `reset()` | 3 |
| `lessons(host)` | three pictograms under the cards | 11 |

The map of slide 3:

- `D` holds the first-case day by state, counted from 15 April 2009.
- `K` holds the confirmed and probable cases by state on 24 July 2009. The
  dot area follows the count: `rad(v)` is the radius.
- The legend under Texas shows 100, 1,000 and 6,000 cases. Change it if the
  data changes.
- The date counter runs with `0.07` seconds per day. The dots use the same
  rate in their `--d` delay.

The quarterly data `Q` has 54 quarters. The sums of `fC`, `fM`, `fE` must
stay 2,144, 880 and 842. The zero-lag correlations must stay 0.37, 0.38 and
0.05.

## Add a definition

1. Find the slide where the term first appears.
2. Check the free space: print the deck, look at the slide.
3. Add the band. Use `.def.bottom` when the lower half is free. If the
   content reaches the bottom, shrink the chart container or put the band in
   the flow.
4. Put the detail in `notes`, not in the band.

## Add a chart

1. Add `<div class="chart" id="c-name" style="height:NNNpx"></div>`.
2. Write the function before the engine comment. Use `C` for colors and
   `legend()` for the key.
3. Add one call after `lessons(...)`.
4. Use `svg .pt` and `svg .vlabel` for the elements that appear in a reading
   order. Do not animate plain text.

## Add a slide

1. Copy a `<section>`. Give it a new `id` and a `data-section`.
2. Place it. The `id` order must match the visual order; the engine counts
   the sections.
3. Add `src` and `notes`.
4. Update the slide table in `AGENTS.md` and the README if the parts change.

## Checks

Run all of them after every change. One syntax error stops the deck, and a
wrong end tag breaks the document with no error message.

```bash
cd /Users/dimitris.spachos/Projects/lecture
python3 -c "import re;s=open('big-data-pharmacovigilance.html').read();open('/tmp/deck.js','w').write(re.findall(r'<script>(.*?)</script>',s,re.S)[-1])"
node --check /tmp/deck.js

CH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
"$CH" --headless=new --disable-gpu --virtual-time-budget=3000 --enable-logging=stderr --v=1 --dump-dom "file:///Users/dimitris.spachos/Projects/lecture/big-data-pharmacovigilance.html#/1" > /tmp/dom.html 2>/tmp/chrome.log
grep -ci CONSOLE /tmp/chrome.log             # must be 0
grep -o 'class="thumb' /tmp/dom.html | wc -l  # must be 40

"$CH" --headless=new --disable-gpu --no-pdf-header-footer --print-to-pdf=/tmp/deck.pdf --virtual-time-budget=8000 "file:///Users/dimitris.spachos/Projects/lecture/big-data-pharmacovigilance.html"
pdftoppm -r 60 -png /tmp/deck.pdf /tmp/p      # look at each changed slide
```

A plain `--screenshot` catches a slide in the middle of its transitions. Use
the print path to judge the final look.

## Before you deliver

- Compare each number with its source.
- Re-check the fast-moving facts: FDA, EMA, EU law, X API prices.
- Commit with a Conventional Commit message and push to `origin`.
