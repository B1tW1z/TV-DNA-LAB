#  TV DNA Lab

Forensic analysis of 2,400+ top-rated TV shows - what makes them tick, which ones the algorithm buried, and how their plots cluster into natural genres.

## What's Inside

| Section | Description |
|---|---|
| Distributions | Rating, vote count, popularity at a glance |
| Rating vs. Popularity | Proves they're nearly uncorrelated (r ≈ 0.05) |
| Binge Index | Custom score: `0.5×rating + 0.3×votes + 0.2×popularity` |
| Hidden Gem Detector | High quality, low radar — surfaces buried masterpieces |
| Decade Report Card | 70+ years of TV quality evolution |
| NLP Genre DNA | TF-IDF → LSA → KMeans — 7 genre clusters from plot text alone |
| TV Universe Map | 2D similarity map of all shows |
| Cluster Profiles | Top keywords + best shows per genre |


## Dataset

`top_rated_tv.csv` — fields: `name`, `first_air_date`, `overview`, `popularity`, `vote_average`, `vote_count`

---
