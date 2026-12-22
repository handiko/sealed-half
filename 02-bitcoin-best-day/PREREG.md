# The lock: Bitcoin's Monday, version 1

**What this is:** I wrote this before testing 2 November 2020 to 20 December 2026. It says what I will test and what counts as a pass. After it is published, the rules can't change.

Author: Handiko (Sealed Half) · Written: December 2026
Proof of date: the GitHub Issue that links to this file

## 1. The claim
Bitcoin has a best day of the week, and it is Monday. A 2017 study by Guglielmo Maria Caporale and Alex Plastun ("The Day of the Week Effect in the Crypto Currency Market") found higher Bitcoin returns on Mondays, using 2013-2017 prices.

## 2. The rule I am testing
1. Buy Bitcoin at Sunday's close.
2. Sell it at Monday's close.
3. Do this every week. Between trades, the money earns the US 3-month Treasury bill rate.

A day runs from midnight to midnight UTC (7:00 am to 7:00 am in Jakarta).

## 3. What I compare it with
**Always holding:** Bitcoin every day, with no trading costs.

## 4. Data
| What | Source |
|---|---|
| Bitcoin and Ethereum daily prices, in US dollars | Yahoo Finance (BTC-USD, ETH-USD) |
| Treasury bill rate | Yahoo Finance (^IRX), the last rate known the day before |

- First half, already seen: 22 September 2014 to 1 November 2020 (319 weeks)
- **Second half, sealed until this is published: 2 November 2020 to 20 December 2026 (320 weeks)**
- Trading cost: 0.1% per buy and per sell, the standard Binance spot fee for regular users
- A missing price is filled with the day before and reported
- Data file fingerprint (SHA-256), as saved on Windows: `e3942aeec18006e2396dee6689d7b573ad516bc654a29727e5b1aceb5fa13a45`

## 5. Pass or fail
I will give two separate answers for the sealed half.

**Question 1: Is Monday real?** Yes, only if the rule beats at least 95% of 10,000 random versions. Each random version holds one random day every week and pays the same costs. Otherwise the answer is "not proven".

**Question 2: Can you trade it?** It is **tradeable** only if question 1 is yes and all of these are true, after costs:
1. it ends with more money than always holding;
2. it makes a profit;
3. its worst fall is no more than 1.5 times its worst fall in the first half;
4. it still makes a profit when Bitcoin's average daily gain is removed and idle money earns nothing;
5. it fails no more than one of the six tests in Section 6.

**Risk check:** the rule is only invested one day in seven, so comparing money alone can be unfair to it. I will also run it with 2x leverage. It pays trading costs on the full position, and borrowing costs the Treasury bill rate plus 5% a year (my assumption). This check passes if the rule earns more per unit of risk (Sharpe ratio) than always holding.

**The trade is a "maybe"**, worth a second study but not worth trading, if question 1 is yes, points 2 to 4 are true, it fails no more than three tests in Section 6, and it passes point 1 or the risk check without being tradeable.

**In every other case the trade is "dead".** The risk check alone can never make it tradeable.

## 6. Trying to break it
| Test | It survives if |
|---|---|
| Double the trading costs | It still makes a profit |
| Reshuffle the weeks to see how uncertain the gap between Monday and the other days is | The low end of the 90% range is above zero |
| Look at each calendar year | Monday beats the average of the other days in more than half of them |
| Remove the best 5% of Mondays | It still makes a profit |
| Rank the seven days | Monday has the highest average |
| Run the same rule on Ethereum, same dates | It makes a profit, and Monday beats the average of the other days |

I left out three of my usual tests. Buying a day later would mean holding Tuesday, which the ranking already covers. There are no tuned settings to vary. Shuffling the order of trades is for choosing a position size, not for finding an edge.

I will also report these, but they can't change either answer: the fee at which the rule breaks even with holding, the result at 0.02% per side, and whether Sunday's closing price is lower than the prices around it.

## 7. What this test can't prove
- **It can miss a real effect.** In my simulations, Monday passes question 1 about 77% of the time if it is as strong as in the whole first half, and about 39% if it is only as strong as it was from 2018. So "not proven" does not mean "proven false".
- **It is rarely fooled by luck.** With no real effect, a rule passed question 1 about 5% of the time and was called tradeable about 1% of the time.
- Daily prices can't show exactly when a leveraged position would be force-closed.
- Fees differ between exchanges and have changed over the years.
- Ethereum moves closely with Bitcoin, so it is only weak extra evidence.

## 8. What I already knew
**First-half results**
- Monday had the best average move of the seven days: +0.68%, against +0.23% for all days.
- $10,000 became $38,787 with this rule after costs, and $344,443 by always holding.
- At 2x it became $87,553. Its return per unit of risk was 0.91, against 1.15 for holding.
- It beat 98.8% of random versions. It failed the risk check, and it lost money without its best 5% of Mondays ($10,000 became $8,797).
- About half of all Monday gains came from 2017. Monday did worse than the other days in 2016 and 2018.

**What I tried before choosing this rule**
- I looked at all seven days, then at all 42 ways to hold a run of consecutive days with one trade a week. None beat holding after costs.
- I looked at the best leverage in hindsight, and at fees of 0%, 0.02%, 0.1% and 0.9%.
- Monday was chosen because it was the best day in the first half and in the study.

**From outside the test**
- The study's Bitcoin data ends inside my first half, so a good Monday there is not new evidence.
- I had heard about a Monday effect, and about "early week manipulation": the story that big players push the price up early in the week before selling. I hadn't looked into either.
- I know roughly how Bitcoin's price has moved since 2020, but I haven't looked at any weekday results for those years.
- An AI assistant (Claude) helped design and code this test. It may have general knowledge of later research. We did not look up any weekday results for the sealed years.

## 9. My guess before testing
About 30% likely that Monday passes question 1. Less than 5% likely that the trade is tradeable.

## 10. Real money
I don't trade this rule. If the trade is "dead" or "maybe", I won't start.

## Changes after publishing
Only bugs may be fixed. Every fix is listed here with the results before and after it.

- None yet
