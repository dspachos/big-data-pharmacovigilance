# Big Data in Pharmacovigilance

A lecture for the School of Medicine of the Aristotle University of
Thessaloniki, in English. Three parts: the Google Flu case, a PhD on drug
safety data (search logs and FAERS), and what is happening today with language
models, platforms and regulators.

Dimitris Spachos, PhD, Laboratory of Medical Physics, School of Medicine,
Aristotle University of Thessaloniki. Co-presenter: Panagiotis Bamidis,
Professor.

## Watch the lecture

The live presentation is on GitHub Pages:

https://dspachos.github.io/big-data-pharmacovigilance/

The lecture is one HTML file with no external libraries. It works offline.
Download `big-data-pharmacovigilance.html` and open it in any modern browser.

| Key | Action |
|---|---|
| Right arrow, Space, Page Down | Next slide |
| Left arrow, Page Up, Backspace | Previous slide |
| Home, End | First slide, last slide |
| F | Full screen |
| S | Speaker notes, with a timer |
| O or Esc | Overview of all slides |
| P | Print, or save as PDF with one slide per page |

Add the slide number to the URL to open a slide directly, for example
`https://dspachos.github.io/big-data-pharmacovigilance/#/15`.

## The three parts

| Slides | Part | Content |
|---|---|---|
| 1 | Title | |
| 2 to 10 | Part 1. The Google Flu case | The 2009 flu pandemic as an animated map. How the CDC tracks flu, and why the numbers arrive late. The change of axis from doctor visits to search queries. What Google did. The Nature 2009 result. The two failures (2009 and 2013), and three lessons for drug safety. |
| 11 to 24 | Part 2. Search data in drug safety | Pharmacovigilance and big data (volume, velocity, veracity). The 94% under-reporting problem. Mirtazapine and its early clues of abuse. Two data domains, one index drug, two control drugs. Search analytics and the reporting odds ratio. The results on mirtazapine, the gabapentinoids and quetiapine, with side-by-side quarterly charts and correlation plots from the 2020 dataset. |
| 25 to 34 | Part 3. What is happening today | Language models since 2020, the SMM4H benchmark, the reviews of 2024 to 2026, the GLP-1 example, the closure of the X API, the regulators, the EU rules for AI and health data, four traps, ethics. |
| 35 to 38 | Closing | Five take-home messages, the sources, thanks. |

Every slide carries a one-line source. The speaker notes hold the detail.

## How it is made

The file `big-data-pharmacovigilance.html` has three parts: styles, slides and
one script. The script draws the charts as SVG from data inside the file, and
runs a small presentation engine (slide change, scaling, speaker notes,
overview, print). There is no build step.

The two quarterly charts use the dataset of the 2020 paper: 54 quarters of
Google search interest and FAERS reports for three drugs. The map of the
United States uses the public-domain boundaries of the us-atlas project.

`AGENTS.md` describes the structure of the file, the way to add slides and
charts, and the checks to run after a change.

## Sources and credits

The main sources of the lecture:

- Spachos D, Siafis S, Bamidis P, Kouvelas D, Papazisis G. Combining big data
  search analytics and the FDA Adverse Event Reporting System database to
  detect a potential safety signal of mirtazapine abuse. Health Informatics
  Journal 2020;26(4):2265 to 2279.
- Papazisis G, Spachos D, Siafis S, et al. Assessment of the safety signal for
  the abuse potential of pregabalin and gabapentin using the FAERS database and
  big data search analytics. Frontiers in Psychiatry 2021;12:640264.
- Spachos D. PhD thesis, Aristotle University of Thessaloniki, 2020 (in
  Greek, with an English abstract).
- Ginsberg J, Mohebbi MH, Patel RS, et al. Detecting influenza epidemics using
  search engine query data. Nature 2009;457:1012 to 1014. The figure of
  slide 8 is reproduced from this paper, with credit, for teaching.
- Lazer D, Kennedy R, King G, Vespignani A. The parable of Google Flu: traps
  in big data analysis. Science 2014;343:1203 to 1205.
- Centers for Disease Control and Prevention. 2009 H1N1 Pandemic Timeline,
  and U.S. Influenza Surveillance: Purpose and Methods.
- Hazell L, Shakir SAW. Under-reporting of adverse drug reactions: a
  systematic review. Drug Safety 2006;29:385 to 396.

The full list is on the two source slides at the end of the deck. When you
reuse the material, please cite these papers.
