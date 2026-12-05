# How Much Do Early Leads Decide Pro League of Legends Games?

by Leo Okdemir

---

## Introduction

How much do early advantages, such as blue side, first blood, first objective, or gold difference at 15 minutes, determine the outcome of pro matches? Since teams draft and develop strategies for the early game, if early leads virtually always determine the game outcome, then matches in professional leagues are decided early.

I used Oracle's Elixir data for the 2022 season. It has 150,228 rows and 165 columns corresponding to 12,519 games, with 12 rows per game: one per player and one summary row per team. Among the columns used the most are `gameid`, `league`, `side`, `result`, `gamelength`, `golddiffat15`, `xpdiffat15`, `csdiffat15`, `killsat15`, `deathsat15`, `assistsat15`, `firstblood`, `firstdragon`, `firstherald`, `firsttower`, `firstbaron`, `towers`, and `datacompleteness`.

| Column | Description |
|:---|:---|
| `gameid` | Unique ID for each game |
| `league` | League the game was played in (LCK, LPL, LEC, LCS, etc.) |
| `side` | Blue or Red side |
| `result` | True if the team won, False if it lost |
| `gamelength` | Game length in seconds |
| `golddiffat15` | Team's gold minus the other team's gold at 15 minutes |
| `xpdiffat15` | Team's experience minus the other team's at 15 minutes |
| `csdiffat15` | Team's creep score minus the other team's at 15 minutes |
| `killsat15`, `deathsat15`, `assistsat15` | Team's kills, deaths, and assists in the first 15 minutes |
| `firstblood`, `firstdragon`, `firstherald`, `firsttower`, `firstbaron` | True if the team got that objective first |
| `towers` | Number of towers the team destroyed |
| `datacompleteness` | Says if the game has complete or partial data |

---

## Data Cleaning and Exploratory Data Analysis

### Cleaning

I dropped rows with `position != "team"` as the problem is about teams. Keeping player rows would mean repeating each game six times. There are 25,038 rows left, two per game. I selected 30 relevant columns; the rest are player-specific statistics, which are all NaN in team rows. I changed `result` and `playoffs` to boolean values, first objective columns to a nullable boolean type to preserve nulls, and `date` to datetime and `gamelength` to minutes (`gamelength_min`). The 15-minute stats are missing for all `"partial"` games. I kept them missing and analyzed the missingness further.

| gameid | league | side | teamname | result | gamelength_min | kills | firstblood | firsttower | golddiffat15 | xpdiffat15 |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| ESPORTSTMNT01_2690210 | LCKC | Blue | HANJIN BRION Challengers | False | 28.6 | 9 | True | True | 107 | -1617 |
| ESPORTSTMNT01_2690210 | LCKC | Red | Nongshim Esports Academy | True | 28.6 | 19 | False | False | -107 | 1617 |
| ESPORTSTMNT01_2690219 | LCKC | Blue | T1 Esports Academy | False | 35.2 | 3 | False | False | -1763 | -906 |
| ESPORTSTMNT01_2690219 | LCKC | Red | Liiv SANDBOX Youth | True | 35.2 | 16 | True | True | 1763 | 906 |
| 8401-8401_game_1 | LPL | Blue | Oh My God | True | 22.8 | 13 | False | True |  |  |

### Univariate Analysis

<iframe src="assets/gold-diff-hist.html" width="100%" height="470" frameborder="0"></iframe>

<iframe src="assets/game-length.html" width="100%" height="470" frameborder="0"></iframe>

Blue side teams are ahead in gold at 15 minutes around +200 gold. Only 43% of games are within 2,000 gold, indicating that there is usually a leader at 15 minutes. The game lasts 27 to 35 minutes for the majority of games, with median at 31 minutes.

### Bivariate Analysis

<iframe src="assets/win-rate-by-gold.html" width="100%" height="470" frameborder="0"></iframe>

<iframe src="assets/gold-by-outcome.html" width="100%" height="470" frameborder="0"></iframe>

Win probability grows sharply with the increase in gold lead: up to 73% at 2,000 gold lead and up to 92% at 5,000 gold lead. However, even 3,000 gold lead loses close to 20% of games. Winners are usually ahead at 15 minutes, but there is a substantial overlap.

### Interesting Aggregates

| Objective | Win rate without | Win rate with | Games with data |
|:---|:---|:---|:---|
| First blood | 0.390 | 0.610 | 12,518 |
| First dragon | 0.422 | 0.578 | 11,432 |
| First herald | 0.418 | 0.583 | 10,631 |
| First tower | 0.316 | 0.684 | 11,447 |
| First baron | 0.186 | 0.849 | 10,631 |

<iframe src="assets/first-objectives.html" width="100%" height="470" frameborder="0"></iframe>

Early objective victories raise the win probability to just about 60%. First Baron is the most decisive event, but it happens after 20 minutes, which makes it late and not an early lead.

| League | Blue win rate | Red win rate | Games |
|:---|:---|:---|:---|
| LPL | 0.550 | 0.450 | 786 |
| LCK | 0.507 | 0.493 | 467 |
| VCS | 0.495 | 0.505 | 325 |
| LCS | 0.493 | 0.507 | 306 |
| PCS | 0.604 | 0.396 | 273 |
| CBLOL | 0.539 | 0.461 | 243 |
| LEC | 0.535 | 0.465 | 243 |
| LJL | 0.516 | 0.484 | 215 |
| WLDs (Worlds) | 0.523 | 0.477 | 155 |
| MSI | 0.538 | 0.462 | 80 |

Blue-side teams win more often in most leagues, leading to my hypothesis test.

---

## Assessment of Missingness

### NMAR Analysis

Most missing bans in `ban1` to `ban5` come from partial-data leagues like the LDL, so that part depends on `league` (MAR). The missing bans in complete games could be NMAR. A ban is missing if the team chose not to select one or the time ran out during champion select, so the missing value depends on the ban itself, not on other columns. Draft data (time per ban, a skipped-ban indicator) could make it MAR.

### Missingness Dependency

`golddiffat15` is missing in 3,776 of 25,038 rows (15%), all from `"partial"` games, mostly LDL and LPL in China (1,878 and 1,572). Both team rows of a game are always missing together, so I ran the permutation tests on games (12,519 games, 1,888 missing) and shuffled the missingness labels across games instead of team rows.

For `league`, the test statistic is TVD. The null hypothesis is that the distribution of `league` is the same if `golddiffat15` is missing and if it is not missing. The alternative is that they are different. The observed TVD is 0.993, and none of the 1,000 shuffles came close, so the p-value is below 0.001 and I reject the null hypothesis. The missingness depends on `league`, so it is not MCAR. It depends on observed columns (`league`, and it lines up exactly with `datacompleteness` being `"partial"`) rather than on the gold values themselves, so `golddiffat15` is best described as MAR. Oracle's Elixir most likely does not get per-minute data for those leagues.

<iframe src="assets/missing-by-league.html" width="100%" height="470" frameborder="0"></iframe>

<iframe src="assets/missing-league-tvd.html" width="100%" height="470" frameborder="0"></iframe>

For `barons`, the test statistic is the absolute difference in mean barons per team. The null hypothesis is that `barons` has the same distribution if `golddiffat15` is missing or not; the alternative is that they are different. The observed difference is 0.014 barons (0.661 vs. 0.676) with p-value 0.081, so I fail to reject the null at the 0.05 level. There isn't enough evidence that the missingness depends on `barons`.

<iframe src="assets/missing-barons.html" width="100%" height="470" frameborder="0"></iframe>

---

## Hypothesis Testing

- **Null:** blue and red side teams have equal chances of winning (blue-side win probability = 0.5).
- **Alternative:** blue-side teams are more likely to win (blue-side win probability > 0.5).
- **Test statistic:** proportion of games won by blue side.
- **Significance level:** 0.05.

I performed the simulation of null by flipping a coin for each of 12,519 games 100,000 times. Blue-side teams won 52.5% of games, and none of the 100,000 simulations reached that rate, so the p-value is below 0.00001. Thus, I reject the null hypothesis, which may indicate the actual advantage of blue-side teams in 2022 (possibly from first pick in the draft).

<iframe src="assets/blue-side-test.html" width="100%" height="470" frameborder="0"></iframe>

---

## Framing a Prediction Problem

I predict if a team wins based on the information available at 15 minutes. That is binary classification with `result` as the response variable. If 15-minute statistics predict the winner accurately, then early leads decide the game.

At 15 minutes I know `side` and `league`, plus gold, XP, CS, kills, deaths and assists at 15. No later events like total kills, towers, Barons, or game length are considered. Only complete data games are taken into account, leaving 21,262 rows from 10,631 games.

The metric is accuracy. Classes are balanced (one winner and loser per game) and false wins and losses are equally important, so F1 would not help. Since each game appears twice as mirror rows, I split data by `gameid` to keep teams in the same split.

---

## Baseline Model

I used logistic regression in one sklearn `Pipeline` with two features: `golddiffat15`, quantitative and used as-is, and `side`, nominal and one-hot encoded. With 75/25 split by game (7,973 training games, 2,658 test games), I obtained 74.5% training accuracy and 73.3% test accuracy compared to 50% by guessing. The model does not appear to overfit, gold alone gives a decent accuracy, but it does not consider XP, CS and fights.

---

## Final Model

I kept logistic regression and added `xpdiffat15`, `csdiffat15`, `killsat15`, `deathsat15` and `assistsat15` as gold is not the only type of lead. I added `league` as one-hot encoded feature due to the differences in game pace. I engineered `kill_diff_at15` as kills at 15 minutes minus deaths at 15 minutes to evaluate who is winning fights and `gold_xp_leads_agree` indicator, equal to 1 if gold and XP leads point in the same direction. I scaled numeric features by applying `StandardScaler` due to gold being in the thousands and kills being single digits.

I tuned `C` from 0.001 to 100 using `GridSearchCV` and 5-fold cross-validation split by `gameid`. The best `C` is 0.1, with 75.3% cross-validated accuracy. Test accuracy increased from 73.3% to 74.2%, which is a small improvement consistent with cross-validation. Even having the state at 15 minutes, about 25% of games remain difficult to predict.

<iframe src="assets/final-coefficients.html" width="100%" height="470" frameborder="0"></iframe>

Gold difference has the largest coefficient (1.14), followed by XP (0.34), CS (0.16) and kill difference (0.13). The `gold_xp_leads_agree` has close to zero coefficient, thus does not help much after adding the raw statistics.

---

## Fairness Analysis

Playoff teams are usually more balanced in skill, so I checked if the model performance changes for playoffs. Groups: regular season vs. playoff. Metric: accuracy. Null: accuracy is equal across the groups; any observed difference is random. Alternative: accuracy is different across the groups. Test statistic: absolute accuracy difference. Significance level: 0.05.

Accuracy is 74.7% for regular season (2,142 games) and 72.0% for playoffs (516 games). Both rows of a game share the same label, so I shuffled the playoff labels across games 1,000 times. The p-value is 0.222, failing to reject the null hypothesis. There isn't enough evidence that the model's accuracy differs between regular season and playoff games, since a 2.7 point gap could easily happen by chance.

<iframe src="assets/fairness.html" width="100%" height="470" frameborder="0"></iframe>
