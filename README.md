# When Netflix adapts a book, does anyone go looking for it?

**MSc thesis · KEDGE Business School · in progress**
*Streaming Adaptations and Online Search Interest in Books: An Event-Study Analysis*

Everyone "knows" a Netflix adaptation sends people back to the book. I wanted to check whether that's true, and what happens to that interest over time, using public data.

&nbsp;

## Where it's at

| | |
|---|---|
| ✓ | **Sample built:** 101 books adapted by Netflix, after exclusions and replacements |
| ✓ | **Google Trends collected:** one continuous monthly window per book, 12 months before and 12 months after release |
| ✓ | **Goodreads collected and verified:** rating, ratings count, reviews count and first publication year for all 101 books; release dates double-checked |
| ✓ | **First full analysis run:** event-time chart, main model, event study, robustness checks, placebo test, group and genre comparisons |
| ✓ | **Literature review written**, ending in a gap table and the research hypotheses |
| ✓ | **Full draft written:** methodology, results, discussion and conclusion |
| ✎ | **Now:** the draft is with my supervisor |
| ○ | **Next:** final submission and defence |

&nbsp;

## The approach

- **One question per book:** how did interest in this book change in the months around its Netflix release, compared with its own months before?
- **Search interest as the signal.** Book sales data isn't public, so the thesis measures Google search interest. It is a signal of attention, not of sales.
- **Careful about cause.** An event study (PPML with book fixed effects) shows how search interest moves around a release. With no control group, the thesis reports associations, not causes.
- **Stress-tested:** a placebo test (fake release dates), robustness checks, and comparisons by genre and by group of books.

## Data

| Source | What it gives | Why |
|---|---|---|
| Google Trends | Monthly search interest, searched as book title + author | A public, consistent proxy for attention to the book |
| Goodreads | Rating, ratings count, reviews count, first publication year | Book characteristics used to compare groups |
| Netflix release dates | Release month for each adaptation | The event each window is centred on |

## Coming to this repo

The analysis notebook, the cleaned datasets and the figures will be added once the thesis is final.

&nbsp;

---

Made by **Vigneshwari Nalla (Vee)** · MSc Data Analytics for Business, KEDGE Business School
[website](https://vigneshwari2408.github.io/vigneshwari-portfolio/) · [linkedin](https://www.linkedin.com/in/vigna24/) · [all projects](https://github.com/vigneshwari2408)
