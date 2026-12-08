# pm-news-feed-data

Public data for the PM Compass PM News feed (https://pmcompass.jp/news/feed).

- `feed-data.json`: `{generated_at, period_start, period_end, articles}`
- Articles contain only headlines, summaries / selection notes, source names, dates and original-article links. No article body text is stored here.
- Updated daily by bot commit (`harks-ai-agent[bot]`) from the PM News daily generation pipeline. English articles whose translation is pending/failed are excluded by the public quality gate.
