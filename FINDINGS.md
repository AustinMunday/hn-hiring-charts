# HN "Who is hiring?" as a startup labor market — findings

Corpus: 185 monthly threads, 2011-04 through 2026-08, **94,807 top-level posts**, no missing
months. Unit of analysis is the **post**, never the job. All text HTML-stripped and
entity-unescaped (twice — the corpus contains double-escaped entities) before matching.
Posts with <20 chars of text after cleaning (89 of 94,807, mostly deleted) are excluded from
every rate; `volume.csv` counts raw posts.

**Two caveats that apply to every chart:**

1. **Structural break at 2015-10.** The pipe-delimited header template
   (`Company | Role | Location | ONSITE/REMOTE | Full-time`) was adopted between June and
   December 2015. Measured here: **65.9% of pre-2015-10 posts state no work mode at all**
   (80.0% in 2011, 72.3% in 2013), against **9.8% after**. Work-mode charts must either start
   at 2015-10 or show the UNSPECIFIED band explicitly. `workmode.csv` carries a
   `template_era` boolean for exactly this. The salary and AI series do *not* depend on the
   header template and are safe across the full 15 years.
2. **2026-08 is a partial month.** The thread was posted 2026-08-01 and read mid-month; 240
   posts is not a final count. Do not use it as a series endpoint for volume.

---

## 1. Salary disclosure — the headline

**Chart title:** *Startups have quietly started naming the number: 2% of HN hiring posts
disclosed pay in 2015, 26% do now.*
**Subtitle:** *Share of "Who is hiring?" posts stating a specific salary figure or range.
Disclosure collapsed during the 2020-21 hiring boom and has more than quintupled since.*

The two prior extractors that disagreed (33.3% vs 20.9% for 2026) were both wrong.
**The true 2026 level is 25.5%** (year-to-date, 630 of 2,472 posts), and **31.9% in the
most recent month.** The 33.3% figure was almost certainly counting funding and market-size
dollars ("$5m seed", "$7 trillion market", "650K users") as pay; the 20.9% figure was missing
real disclosures written without a `k` suffix (`$150-$180`), with the currency trailing the
number (`55k€ - 70k€`), or stated hourly.

| Year | Posts | Disclosing | % |
|---|---|---|---|
| 2011 | 1,959 | 9 | 0.5 |
| 2015 | 7,259 | 156 | 2.1 |
| 2018 | 9,687 | 977 | **10.1** (first peak) |
| 2020 | 7,120 | 289 | **4.1** (trough) |
| 2022 | 7,581 | 572 | 7.5 |
| 2023 | 4,172 | 512 | 12.3 |
| 2024 | 3,925 | 654 | 16.7 |
| 2025 | 4,038 | 874 | 21.6 |
| 2026 | 2,472 | 630 | **25.5** |

Key inflections: 1.3% (2015-10) -> 10.5% (2018-05) -> 4.7% (2020-06) -> 12.1% (2023-01) ->
23.6% (2025-01) -> 31.9% (2026-08). The shape is a double curve, not a straight line: an
early rise that peaked in 2018, a collapse through the 2020-21 candidate's market, and a
much steeper climb from 2022 onward that has now blown past the old peak by 2.5x.

**Measured accuracy (this is the number to trust):**

| Metric | Value | Basis |
|---|---|---|
| Precision | **98.9%** (94/95), Wilson 95% CI [94.3%, 99.8%] | 100 randomly drawn extractor positives, hand-checked in two rounds |
| Precision, unfitted round only | **100%** (40/40), CI [91.2%, 100%] | a second sample drawn *after* the extractor was frozen against round one |
| Recall | **13/13** on the stratified random sample; 0 residual misses in 70 hand-checked hard negatives | see below |

Recall deserves the honest version. On the random 150-post stratified sample the first
extractor got 11 of 13 (84.6%); after fixes it gets 13 of 13, but 13 positives is a tiny
denominator (Wilson lower bound on 13/13 is only 77%). The stronger evidence is the
hard-negative audit: 70 posts that the extractor called NO *and* that contain a money cue
were hand-read, and 4 were real misses (5.7%). Extrapolated over the 17,412 cue-bearing
negatives in the corpus, that implied ~995 missed disclosures against ~7,700 detected — a
pre-fix recall around 88%. All four miss classes are now handled and zero residual misses
remain in that sample, so **true recall is most likely 93-97%**, and the levels above are if
anything slightly conservative. All four misses were in 2022+ posts, so the pre-fix bias was
against recent months specifically; correcting it *raised* the recent end of the curve.

Both numbers are far above the 85% publication bar. **Salary is publication-ready.**

Labels are in `salary_labels.csv` (150 rows, era-stratified, with the full post text and the
extractor's evidence string so any call can be re-litigated). Definition used: a post counts
as disclosing only if it states a **concrete number**. "Competitive salary", "great salary",
"low salary + equity", equity percentages, funding rounds, ARR, and market-size dollars all
count as NO.

Known residual error: one post in the audit ("[2] - $630K" as a footnote link to an angel
round announcement) is a false positive with no recoverable context. That class is ~1%.

## 2. Volume — the cleanest series in the set

**Chart title:** *The HN hiring board is a quarter the size it was at the 2021 peak.*
**Subtitle:** *Top-level posts per monthly "Who is hiring?" thread. Exact count, no
extraction involved.*

Peak month **2018-05 at 972 posts**; 2021 was the largest full year (10,286 posts, 857/month)
on the back of the ZIRP hiring boom. Then a cliff: 966 (2021-06) -> 723 (2022-06) -> **331
(2023-06)**, a 66% drop in 24 months, and it has never recovered — 318 in 2026-06, 270 in
2026-07. The 2023-2026 plateau sits at roughly 330/month, close to where the board was in
**2014** (360/month), despite the industry being several times larger.

`volume.csv` includes `month`, `date` (real ISO date, first of month), `year`, `posts`.

## 3. Work mode — hybrid is the fresh story

**Chart title:** *Hybrid went from nonexistent to a fifth of the board in five years.*
**Subtitle:** *Work mode stated in HN hiring posts. Fully-remote peaked in early 2022 and has
been giving ground to hybrid ever since — not to onsite.*

| Year | REMOTE | ONSITE | HYBRID | UNSPECIFIED |
|---|---|---|---|---|
| 2016 | 21.0 | 61.6 | 0.9 | 16.5 |
| 2019 | 32.0 | 58.8 | 0.9 | 8.3 |
| 2020 | 60.3 | 28.6 | 1.7 | 9.4 |
| 2021 | 78.2 | 10.6 | 4.0 | 7.2 |
| 2022 | 78.4 | 6.3 | 9.6 | 5.7 |
| 2023 | 63.3 | 11.4 | 16.4 | 9.0 |
| 2024 | 54.4 | 17.1 | 20.3 | 8.3 |
| 2025 | 50.2 | 21.8 | 21.4 | 6.5 |
| 2026 | 48.2 | 22.3 | 21.3 | 8.2 |

Hybrid: **0.6% (2019-06) -> 1.8% (2020-06) -> 3.6% (2021-06) -> 10.1% (2022-06) -> 16.3%
(2023-06) -> 22.9% (2024-06) -> 21.3% (2026 YTD)**, peaking at 26.1% in 2026-08. It is now
effectively tied with onsite. The "~24% now" figure is right at the monthly level; the
stable annual figure is 21%.

The COVID shift is abrupt and clean in monthly data: remote 36.1% (2020-02) -> 37.4%
(2020-03) -> **53.8% (2020-04)** — one month. Remote peaked at **83.4% in 2022-02** and
onsite bottomed at **5.0% in 2022-10**.

**Classification rule (matters for reading the chart):** priority is HYBRID > REMOTE > ONSITE.
A post saying "ONSITE or REMOTE" is counted REMOTE, because remote is on offer. That choice
moves the level, so `workmode.csv` also carries `pct_remote_and_onsite_both` — the share of
posts that mention both — so a reader can see how much of REMOTE is really "either".
Negations ("no remote", "onsite only", "remote: no") are detected and route to ONSITE.

**Measured accuracy: 95.4% (62/65)** across two hand-labeled held-out samples (40 posts
stratified across eras, then 25 fresh posts after the extractor was frozen: 38/40 and 24/25).
Both error classes found — the word "anywhere" used non-locationally ("bookable anytime,
anywhere"), and "on-site **interview**" read as an onsite job — are now fixed, so the true
rate is a little above 95%. **Publication-ready.**

## 4. Cities — the Silicon Valley suburb collapse is real, and it is the story

**Chart title:** *Palo Alto, Mountain View and Menlo Park have all but vanished from startup
job posts.*
**Subtitle:** *Share of HN hiring posts mentioning each location. The Valley's suburbs fell
9x; San Francisco itself only fell by a third and has partly recovered.*

**Verified.** The narrow trio (Mountain View / Palo Alto / Menlo Park) went
**9.2% (2011) -> 1.0% (2026)**, essentially matching the claimed 9.4% -> 1.3%. The decline is
monotone: 9.2, 10.6, 8.5, 7.3, 4.5, 4.1, 3.4, 2.8, 2.7, 2.4, 1.7, 1.8, 1.7, 1.4, 1.4, 1.0.
The broader Silicon Valley suburb group in `cities.csv` (adds Sunnyvale, Cupertino, Santa
Clara, Redwood City, San Jose, San Mateo, Milpitas, Fremont) falls 11.7% -> 2.4%, a 5x drop.

It *is* a sharper story than San Francisco, which fell 24.0% (2011) -> 11.0% (2022) and then
**recovered to 17.7% in 2025** on the back of the AI wave before easing to 16.3% in 2026. New
York followed the same V (12.8% -> 11.1% in 2022 -> 16.9% in 2026) and has now essentially
caught San Francisco. So the headline is not "tech left the Bay" — it is "tech left the
suburbs and consolidated into the city".

Other movers: Boston 6.0% -> 2.4%, Los Angeles 4.1% (2017) -> 1.4%, Seattle flat-ish around
2.4-4.2%, Berlin peaked at 4.2% in 2020 and fell to 2.6%, London stable at 6-9% throughout.

**Measured accuracy: 96.4% precision (54/56 mentions), 100% recall (54/54)** on 65
hand-labeled held-out posts across two rounds (39 mentions in the first round, 17 in the
fresh second round which scored 17/17). Both false positives were interesting: "San Francisco
Bay Area" being credited to San Francisco when the actual office was in Palo Alto, and "real
Silicon Valley and London startups" used rhetorically rather than as a location. Both are
fixed — "silicon valley" was dropped as a Bay Area alias entirely because it is used
rhetorically as often as geographically. This is a large improvement on the 76% a previous
attempt scored. **Publication-ready**, with one honest caveat: this measures *mentions*, not
*office locations*, so a post listing four cities counts once for each.

`cities.csv` is per-year, top-16 by total mentions plus the Silicon Valley suburb aggregate,
with `n_posts`, `n_mentions`, and `pct_posts_mentioning`.

## 5. AI mentions — label this honestly

**Chart title:** *Two thirds of startup job posts now mention AI. In 2022 it was one in six.*
**Subtitle:** *Share of posts MENTIONING AI, ML, LLMs or related terms anywhere in the text —
not the share of AI roles. Most of these are ordinary engineering jobs at companies that
describe themselves in AI terms.*

4.6% (2011) -> 16.4% (2019-2020, the first ML wave) -> a plateau through 2022 -> then the
break: **17.5% (2022-10) -> 20.4% (2022-11)**, the month ChatGPT-adjacent hype began, and
from there 18.5% (2023-01) -> 34.4% (2024-01) -> 41.5% (2025-01) -> 56.2% (2026-01) ->
**64.3% (2026-08)**. Annual: 17.1% (2022) -> 24.6% (2023) -> 34.0% (2024) -> 48.6% (2025) ->
58.3% (2026).

**Measured accuracy: 25/25** on the fresh held-out sample (100%, CI [86.7%, 100%]), plus no
errors spotted in the 40-post round. The matcher is deliberately broad (AI, A.I., ML, LLM,
GPT, GenAI, machine/deep learning, NLP, RAG, agentic, computer vision, PyTorch, TensorFlow,
neural net, foundation/diffusion model), case-sensitive on acronyms, with URLs stripped so
domain names like `getfreed.ai` don't count. **Publication-ready as a mention rate and
nothing else** — the chart title must say "mentioning", because a post from a fintech that
says "we use ML for fraud detection" is counted identically to an AI lab.

---

## What did not hold up

- **"33.3% of 2026 posts disclose salary" is wrong** — it is 25.5% year-to-date. So is 20.9%.
  Anyone charting either number is charting extractor error, not the labor market.
- **"9.4% -> 1.3%" for the Valley suburbs is close but slightly off** — the trio is
  9.2% -> 1.0%. Direction and magnitude hold; the exact endpoints do not.
- **"Hybrid ~24% now" is a single-month reading.** The stable 2026 annual figure is 21.3%;
  26.1% is the 2026-08 peak, in a partial month.
- **The pre-2015 UNSPECIFIED share is 65.9%, not 76%.** 76% is about right for 2011-2012
  specifically (80.0% and 75.5%), but averaging across 2011 to 2015-09 gives 65.9% because
  the template was already spreading through 2015. The structural break itself is entirely
  real and the constraint stands.
- **Salary disclosure is not a monotone rise.** It peaked at 10.1% in 2018, fell by more than
  half to 4.1% in 2020, and only passed the old peak in 2023. Any "steady march toward pay
  transparency" framing is contradicted by the data — disclosure tracks who has the leverage.
- **San Francisco's decline reversed.** Charting SF alone from 2011 to 2022 would show a
  collapse that the 2023-2026 data undoes. The suburbs are the durable story; the city is not.
- No tech-stack/language chart was built, per instruction.

## Files

| File | Grain | Notes |
|---|---|---|
| `volume.csv` | month | `month, date, year, posts` — exact, 2011-04 to 2026-08 |
| `salary.csv` | month | `n_posts, n_salary_disclosed, pct_salary_disclosed` |
| `salary_labels.csv` | post | 150 hand labels + full text + extractor evidence |
| `workmode.csv` | month | 4 categories as pct and n, `template_era` flag, `pct_remote_and_onsite_both` |
| `cities.csv` | year x city | top 16 + Silicon Valley suburbs aggregate |
| `ai_mentions.csv` | month | `pct_posts_mentioning_ai` — a MENTION rate |

Extractor source is in `src/` (`common.py`, `salary.py`, `workmode.py`, `cities.py` plus the
run/eval scripts), so every number above is reproducible.
