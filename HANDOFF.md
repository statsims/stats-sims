# Handoff: How StatSims Works Today

Updated December 30, 2026, after the version numbers (CHANGES.md). **The rebuild is finished: every page comes from the new source.** Update this file after every delivery.

## Build and test
```
npm install                      # once. Needs Node. Fetches the compacting tool, which readers never see
python3 build.py                 # writes site/ (compact, public) and site-readable/ (commented, private)
pip install -r tests/requirements.txt
python3 tests/check_stats.py     # statistics against SciPy, NumPy and statsmodels
python3 tests/check_pages.py     # all pages and the index in Chrome, old against new. About 12 minutes,
                                 # or name some: python3 tests/check_pages.py ci12 index
python3 tests/check_layout.py    # what folds, what opens and what stays in view
python3 tests/check_equations.py # the equations that change, against statsmodels and SciPy
python3 tests/check_graph1_notes.py  # Graph Builder: notes about lines and bands, the matrix, data that do not line up. Against pandas
python3 tests/check_own_tabs.py  # Explore on Your Own in the Hypothesis Testing and Correlation Labs, against SciPy
python3 tests/check_versions.py  # the version number on every page, and no page changed without a new one
python3 tests/editor/editor_test.py site    # text editor. The last line must say 0 BAD
python3 tests/editor/graph_test.py site     # its text graphs, against NumPy. Same
python3 tests/editor/data_test.py site      # its Data Mode, against NumPy, pandas and statsmodels. Same
```
The first two test commands say PASS or FAIL, and the layout test must say 0 failed. The build stops at a broken link, an outside address, an em dash, a comment in the compact copy, or a page without a card on the index.

## Version numbers: raise them in every delivery
Readers see a number after each page's name, such as "(v12.2)". Chris asked on December 30, 2026 that it is kept up to date.
1. Finish your changes to the pages.
2. Run `python3 build.py`. If a page's own files changed, its last line names the page.
3. Run `python3 build.py --raise ci12 graph1` with those names. It adds one to the last number (12.2, 12.3, ... 12.9, 12.10) and builds again.
4. Did a change in `src/lib/` alter what readers see or can do on a page? The build cannot tell. Raise those pages too.
5. Raise a page once for each delivery, not for each edit. If you edit it again before you deliver, set its number back in `src/versions.json` first, then raise it.
6. `python3 tests/check_versions.py` fails if a page changed and its number did not.

- **The first number goes up only when Chris says so.** File names and addresses never change with it.
- The numbers are in one place, `src/versions.json`. `source` there is a code for the page's files, so do not edit it.
- A new page starts at 1.0. Add `{"version": "1.0", "source": ""}` for it, then use `--raise`, which leaves the first number at 1.0.
- `writeup2` takes its files from `writeup1`, so both usually go up together. Its 2 means the second page, not version 2.
- The text editor keeps its own series, which was already at v2.0. In its source the number is written as `{{version}}`.
- The front page has no number.

## Where things are
| Thing | Place |
|---|---|
| Public site | https://statsims.github.io/stats-sims/ (Chris uploads the files himself) |
| Private copy | Claude artifact, https://claude.ai/artifact/DS5RP319L3mMcW5aHPc4gg. **Still the version from before the rebuild** |
| Source | `stats-sims-source-PRIVATE.zip` |
| Finished site | `stats-sims-site.zip`: `index.html`, `LICENSE.txt`, 5 files in `lib/`, 36 in `sims/` |

## Where to change something
| To change | Edit |
|---|---|
| Wording on a page | `src/pages/<page>/page.html`, or `content.js` for tasks, questions and word meanings |
| What a page does | `sim.js` in its folder. The largest pages (`explore1` `graph1` `writeup1` `clustering1`) have a `sim/` folder: numbered files, read in that order. The first one lists them |
| The version number on a page | `src/versions.json`, with `build.py --raise`. See above |
| Practice data | `data.csv` in the page's folder, or for `graph1` the files in `data/` |
| Either Write-Up Lab | `src/pages/writeup1/`. `writeup2/variant.json` lists the few texts that differ. **Check both pages after a fix** |
| A card, a topic, search words, the nine stops, page order | `src/index/content.js` |
| A card's picture | `src/index/sim/01-pictures.js` |
| The look of the front page | `src/index/style.css`. It does not use `theme.css` |
| Text editor | `src/editor/textedit15.html`. Data Mode is the block that starts with "Data Mode: read a table". A graph's options are in `GRAPHS` |
| The meaning of a dotted word that several pages share | `src/lib/terms.js`. A page can still have its own words, or its own version of one, under `terms` in `content.js` |
| A formula or a random draw | `src/lib/stats.js` |
| How graphs look or work | `src/lib/chart.js` |
| Tabs, tasks, questions, saving, the footer | `src/lib/page.js` |
| An equation that changes with the reader's choices | `Page.equation` in `page.js` writes the line, and `.live-equation` in `theme.css` styles it. The page's `sim.js` chooses the terms. Names and meanings are in its `content.js` |
| Colors, spacing, phone layout | `src/lib/theme.css` |
| Graph Builder: when a control shows | `APPLIES` in `src/pages/graph1/sim/27-controls.js` |
| Graph Builder: which graph fits which columns | `src/pages/graph1/sim/22-graphs.js` |

**To add a page:** make its folder in `src/pages/`, add it to a topic in `src/index/content.js`, and draw its picture. The build counts the pages for the texts on the index.

**Index categories**
| Category | Pages |
|---|---|
| Collect data | `design1` `sampling1` `missing1` |
| Describe data | `variables1` `centers8` `corr3` |
| Chance and samples | `probability1` `dists3` `regmean1` `sampdist6` `ci12` `boot1` |
| Test a claim | `hypothesis3` `cisig6` `UnlikelyOutcome18` `effect12` `multitest1` `equiv1` `bayes1` |
| Compare and explain | `anova1` `categorical1` `ols4` `linearmodel7` `logistic1` `dag9` `quasi1` |
| Put it together | `method1` (tagged In development) `explore1` `writeup1` `writeup2` |
| In development | `diagnostics1` `interaction1` `advreg2` `clustering1` |
| Useful utilities | `graph1` `textedit15` |

**How the index opens a page:** it loads the page in a frame inside itself. Pages send messages to the index to open another page (`statssims-open`) and to save a file (`statssims-save`, answered by `statssims-saving` and `statssims-saved`). Keep these names, although they have an s more than the site.

## Rules that are easy to break
- `lib/` must be on GitHub next to `sims/`. No page works without it, except the text editor and the index.
- Library links carry a version taken from the file's content, so browsers never mix old and new files.
- The site is spelled "StatSims" wherever a reader sees it.
- The Graph Builder refuses data that do not line up with their names. It never guesses. Red means nothing loaded, yellow means loaded but needs a look, green means it lines up.
- In a matrix, say "the diagonal" or "a column paired with itself", never "autocorrelation".
- In the Graph Builder, lines and bands that use `mean`, `sd` and the like take every row, not each group. `groupNote` in `10-overlays.js` says so when a graph has groups, and `cutNotes` says when a band runs past its axis. Keep both when you change how bands are drawn. They must not go in an item's `note`, because an item with a `note` counts as not drawn.
- Errors while the Graph Builder draws are caught, and the page says "This combination could not be drawn". A test must check that a graph is there, and not only that there were no errors.
- The Graph Builder's page header blocks all outside connections.
- The Graph Builder has its own axes, legends and small graphs (parts 7 to 11), because readers can change nearly everything about them. It shares the statistics, page helpers, style and the functions that write SVG.
- The Graph Builder needs an em dash inside its LaTeX code, so `25-export.js` makes it with `String.fromCharCode`.
- The linter gives warnings about long functions in the Graph Builder, and no errors.
- The Published Studies section of `method1` cites 8 real papers. Two about the minimum wage (Neumark and Wascher; the Card and Krueger reply) were read only as abstracts.

- Intro boxes fold on phones by themselves: `startIntroBoxes` in `page.js` handles every `.concept-row`.
- In the Correlation Explorer, `folds` in `content.js` lists the controls that a lesson keeps under "More controls".

- In the text editor, menus and typed commands draw with the same functions (`drawColumns`). Keep it so. `data_test.py` compares them.
- Data Mode holds the table in memory only. Never write it to the draft or to browser storage.
- Data Mode has its own copy of the Graph Builder's reading rules, because the editor is one file. Fix both when a rule changes.

- A page that is not a lab shows dotted words after `Page.addTerms(CONTENT.terms)` or `startLab`. The shared meanings are always there.
- The Hypothesis Testing Lab and the Correlation Lab have lessons instead of tasks. Their addresses are still `hypothesis3` and `corr3`. On their Explore on Your Own tab, each tool shows the graph and controls of one lesson. The tools and ideas are under `tools` in `content.js`. `data-lessons-only` marks what the tab leaves out. `Page.exploreCard` fills the card at the top, here and in every other lab.
- In the Effect Size Explorer, `data-tab` on a control says which tab shows it. In the Random Numbers Explorer, the main sliders move to the tab that is open.
- **Where an equation or model is shown, it stays on screen and follows every choice** (Chris, December 30). When you add a control, check the equation too. Blue is the term to watch. Say in words what a color says.
- In the Data Exploration Lab, orange terms came after the seminar. The list is `AFTER_SEMINAR` in `sim/6-explain.js`.
- The editor's row filter lives in `table.filter`. Every graph and table prints it under its title. A new file clears it.
- Calculator Help and Data Help are filled from `CALC_HELP` and `DATA_HELP`. When you add a function or a command, add it there and in the menu. `data_test.py` fails if a calculator function is missing.
- `data_test.py` makes random data. Naming parts of it (`tables screen`) gives other data than a full run, so do a full run before you deliver.
- In the text editor, a histogram's bars touch and a bar chart's bars stand apart. Both use `stackFrames`.
- `build.py` copies the tab icon from the index into every page except the text editor.

**How the tests treat the new wording:** six explorers were rewritten (`REWORDED` in `tests/helpers.py`). There the tests compare every number with the old site, and check that a sentence holds no number that the old page did not have. Single corrected sentences are in `CORRECTED` in the same file, old and new side by side. Add a sentence there after you correct one.

## Limits
Tested in Chrome only, on Linux. Not tested: Safari, Firefox, real phones, screen readers, and a page with linked files inside the Claude artifact.

## Open items
None of these is approved, and new features are paused. Ask Chris first.
1. From Chris's own list: should "Check this one" notes turn the message box yellow?
2. From the same list: with the new default, "Number of rows in the pair" shows the same number in every cell. Switch the default, or add a note?
3. From the same list: a shared library for reading data.
4. `sims/apa1.html` is an old file that should be deleted from GitHub.
5. The Graph Builder's stacked bars show counts and percents only. They cannot stack totals of a number column.
6. McDonald's omega and factor analysis are possible future labs.
7. The Claude artifact still has the old version.
8. The Bayesian vs. Frequentist Explorer also has lessons, so by the same rule it could be called a lab. It would then need an Explore on Your Own tab.
9. The "Ideas for later" in the review document.
