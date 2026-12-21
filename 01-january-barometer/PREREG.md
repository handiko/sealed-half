# The lock: January Barometer, version 1

**What this is:** I wrote this before testing 1988-2025. It says what I will test and what counts as a pass. After it is published, the rules can't change.

Author: Handiko (Sealed Half) · Written: 21 December 2026
Proof of date: the GitHub Issue that links to this file

## 1. The claim
"As January goes, so goes the year." If the S&P 500 rises in January, the rest of the year should be good. If it falls, the rest should be bad. (Yale Hirsch, Stock Trader's Almanac, 1972)

## 2. The rule I am testing
1. Compare the S&P 500's last close in January with its last close in December.
2. **January up:** hold US stocks from the first trading day of February (at the close) to the last trading day of December (at the close).
3. **January down or flat:** hold US Treasury bills, a safe cash investment that pays interest, over the same period.

January is left out of both sides of the comparison. There are no settings to tune, and I tried only this one version.

## 3. What I compare it with
**Buy and hold:** stocks from February to December every year, with dividends and the same trading costs.

## 4. Data
| What | Source |
|---|---|
| January's direction | S&P 500 index, Yahoo Finance |
| Stock returns with dividends, and Treasury bill interest | Kenneth R. French data library (whole US market) |

- First half, already seen: 1950-1987
- **Second half, sealed until this is published: 1988-2025**
- Trading cost: 0.05% per buy and per sell
- Data file fingerprint (SHA-256): `82e5448e9bf64125f0c999a3e48549d41114575adafb50a12a7dbc5ea74bd786`

**Test code fingerprints (SHA-256).** The code is published with the article. These prove it didn't change after this lock.

| File | Fingerprint |
|---|---|
| lab/data.py | `87710dcbc24f6f3a4580f037e797cb0c98fb17ae7ae856f1f3ad15cb12d4b8f6` |
| lab/engine.py | `856bbaaebcac4286d75b01557ec44fe20a1cf57c3af48cc37e2212054d939a8e` |
| lab/calendar_rules.py | `de928fc174f35dbabc75f958dba1c4f6f1c70c1ca3ac46502749a0a55c15e2b9` |
| strategy.py | `d5f284fefd32a12b4c4c2de83a031a0608455e68df5c48f1cd91eb9d152bc67c` |
| config.toml | `d2ebe2e5285459ea9ae41d45d64df403463e03fbc2e4674dcee1799f94fac3ff` |
| strategy.pine | `08e92d895152b78218aa5022c7c8a7959aba0c707c0e98489f82a0e38d13dc14` |

## 5. Pass or fail
In 1988-2025, the rule **passes only if**:
1. it ends with more money than buy and hold, counting dividends, interest and trading costs; **and**
2. it beats at least 95% of 10,000 random versions that hold cash in the same number of years.

It must also pass my three standard checks:

3. it makes a profit;
4. its worst fall is no more than 1.5 times its worst fall in 1950-1987 (that fall was 33.1%, so the limit is about 49.7%);
5. it still makes a profit when the market's average daily gain is removed.

**If any of these five fails, the verdict is "dead".**

## 6. Trying to break it
| Test | It survives if |
|---|---|
| Double the trading costs | It still makes a profit |
| Shuffle the years to see how uncertain the up/down January gap is | The low end of the range is still above zero |
| Remove any single year | The answer to "more money than buy and hold?" never changes |
| Buy one day later | It keeps at least half its profit |
| Use each of the other 11 months as the signal | January has the biggest gap of all 12 |
| Run it on 1928-1949 | It ends with more money than buy and hold |

If all five checks in Section 5 pass: 0-1 failures here means **tradeable**, 2-3 means **maybe**, 4 or more means **dead**.

I will also report 1973-2025, the years after the rule was published. It can't change the verdict.

## 7. What this test can't prove
The rule only acts after a down January. The first half had 15 of those, and I expect a similar number in the second. That is little evidence, so "dead" means "not proven, so I won't trade it", not "proven false".

I left out foreign markets. Their free index data mostly lacks dividends and matching interest rates, so the comparison wouldn't be fair.

## 8. What I already knew
- **The rule did well in the first half (1950-1987).** With dividends, interest and costs, it made a profit of $630,847 on $10,000, against $304,710 for buy and hold. It beat almost all of the random versions, and January had the biggest gap of all 12 months.
- A simple version (no dividends, interest or costs) turned $10,000 into $138,910, against $88,064 for holding February to December.
- TradingView made the same 23 first-half trades. One of them, 1980, differed by 1 percentage point because TradingView's January closing price is different.
- The rule was published in 1972, so 1950-1971 may have helped create it.
- The Almanac's published record covers 1950-2025, including my second half. It reports 12 major errors, nine of them since 2001.
- Published studies disagree: a 2006 study supports the rule, and several later ones don't.
- I know which years had famous crashes.

So the second half is new to this test, but not completely unknown to me.

## 9. My guess before testing
About 75% likely to fail.

## 10. Real money
I don't trade this rule. If it fails, I won't start.

## Changes after publishing
Only bugs may be fixed. Every fix is listed here with the results before and after it.

- None yet
