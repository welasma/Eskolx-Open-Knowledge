---
type: research
cover: https://upload.wikimedia.org/wikipedia/commons/1/1a/Boxplot_vs_PDF.svg
abstract: How much of the uncertainty in a published descriptive statistic comes from the rules the analyst chose rather than from the sample they drew?
keywords:
  - quantile definitions
  - missingness policy
  - multiverse analysis
status: question
area: statistics
project: Phase 01 — Statstical Packages Foundation.md
owner: welasma
created: 2026-11-28
updated: 2026-11-28
author: Umer
tags:
  - numerical-methods
  - tooling
publish-status: draft
---

# Question — Umer

![](https://upload.wikimedia.org/wikipedia/commons/1/1a/Boxplot_vs_PDF.svg)

*One sample, two defensible summaries of it. The picture and the number are not the same act of description. Image: Wikimedia Commons, CC BY-SA 2.5.*

> [!abstract] Abstract
> A published statistic carries two kinds of uncertainty, and only one of them gets a confidence interval. The first is **sampling**: the number would have moved had a different district, a different year, a different forty households been measured. The second is **structural**: the number would have moved had the analyst picked the other defensible rule — the eighth quantile definition instead of the seventh, `drop` instead of `strict`, the centred two-pass covariance instead of the one-pass update, a bin width of 40 instead of 80. This note asks how big that second band is on a small real dataset, whether it is ever wider than the first, and what a package should do about it when it is. The instrument already exists: [[Phase 01 — Statstical Packages Foundation.md|stateskol]] exposes the choices as named, documented arguments, which means the space of alternative summaries can be enumerated rather than argued about. Nothing here is a result. The question is being committed before the data is picked, which is the whole point of writing it down in week 4 instead of week 12.

## The question

**On a small real dataset, does switching between defensible summary rules move the reported number more than resampling the same data moves it — and when it does, is that a documentation problem or a design problem for the package?**

The two outcomes are genuinely different and only one of them is interesting:

- If the rule band always sits **inside** the sampling band, the choice is cosmetic. The fix is a sentence in the docstring and the question dies, which would be a fine answer.
- If the rule band **crosses or exceeds** the sampling band, then a package that silently picks one rule is reporting a number with a hidden error bar attached, and the honest object is the spread across rules, not the single value. That is a design consequence for stateskol, not just a caveat.

The decision I want to be able to make afterwards is which of those two worlds this is.

## Why it matters

The week 1 prompt asks what decision a dataset changes and who pays if it is wrong. The answer for a descriptive package is unglamorous and real: ministry and NGO reports quote a mean, a median, or a percentile of a household measure, an extension officer reads it as fact, and the rule that produced it is nowhere in the document. Hyndman & Fan (1996) counted **nine** defensible sample quantile definitions in wide use and wrote the paper precisely because they disagree on real data. Nobody reading a district summary knows which of the nine they got.

My own four weeks in this repository keep producing the same shape of failure, which is why I picked this question rather than a prettier one:

- On the week 4 pair, the naive $\sum xy$ covariance of a $10^9$-shifted series returns **0.0** where the exact answer is $10/3$. Same bytes, same input, same library — the *algorithm* is the only thing that changed, and it took the entire answer with it.
- The one-pass update that survives it is not exact either: its floor is the ulp of its own running mean ($1.192\text{e-}07$ at $10^9$), so the error is a property of the arithmetic, not of the sample.
- $y = x^2$ over $x = -4 \dots 4$ gives correlation **exactly** $0.0$ while being perfectly determined. A rule that reports "no relationship" here is not noisy, it is confidently wrong, and the plot the rule replaced shows it in one look.

That last case is the week 3 prompt answered: the relationship that survives a plot and dies in a coefficient. See [[Association — Covariance, Correlation and Where Numbers Lie]].

## The switches the package already exposes

These are the knobs a multiverse analysis would enumerate. Values below are read off the code on my open pull requests — **not** `upstream/main`, where `src/stateskol/descriptive.py` is still the 0-byte seed.

| knob | legal values in this build | what it moves |
|---|---|---|
| `policy` | `"drop"`, `"strict"` (`descriptive.py:112`) | which rows exist at all, and therefore $n$ |
| `method` | `"type7"` only (`descriptive.py:283`) | the position convention: which of Hyndman & Fan's nine is meant |
| `ddof` | `0`, `1` (`descriptive.py:288`) | population vs sample divisor |
| algorithm | not a public argument | naive vs two-pass vs one-pass co-moment |

The `method` row is the uncomfortable one and it is why this note has a design half. The signature is `quantile(data, p, method="type7")`: the argument advertises a choice, and asking for anything else raises `UnsupportedRuleError` (`descriptive.py:291`) rather than falling back. That refusal is deliberate — the week 3 lane decided that asking for another rule is asking for another number — but it means the package cannot yet *measure* the disagreement between rules. Any answer to my question has to come from a reference implementation, which puts the result outside the library's own tests.

Two knobs I expect to add this question but do not own: bin width and the shape estimators. `histogram_bins`, `skewness` and `kurtosis` are other lanes' week 4 work and are not in any branch I can read. The list above is what exists, not what the finished multiverse will look like. See [[Histogram Binning and Density Estimation]], [[Shape Estimators: Skewness and Kurtosis]].

## Not decided yet

The project page says no solution before week 6, so the sections a normal research note would fill stay honestly empty, and the gaps are named rather than papered over:

- **Population.** Probably a cross-sectional unit count — regions, zones or woredas — because that is where $n$ is small enough that both bands matter. Not chosen.
- **Data source.** Not chosen, and deliberately not chosen yet, so that the question cannot be bent to fit whichever dataset is convenient. Candidates are a public national agriculture series and a World Bank indicator table. No dataset is committed to this repository and none will be: the note will name a source and a retrieval date, not carry a copy.
- **Method.** Week 6. The shape I expect: enumerate the rule combinations, take the resulting distribution of the reported statistic, and compare its width against a bootstrap interval on the same data.
- **Failure modes of the study itself.** Two are already visible. A multiverse can be **massaged** — with enough knobs, some combination always crosses the sampling band, so the crossing has to be counted over the whole grid rather than reported at one interesting corner. And the grid is only defensible if it was written down **before** the data arrived, which is the reason for committing this note in week 4; Steegen et al. (2016) make exactly that argument for pre-specifying the analysis space.

## What would change my mind

Written now, while it costs something:

1. A rule band that stays comfortably inside the sampling band on every variable I try. Then the answer is "document the rule" and the project is a docstring, not a study.
2. Evidence that the disagreement is dominated by one knob I would not have varied — e.g. only the missingness policy ever matters. Then the question narrows to that knob and the rest is noise.
3. Finding that small-$n$ cases are the only place it matters, since then this is a report about a reporting convention for county-level statistics and nothing wider.

## Open Questions

- Which single knob dominates the spread, and does the ranking survive changing the variable, or only the sample?
- Is there an $n$ below which the rule band is *always* wider than the sampling band, and above which it never is?
- When nine rules are defensible, what should a function do: refuse, return all nine, or return one with the range attached? stateskol currently refuses, which is honest about one thing and silent about the other.
- Does reporting the rule spread make a summary more trustworthy, or does it just move the authority question to the reader?
- Who is the reader who has to make this call — the analyst who chose the rule, or the officer who received the number?

## Revision log

The project page starts this thread in week 1 and asks for a Sunday revision. It did not start on time; weeks 1–3 were not written, and backdating them would make the log a fiction. This is the honest state at week 4.

| Week | Prompt | What changed here |
|---:|---|---|
| 1 | What decision would this dataset change, and who bears the cost if it is wrong? | not written |
| 2 | Which single summary would lie about your data, and to whom? | not written — the naive covariance answering it is recorded in [[Association — Covariance, Correlation and Where Numbers Lie]] |
| 3 | Which relationship survives a plot but dies in a correlation, or the reverse? | not written — $y = x^2$, $r = 0$ exactly, folded into *Why it matters* |
| 4 | Which uncertainty is structural and which is sampling? | **the note opened.** This prompt *is* the question: the rule band is structural, the bootstrap band is sampling, and the whole study is whether they are the same size |

Next revision: Sunday 2026-11-29. Week 5's prompt is "Which count model fits your process, and what does it assume about memory?" — I expect to answer it by narrowing the population, not by changing the question.

## Related Concepts

- [[Phase 01 — Statstical Packages Foundation.md|Phase 01 — Statistical Packages Foundation]] — the project page that sets this thread and the twelve prompts
- [[Population vs Sample]] — the first structural choice, and it is a `ddof` argument
- [[Sampling Bias]] — the band this question sets up against, and the one nobody escapes by choosing a rule
- [[The Data Contract]] — where the policy and method refusals are specified
- [[Association — Covariance, Correlation and Where Numbers Lie]] — the week 4 note, and the algorithm-dependence evidence above
- [[Missing Data Mechanisms]] — MCAR, MAR, MNAR: the assumption that decides what $n$ even means
- [[Histogram Binning and Density Estimation]] — bin width as the clearest structural choice in descriptive work
- [[Shape Estimators: Skewness and Kurtosis]] — the moments most sensitive to which of several definitions you meant
- [[Welford Online Variance (Umer)]] — the univariate update whose stability this study takes for granted
- [[Tukey (1962) — The Future of Data Analysis]] — the argument that the plot is the check on the summary
- [[Box (1976) — Science and Statistics]] — build the check into the method instead of asserting it
- [[Rubin (1976) — Inference and Missing Data]]
- [[Hyndman & Fan (1996) — Sample Quantiles in Statistical Packages]] — the nine definitions, and the paper this question is a measurement of

## References

- Hyndman, R. J., & Fan, Y. (1996). "Sample Quantiles in Statistical Packages". *The American Statistician* 50(4): 361–365.
- Steegen, S., Tuerlinckx, F., Gelman, A., & Vanpaemel, W. (2016). "Increasing Transparency Through a Multiverse Analysis". *Perspectives on Psychological Science* 11(5): 702–712. doi:10.1177/1745691616658637.
- Tukey, J. W. (1962). "The Future of Data Analysis". *Annals of Mathematical Statistics* 33(1): 1–67.
- Chan, T. F., Golub, G. H., & LeVeque, R. J. (1983). "Algorithms for Computing the Sample Variance: Analysis and Recommendations". *The American Statistician* 37(3): 242–247.
- Code under study: [stateskol #21](https://github.com/Eskolx-labs/stateskol/pull/21) (contract), [#27](https://github.com/Eskolx-labs/stateskol/pull/27) (center and spread), [#28](https://github.com/Eskolx-labs/stateskol/pull/28) (numerics).
- Project page: [[Phase 01 — Statstical Packages Foundation.md]], "The research thread" and the twelve weekly prompts.
- Cover image: [File:Boxplot vs PDF.svg](https://commons.wikimedia.org/wiki/File:Boxplot_vs_PDF.svg), Wikimedia Commons, CC BY-SA 2.5.

> [!note] No diagram yet
> A `.tldr` scene belongs here — one axis, the sampling band, the rule band, and the gap between them. It has to be drawn in the vault with the tldraw plugin and verified to render, so it is not faked. `status` stays `question` and `publish-status` stays `draft` until the scene is in and week 6 has given the study a method.
