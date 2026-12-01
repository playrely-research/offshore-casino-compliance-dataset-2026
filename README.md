# Offshore casino compliance dataset, 2026

Snapshot of 72 published Playrely casino reviews on **1 December 2026**. Each row is one offshore operator, its overall score from 0 to 10, and whether it passed the safety filter used on [playrely.com](https://playrely.com/).

This dataset does not link to operator cashiers and it does not rank casinos for advertising. Review pages are the source of each score: `review_url`.

- Method: [How we review](https://playrely.com/how-we-review/)
- Author of all 72 reviews: Julius van Veen
- Licence: [CC BY 4.0](LICENSE)

## Files

| File | What it is |
|---|---|
| `casinos.csv` | One row per casino. Same fields as the JSON array. |
| `casinos.json` | Snapshot metadata, scoring weights, and the 72 records. |
| `README.md` | This note. |

### Fields

| Field | Meaning |
|---|---|
| `name` | Casino name on the review |
| `slug` | URL slug |
| `rating` | Overall score, 0–10, one decimal. Stored as `casino_overall_rating`. |
| `filter` | `pass` or `fail` |
| `filter_reason` | Empty when the casino passes. Otherwise one code from the table below. |
| `record_updated` | Date the review record was last edited. This is not the date each fact was checked. |
| `review_url` | The Playrely review. |

A casino passes only when the rating is **6.0 or higher** and `filter_reason` is empty. On this snapshot, **41 pass** and **31 fail**.

## How the score is built

Published weights on the method page, last updated June 2026:

| Factor | Weight | What it covers |
|---|---:|---|
| Payout reliability and complaints | 30% | Withdrawal speed, KYC friction, confiscation or cancellation, player complaints |
| Licensing and trust | 20% | Regulator tier, licence check, owner transparency, dispute handling |
| Bonus fairness | 15% | Wagering, max bet, game contribution, expiry |
| Games and software | 15% | Library, providers, live and crash games, mobile |
| Banking | 10% | Methods, crypto, fees, limits, speed |
| Support and responsible-gambling tools | 10% | Response quality, limits, self-exclusion, help links |

The overall score is that weighted blend, rounded to one decimal. The six component scores are **not in this dataset**. The review database stores only the overall score, so a third party cannot recompute a rating from these files.

On the method page, 7.0 or above is described as a generally solid option for its target audience. Below 6.0 means significant caveats. The filter is stricter than the score alone: a high score still fails if the review records a serious flag.

## Score distribution

| Rating band | Casinos | Pass | Fail |
|---|---:|---:|---:|
| 8.0–8.9 | 3 | 2 | 1 |
| 7.0–7.9 | 22 | 19 | 3 |
| 6.0–6.9 | 33 | 20 | 13 |
| 5.0–5.9 | 10 | 0 | 10 |
| 4.0–4.9 | 3 | 0 | 3 |
| Below 4.0 | 1 | 0 | 1 |
| **Total** | **72** | **41** | **31** |

Mean rating of all 72 is 6.59. Median is 6.8. The lowest is UnlimLuck at 3.1. The highest is 7Bit at 8.6. Mean of the 41 that pass is 7.03. Mean of the 31 that fail is 6.01.

Nineteen casinos score 7.4 or higher. Four of them fail the filter: Slots Gallery (8.4), Boho (7.4), Lucky7even (7.4) and VinciSpin (7.4). Slots Gallery is second by score and is excluded because its review records delayed responsible-gambling requests and calls that pattern a genuine concern.

## Why 31 reviews fail

| `filter_reason` | Casinos | Who |
|---|---:|---|
| `score_below_6` | 14 | StoneVegas 5.8; 21bit, NovaDreams, SpinFin, SpinPanda, SpinRise at 5.5; JeetCity, TikiTaka, WinBeatz at 5.4; SG Casino 5.2; PalmSlots 4.5; CaZeus 4.2; Ragnaro 4.1; UnlimLuck 3.1 |
| `self_exclusion` | 6 | Slots Gallery 8.4, Lucky7even 7.4, Boho 7.4, SpinGranny 6.8, HeroSpin 6.5, Spinbara 6.4 |
| `payout_pattern` | 8 | Lucky Dreams 6.8, PlayJonny 6.8, PlayMojo 6.8, Gamblezen 6.8, BDM Bet 6.5, OscarSpin 6.5, Wild Tokyo 6.5, BitKingz 6.4 |
| `licence_contested` | 1 | VinciSpin 7.4 |
| `licence_not_confirmed` | 1 | SlotRush 6.0 |
| `verdict_warning` | 1 | RioAce 6.4 |

The homepage groups VinciSpin and SlotRush together as "no recognised or confirmed licence". This file splits them. SlotRush's review says a regulated licence could not be confirmed. VinciSpin's review states Curaçao licence OGL/2024/1126/0521 for Terdersoft B.V. and, in the same article, reports that Casino.guru names a different operator and says no regulator has licensed the site. The code `licence_contested` means the sources disagree. It does not mean the review left the licence field blank.

The homepage label for the eight `payout_pattern` casinos is "withheld, blocked or delayed payouts". The live reviews do not all use the word "withheld". Lucky Dreams, BitKingz and Gamblezen describe delayed or rejected payouts. PlayMojo describes a cluster of withdrawal and account-closure complaints. Wild Tokyo describes a 15% withdrawal fee and a €500 daily cap. OscarSpin describes verification delays. BDM Bet describes conflicting withdrawal limits and an unfair bonus clause. PlayJonny describes a jackpot withdrawal cap that Casino.guru calls unfair. Read the review before treating the eight as one identical finding.

The homepage also says that, counting three casinos already below 6.0, self-exclusion failures appear in 9 of the 31 that fail. Those three are named in the low-score table on the homepage as JeetCity, SpinRise and SpinFin. Their `filter_reason` stays `score_below_6`, because the score alone is enough to fail the filter. The word "self-exclusion" appears in 70 of the 72 review texts. That word count is not a failure count.

## Licence distribution

Primary licence as classified on the Playrely homepage. This table is an editorial summary. It is **not** a column in `casinos.csv`, because each casino's jurisdiction was not re-checked one by one for this release. The counts add up: 39 + 16 + 9 + 1 + 7 = 72, and 25 + 9 + 7 = 41.

| Primary licence on the homepage | Reviews | Share | Passed the filter |
|---|---:|---:|---:|
| Curaçao | 39 | 54% | 25 |
| Anjouan | 16 | 22% | 9 |
| Tobique Gaming Commission | 9 | 13% | 7 |
| Kahnawake | 1 | 1% | 0 |
| Contested or none confirmed | 7 | 10% | 0 |
| MGA | 0 | 0% | 0 |
| UK Gambling Commission | 0 | 0% | 0 |

The seven in the contested row, as named on the homepage, are CaZeus, NovaDreams, Ragnaro, SlotRush, SpinPanda, StoneVegas and TikiTaka. All seven fail the filter. VinciSpin is not in that list of seven. Every casino in the 72 is offshore. None is licensed for players in the UK or the US.

## Complaint patterns

These counts are the editorial text scan published on the Playrely homepage. They were **not** re-derived casino by casino for this file. A mention is not, by itself, a verdict. One review can contain several patterns.

| Pattern | Reviews (of 72) | Of the 41 that pass |
|---|---:|---:|
| KYC friction or delay | 48 | 28 |
| Account closure tied to a withdrawal or a win | 35 | 18 |
| Winnings or balances confiscated | 24 | 13 |
| Winnings withheld or held | 20 | 11 |
| Max-bet or max-win breach voiding bonus winnings | 18 | 11 |
| Self-exclusion ignored, delayed, failed, or the account reopened | 13 | 2 |
| Closures described as "bonus abuse" | 6 | 5 |

Sources cited inside the review texts, recounted from the 72 published reviews on 1 December 2026:

| Source | Homepage figure | Recount on 1 Dec 2026 |
|---|---:|---:|
| Casino.guru | 70 | 69 |
| AskGamblers | 67 | 65 |
| Trustpilot | 67 | 67 |
| All three | 62 | 61 |
| At least one of the three | 71 | 71 |
| LCB | 13 | 13 |

Legiano is the only review that cites none of Casino.guru, AskGamblers and Trustpilot. That review uses the live cashier, the licence register, the operator's terms, and Playrely's own tests.

## What the tests cover

The only timed withdrawals Playrely made itself are six crypto withdrawals at Legiano in May 2026, on BTC, USDT and LTC. All six arrived within 4 hours after KYC. Every other payout window in the reviews is a figure recorded from the operator or from a third party, not a Playrely test. The homepage says 70 of the 72 reviews record some payout window. That 70 was not recounted for this release.

## Conflict of interest

Playrely may earn a commission if a reader registers through a link on a review. The method page says commercial relationships do not change scores and that Playrely does not accept payment to improve a score. This dataset includes casinos that failed the filter, including casinos with high scores. Affiliate links are not part of the files.

Gambling is for adults, 18+ or 21+ where local law requires it. Help resources linked from the reviews include GamCare, BeGambleAware and Gambling Therapy.

## Citation

Playrely (2026). *Offshore casino compliance dataset, 2026*. Snapshot 1 December 2026. https://github.com/playrely-research/offshore-casino-compliance-dataset-2026

## Version

`2026-12-01.1` is the first public snapshot. Later edits to a review on playrely.com do not change this tag. A new snapshot will be a new release, not a silent overwrite of these rows.
