# 08-ranking-with-ties

Ranking where ties matter, e.g. top scorers with equal scores. RANK vs DENSE_RANK.

Dialect: Postgres.

## Problems to solve: 17 across 5 variations

| Variation | Problems | Easy | Medium | Hard | Syllabus |
|---|---|---|---|---|---|
| [08.1 Second-highest, scalar, NULL if absent](08.1-second-highest-scalar-null-if-absent/README.md) | 3 | 1 | 1 | 1 | 0 |
| [08.2 Nth-highest, parameterised](08.2-nth-highest-parameterised/README.md) | 3 | 0 | 1 | 2 | 0 |
| [08.3 RANK skip vs DENSE_RANK no-skip](08.3-rank-skip-vs-dense-rank-no-skip/README.md) | 3 | 0 | 2 | 1 | 0 |
| [08.4 Ties at the cutoff, top-N returns more than N rows](08.4-ties-at-the-cutoff-top-n-returns-more-than-n-rows/README.md) | 5 | 0 | 4 | 1 | 0 |
| [08.5 NTILE percentile buckets, top 10% / quartiles](08.5-ntile-percentile-buckets-top-10percent-quartiles/README.md) | 3 | 0 | 0 | 1 | 2 |

Real problems: 15 (8 LeetCode, 0 DataLemur, 7 StrataScratch). Syllabus-authored: 2. Links verified: 15/15.

Status: mapped.
