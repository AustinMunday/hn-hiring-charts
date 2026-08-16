# Fifteen years of "Ask HN: Who is hiring?"

Every monthly Hacker News hiring thread since April 2011, charted.
**185 threads, 94,807 job posts, no gaps.**

Live: https://austinmunday.github.io/hn-hiring-charts/

## Findings

- **Salary disclosure is not a steady rise.** 10% in 2018, collapsed to 4.1% in 2020,
  passed its old peak only in 2023.
- **Hiring volume never recovered.** Down 66% from the 2021 peak, flat at 2014 levels
  for three years.
- **Hybrid finally caught onsite**, 0.6% of posts in 2019 to 21% now.
- **Tech did not leave the Bay, it left the suburbs.** Mountain View, Palo Alto and
  Menlo Park fell 9.2% → 1.0%, monotonically.
- **Three in five posts now mention AI**, up from a flat 17% before 2022.

## Data

`data/` holds the analysis-ready CSV behind every chart, including
`salary_labels.csv` — the hand-labelled sample used to score the salary extractor,
so you can check it yourself.

## Method notes

Threads enumerated via the Algolia HN Search API; each thread's full comment tree
pulled in one request. Full details, measured extractor accuracy, and the known traps
are in [FINDINGS.md](FINDINGS.md) and on the page.

Charts are CC-BY — reuse with credit to [@AustinMundayTV](https://x.com/AustinMundayTV).
