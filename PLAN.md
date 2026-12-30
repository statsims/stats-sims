# Plan: Shared Libraries and One Graphing Engine

**Status, December 30, 2026: done.** Every page, the index and the text editor come from the new source. Plotly is gone.

| Step | Pages | Status |
|---|---|---|
| A | Libraries, build, tests, `sampdist6`, `probability1` | Done |
| B | `dists3` `ci12` `hypothesis3` | Done |
| C | `variables1` `sampling1` `explore1` `centers8` | Done |
| D | `graph1`, with Chris's corrections of December 28 | Done |
| E | `ols4` `linearmodel7` `effect12` `bayes1` `advreg2` `dag9` | Done |
| F | The other 14 labs, `writeup2`, then `cisig6` `corr3` `UnlikelyOutcome18` `clustering1` | Done |
| G | The index, and the text editor from its own thread | Done |
| H | Seven of the eight layout ideas (LAYOUT-IDEAS.md) | Done |
| I | Data Mode in the text editor. An exception to the pause, approved by Chris on December 29 | Done |
| J | Corrections from the review: wrong or loose statements, plain wording on six explorers, names, layout, contrast (CHANGES-corrections.md) | Done, December 30 |
| K | Equations that change with the reader's choices on ten pages (CHANGES-equations.md). An exception to the pause, approved by Chris on December 30 | Done, December 30 |
| L | Text editor: histogram, bar chart and Data Mode screen, from its own thread (CHANGES-editor.md) | Done, December 30 |
| M | Explore on Your Own tabs in `hypothesis3` and `corr3` (CHANGES-explore.md). An exception to the pause, approved by Chris on December 30 | Done, December 30 |
| N | Graph Builder: Chris's corrections of December 29 that the rebuild had missed, about lines and bands (CHANGES-graph-builder.md) | Done, December 30 |
| O | Text editor: summary table, two-way table, row filter, five groups, Data menu and help windows (CHANGES-editor.md) | Done, December 30 |
| P | A version number after every page's name, asked for by Chris on December 30 (CHANGES.md). Raising it is part of every delivery: see HANDOFF.md | Done, December 30 |
| Q | Text editor v2.4: whole group names above narrow graphs (CHANGES-editor.md) | Done, December 30 |

**Next, when Chris says so**
1. Chris reviews the pages and uploads them.
2. A check in Safari, Firefox and on a real phone.
3. The open items in HANDOFF.md.

## Rules for data (Chris, December 28)
- Data that do not line up with their names are refused, never guessed.
- Red means nothing loaded, yellow means loaded but needs a look, green means it lines up.

The rest of this file explains the decisions behind the source. It stays as the guide for new work.

## Goals
1. Change shared code once, and every page that uses it gets the change.
2. One graphing engine for all pages, and no Plotly.
3. Code that a person can open, understand and safely change.
4. Readers notice nothing except faster loading and more consistent graphs.

**Not goals:** new lessons, new features, a new look, or a rewrite of the text editor.

## Decisions for Chris
| Decision | Recommendation | Answer |
|---|---|---|
| Linked library files, or everything inside each page? | Linked files for the site. The build can also make single-file copies on request | **Linked files** (December 28) |
| Replace Plotly, or keep it? | Replace it. Until a page is converted, it uses one shared copy, which already saves about 12 MB | **Replace it** (December 28) |
| Pause new features? | Yes. Corrections only | **Paused** (December 28), until Chris lifts it |
| Readable source on the public site? | Put commented code in the private repository, and a compact copy without comments on the public site | **Compact on the public site, commented copy private** (December 28) |

## Folder layout
```
src/
  lib/
    theme.css    colors, cards, buttons, tabs, phone layout
    stats.js     statistics and random numbers. No drawing, no page access
    chart.js     the graphing engine. Takes its statistics from stats.js
    terms.js     the meanings of words that several pages share
    page.js      tabs, guides, questions, Explore on Your Own, saving, footer, messages to the index
  pages/
    anova1/      page.html  content.js  sim.js  page.css
    ...
  index/
  editor/        the text editor, one file
tests/
  check_*.py     every page, the index, the statistics
  compare_*.py   one page each, old against new
legacy/site/     the site before the rebuild, for the tests
build.py         one command: src/ goes in, two copies come out
site-readable/   commented and spaced out, for working and checking. Private
site/            compact, for GitHub Pages and the artifact
```

**The two copies must behave the same.**
- The compact step removes comments and spacing from the pages, scripts and styles. It changes nothing a reader sees.
- Keep one copyright line at the top of every compact file, and keep the license notices for the fonts and any other outside code.
- Do not publish source maps. They would rebuild the readable code.
- Run the tests on `site/`, the copy that readers get, and not only on the readable one.
- The build stops if a comment, a file from `src/` or `tests/`, or a private note ends up in `site/`.
- Fix the version of the compacting tool, so that the same source always gives the same result.
- Compact code is harder to reuse, not secret. Never put anything private in it.

**Use ordinary script files, not JavaScript modules.** Modules do not run when a page is opened straight from a folder, and some readers will do that. Give each library one name, such as `Stats`, `Chart` and `Page`, so that nothing clashes.

**Add a version to every library link** (`lib/stats.js?v=3f2a...`), set by the build from the content of the file. Otherwise a browser can keep using an old library with a new page.

## What goes where
| Question | File |
|---|---|
| Is it wording, a scenario, a question or an answer? | `content.js` |
| Is it a formula or random draw? | `stats.js` |
| Does it draw? | `chart.js` |
| Is it a tab, button, guide or footer? | `page.js` |
| Is it a color or spacing? | `theme.css` |
| Does only this page need it? | the page's `sim.js` or `page.css` |

## The graphing engine
Start from the Graph Builder's code (`gb/chart.js`, `gb/types.js`). It already handles scales, axes, dates, legends, resizing, color sets, text descriptions and saving. Do not start from nothing.

A page describes its graph:
```js
const plot = Chart.create('#plot', {
  x: { label: 'Sample mean' },
  y: { label: 'Count', zero: true },
  marks: [
    Chart.histogram(means, { bins: 30 }),
    Chart.line(curve, { color: 'accent' }),
    Chart.vline(trueMean, { label: 'True mean' })
  ],
  describe: () => `${means.length} sample means, centered on ${Page.num(center)}.`
});
plot.update({ marks: [ ... ] });   // for sliders and animation
```

**Build in this order**
1. Scales, axes, legends and resizing
2. Points, lines, bars, areas, boxes, cells and labels
3. Hover labels, by mouse, touch and keyboard
4. Clicking and dragging points
5. Fast updates for repeated sampling. If SVG is too slow, draw the points on a canvas and keep the axes in SVG
6. Saving, text descriptions and color sets

**What the ten Plotly pages use:** histograms, scatterplots, lines, bars, boxes, shaded areas, reference lines, notes and hover labels. `ols4` and `linearmodel7` also respond to clicks. No 3D or maps were found. Eight of the ten show Plotly's toolbar with zoom, pan, select and save picture (all but `bayes1` and `dists3`). The rebuild keeps saving and drops the rest, unless Chris says otherwise.

**Stays custom:** arrows in the DAG Explorer, study timelines, and similar pictures. They use the engine's colors, text sizes and saving, and keep their own drawing.

**Rules for every graph:** bars start at zero, every graph has a text description, color is never the only signal, and it is readable at 390 pixels wide.

## Code standards
**Every file starts with a header**
```js
/* =========================================================================
   sim.js: Confidence Interval Explorer
   Purpose   Draw many samples and count how many intervals catch the true mean.
   Uses      lib/stats.js (sampleNormal, tQuantile), lib/chart.js, lib/page.js
   Sections  1 Settings   2 Sampling   3 Drawing   4 Controls
   To change wording, edit content.js.
   ========================================================================= */
```

**Every shared function gets a comment**
```js
/**
 * Confidence interval for one mean.
 * Uses t and not z, because the population SD is estimated from the sample.
 * @param {number[]} x      values, with missing ones already removed
 * @param {number}  level   such as 0.95
 * @returns {{low:number, high:number}|null}  null with fewer than 2 values
 * Checked against scipy.stats.t.interval.
 */
```

- Comments say **why**. The code already says what.
- Names are words: `standardError`, not `se2`. Short names are fine in a short formula.
- One statement on a line, lines under 120 characters, functions under about 60 lines.
- No unexplained numbers. Write `const MIN_ROWS = 5;` with a reason.
- Settings at the top, so that common changes need no searching.
- Random simulations accept a seed, so tests can repeat them.
- Check with ESLint (`npx eslint src`), using the settings in the repository.

## Checks for every converted page
- [ ] Same numbers as before, from the same seed or inputs
- [ ] Statistics match an outside source (SciPy, statsmodels or R)
- [ ] Every tab, button, slider and question works
- [ ] Looks right at 1280 and 390 pixels, side by side with the old page
- [ ] Works with the keyboard, and every graph has a text description
- [ ] Opens three ways: inside the index, by itself, and from a folder on a computer
- [ ] Saving a picture works inside the index and by itself
- [ ] Makes no request to another site
- [ ] The compact copy passes the same tests as the readable one, and holds no comments except the copyright and license lines
- [ ] Starts clean after a refresh
- [ ] File size and speed are no worse. Say so if they are
- [ ] Its version number went up (`build.py --raise`)
- [ ] Differences are listed for Chris

## Risks
| Risk | Guard |
|---|---|
| One library mistake reaches every page | Known-answer tests run on every build. A failure stops the build |
| Small changes in numbers go unnoticed | Compare with `legacy/site/` |
| A linked file is missing or old | The build checks every link and adds versions |
| The artifact and GitHub load shared files differently | Test a copy as an artifact before replacing the old one |
