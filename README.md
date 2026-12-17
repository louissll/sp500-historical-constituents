# S&P 500 Historical Constituents

Daily S&P 500 membership from 1996-01-02 to 2026-12-17, using the ticker each company had at the time. So Facebook shows up as FB until 2022-06-08 and as META after that, and Enron is ENE, not the ENRNQ symbol it got after going bankrupt.

I put this together for backtesting without survivorship bias. On any date you get the companies that were actually in the index, including ones that were later bought out, renamed or went bust.

## Files

- `sp500_historical_components.csv`: one row each time the member list changed (`date, count, tickers`). To get the members on a given day, use the last row on or before that date.
- `sp500_ticker_start_end.csv`: the start and end date of each ticker in the index. A blank end date means it's still in. The end date is the first day it was out.
- `sp500_changes.csv`: every addition, removal and ticker change.
- `sp500_current.csv`: today's members with company name, date added and SEC CIK.

## Example

```python
import csv

with open("sp500_historical_components.csv") as f:
    rows = list(csv.DictReader(f))

def members_on(day):
    return [r for r in rows if r["date"] <= day][-1]["tickers"].split(",")

print(len(members_on("2008-09-12")), "LEH" in members_on("2008-09-12"))  # 500 True
```

## Some numbers

- 1,229 different tickers have been in the index since 1996.
- 766 additions, 762 removals and 45 ticker changes.
- The most additions in one year was 54, in 2000. The fewest was 9, in 2003.
- There are 503 members today. Companies with two share classes (GOOGL/GOOG, FOXA/FOX, NWSA/NWS) take up two slots.

The index almost never has exactly 500 members. Across every day in the data:

```
mean   502.0
min    499
max    508   (2017-08-07)
```

Other free lists drop to 487 in the late 90s. That happens when two different companies that used the same symbol get merged into one (BAC was both NationsBank and BankAmerica, for example). Here they're kept separate, so the count stays at 499 or more.

## Sources

- 1996 to 2019: Andreas Clenow's list from *Trading Evolved*, via [fja05680/sp500](https://github.com/fja05680/sp500).
- 2019 to August 2026: the updated daily file in the same repo.
- Since then, plus ticker fixes: Wikipedia's S&P 500 pages.
- Ticker changes: [unliftedq/index-constitution](https://github.com/unliftedq/index-constitution).
- A few tickers from bankruptcies (ENE, LEH, AMR, WM) and the GOOG/GOOGL split I fixed by hand.

The last day matches Wikipedia's current list exactly.

## Limitations

- About half the ticker periods are confirmed against another source. The rest use the symbol from the Clenow list, which is usually right but is sometimes a later ticker for the same company (see the `ticker_source` column). Seven bankruptcy symbols are still unresolved: DALRQ, MTLQQ, MZIAQ, UAWGQ, WCOEQ, VSTNQ and CITGQ.
- Ticker change dates after 2019 can be a few days off.
- `entity_id` is a CIK only for current members.

## License

[CC BY-SA 4.0](LICENSE), because part of the data comes from Wikipedia. Not affiliated with S&P Dow Jones Indices, and no guarantees.
