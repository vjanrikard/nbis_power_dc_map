# Nasdaq-100 news sentiment

Feeds the news sentiment section in tab 11 of the Alpha Portal.

1. `.github/workflows/nasdaq-sentiment.yml` runs four times each weekday.
2. `run.mjs` finds headlines through the [GDELT Project](https://www.gdeltproject.org/), whose terms allow republishing with a citation and a link.
3. Claude scores only headlines it has not scored before.
4. The result goes to `nasdaq_sentiment.json` on the `nasdaq-data` branch, which the page reads. `main` is not touched.

## Setup

- Repository secret `ANTHROPIC_API_KEY` (required). Without it the job stops with a warning.
- Repository variable `SENTIMENT_MODEL` (optional). Default: `claude-opus-5-6`. `claude-haiku-5-5` costs much less.

To run it by hand: Actions → Nasdaq sentiment → Run workflow.

## The score

Each headline gets -2 to 2 for its likely effect on the index today. The total is the plain average of relevant headlines from the last 24 hours, scaled to -100 to 100. The file keeps one year of scores, so they can be tested against prices later. Until then the score is not a trading signal.
