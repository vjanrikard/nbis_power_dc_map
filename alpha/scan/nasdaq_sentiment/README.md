# Nasdaq-100 news sentiment

Feeds the news sentiment section in tab 7 of the Alpha Portal.

1. `.github/workflows/nasdaq-sentiment.yml` is scheduled four times each weekday, but GitHub often starts it hours late or not at all. A scheduled Claude task also starts it before the US open, with a `repository_dispatch` event of type `nasdaq-sentiment`.
2. `run.mjs` reads the last 24 hours of article lists from the [GDELT Project](https://www.gdeltproject.org/), whose terms allow republishing with a citation and a link. It uses the raw files because GDELT's search API blocks most requests from GitHub's servers.
3. Claude scores only headlines it has not scored before.
4. Claude groups relevant headlines about the same event, so each event counts once however many sites cover it.
5. The result goes to `nasdaq_sentiment.json` on the `nasdaq-data` branch, which the page reads. `main` is not touched.

## Setup

- Repository secret `ANTHROPIC_API_KEY` (required). Without it the job stops with a warning.
- Repository variable `SENTIMENT_MODEL` (optional). Default: `claude-haiku-5-5`. `claude-opus-5-6` costs about 40 times more per token. Changing the model scores the last 24 hours again.

To run it by hand: Actions → Nasdaq sentiment → Run workflow.

## The score

Each headline gets -2 to 2 for its likely effect on the index today. An event gets the average of its headlines. The total is the plain average of events from the last 24 hours, scaled to -100 to 100. There is no score with fewer than 10 events, and none for a driver with fewer than 3. The page then says so and still lists the headlines.

The file keeps one year of scores with the model that made them, so they can be tested against prices later. Until then the score is not a trading signal. Runs without a score are left out of that history. When the way the score is computed changes, raise `METHOD` in `run.mjs`. That removes older scores, which are not comparable.
