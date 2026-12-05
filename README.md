# Samira's Multikills Analysis & Predicting Wins at 15 Minutes

by Joyce You

---

## Introduction

Samira is a marksman champion designed to engage at close range and deal AOE damage to the enemy team in a short amount of time. In this data analysis project, our main question is: do Samira players achieve multikills of three or more (triple, quadra, or penta kills) more often than bot laners playing other champions? If so, this would suggest that the champion's intended design is reflected in actual professional gameplay. 

Later, we also ask a second question that every League player has wondered mid-game: how well can we predict who wins using only what we know 15 minutes in (the point at which a team can first vote to surrender, or "FF15")?

To answer these questions, we use a dataset of roughly 10,000 professional League of Legends matches from 2026, collected by Oracle's Elixir. The dataset contains 119,316 rows. Each game has 12 rows: one for each of the 10 players, and one summary row for each of the two teams.

<small>\*Unlike my pessimistic teammates, professional players don't surrender at 15 minutes; FF15 is just the motivation for our model, which predicts the match outcome from 15-minute stats.</small>

The columns most relevant to our main question are:

| Column | Description |
|:--|:--|
| `champion` | The character the player used in that game, such as Samira |
| `position` | The player's role (`top`, `jng`, `mid`, `bot`, `sup`, or `team` for team summary rows); we use it to isolate bot laners |
| `triplekills`, `quadrakills`, `pentakills` | How many of each type of multikill the player scored in that game |

For the prediction problem, we also use `result` (1 for a win, 0 for a loss), `side` (Blue or Red), and statistics recorded 15 minutes into the game: `golddiffat15`, `xpdiffat15`, `csdiffat15` (the player's gold, experience, and creep score lead over their lane opponent), and `killsat15`, `assistsat15`, `deathsat15`.

---

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

We took the following cleaning steps, each based on how the data was generated:

1. Kept only player rows. Each game includes two team summary rows whose statistics are totals of the players' statistics. Since our questions are about individual players, we removed these rows so that nothing is double-counted.
2. Replaced placeholder names with missing values. In some games with incomplete records, player names were recorded as the string `'MISSING'` rather than left blank. We replaced these with `NaN` so that pandas treats them as truly missing.
3. Created a 3+ multikill column. We added `triplekills`, `quadrakills`, and `pentakills` into a single count of 3+ multikills per game. When any of the three values is missing (340 bot-lane games, almost all from games with incomplete records), the total stays missing instead of being treated as 0, so we never count a game as having no multikills when we simply don't know.
4. Created a yes/no multikill column. `has_multikill` is `True` if the player had at least one 3+ multikill, and stays missing when the multikill data is missing.
5. Kept only bot laners and relevant columns. Our question compares Samira to other bot laners, so we kept only `position == 'bot'` and the columns used in our analysis.

Here are the first few rows of the cleaned bot-lane DataFrame (from complete games):

| champion     |   kills |   deaths |   3+_multikill | has_multikill   |   result |
|:-------------|--------:|---------:|---------------:|:----------------|---------:|
| Corki        |       8 |        6 |              0 | False           |        0 |
| Sivir        |       7 |        4 |              0 | False           |        1 |
| Corki        |       4 |        1 |              0 | False           |        1 |
| Miss Fortune |       8 |        2 |              0 | False           |        0 |
| Ziggs        |       0 |        5 |              0 | False           |        0 |

### Univariate Analysis

#### Univariate Analysis 1: Number of 3+ Multikills per Game in Bot Laners

Multikills are some of the most exciting moments in a game of League of Legends. In professional play, they are expected to be especially rare, since pro players rarely make the kind of mistakes that let one player wipe out several opponents at once.

<iframe
  src="asset/multikills-per-game.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

3+ multikills are uncommon: in about 87% of bot-lane games, the player gets no 3+ multikills at all.

#### Univariate Analysis 2: Most Played Bot Lane Champions

How often a champion is picked reflects how strong and reliable teams consider it on the current patches. Teams tend to favor safe picks over high-risk ones, so we might expect a high-risk champion like Samira to be picked less often.

<iframe
  src="asset/most-played.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Ezreal is by far the most popular bot lane champion, with 2,577 games, followed by Yunara (2,101) and Jhin (1,476). Samira was picked in only 27 games despite being banned just 13 times. Her small sample size means her results should be interpreted with caution.

### Bivariate Analysis

#### Bivariate Analysis 1: Average 3+ Multikills per Game by Bot Lane Champion

With her AOE on ult and refreshing dashes on kills, Samira's kit is designed around team fights and chaining kills together. If her design shows up in professional play, she should stand out in multikills.

<iframe
  src="asset/multikills-by-champion.html"
  width="800"
  height="1250"
  frameborder="0"
></iframe>

Samira averages 0.93 3+ multikills per game, more than double the next highest champion, Jinx (0.38). Many champions at the bottom have very few bot lane games, so their averages are not very reliable.

#### Bivariate Analysis 2: Deaths per Game, Samira vs. Other Bot Laners

Samira's playstyle is high-risk, high-reward: to get multikills, she has to dive into the middle of fights, which should also put her at greater risk of dying.

<iframe
  src="asset/deaths-box.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

Samira averages about 4.0 deaths per game compared to 3.1 for other bot laners, but both groups have the same median of 3 deaths. Samira's deaths are more spread out, though: the middle half of her games range from about 2 to 5 deaths, compared to 2 to 4 for other bot laners. This suggests her games are less predictable, which fits her high-risk playstyle.

### Interesting Aggregates

We grouped bot laners by champion (keeping only champions with at least 20 games) and compared several statistics at once. Here are the top 10 champions by average 3+ multikills per game:

| champion     |   games |   mean_kills |   mean_deaths |   mean_multikills |   multikill_rate |   win_rate |
|:-------------|--------:|-------------:|--------------:|------------------:|-----------------:|-----------:|
| Samira       |      27 |        9.296 |         4.037 |             0.926 |            0.519 |      0.556 |
| Jinx         |     253 |        5.095 |         3.237 |             0.38  |            0.24  |      0.466 |
| Zeri         |     333 |        5.844 |         3.495 |             0.363 |            0.226 |      0.474 |
| Kalista      |     470 |        6.038 |         3.851 |             0.34  |            0.229 |      0.523 |
| Vayne        |      38 |        6.184 |         3.868 |             0.316 |            0.184 |      0.5   |
| Kai'Sa       |    1023 |        6.242 |         3.122 |             0.313 |            0.196 |      0.52  |
| Smolder      |     121 |        5.041 |         3.678 |             0.308 |            0.183 |      0.388 |
| Tristana     |     270 |        5.644 |         3.485 |             0.287 |            0.164 |      0.504 |
| Miss Fortune |     447 |        5.251 |         3.206 |             0.279 |            0.185 |      0.483 |
| Draven       |      73 |        6.397 |         3.589 |             0.268 |            0.169 |      0.603 |

Samira tops every measure of multikills: she averages 9.3 kills and 0.93 3+ multikills per game, and gets at least one 3+ multikill in about 52% of her games. The next champion, Jinx, averages 5.1 kills and 0.38 multikills, with a multikill in 24% of games. Samira also averages the most deaths of any champion in the top 10 (4.0), consistent with her high-risk, high-reward playstyle. Her win rate is 55.6%, above the 50% average for bot laners, though this is computed with only 27 games.

---

## Assessment of Missingness

### NMAR Analysis

We believe the ban columns (`ban1` through `ban5`) are likely NMAR. These columns record which champions each team banned during the draft, and about 1% of them are missing. Unlike the missing 15-minute statistics, these gaps all come from games marked as `complete`, so they are not explained by incomplete data collection. Instead, an entry is most likely missing because the team did not ban a champion in that slot. In that case, whether the value is missing depends on the value itself (the team's ban choice), which is what makes it NMAR.

To explain this missingness and potentially make it MAR, we would want additional data about the draft itself, such as a record of whether each ban was intentionally skipped or timed out, and each league's draft rules. The missing bans are concentrated in a few smaller leagues, so if those leagues' rules or broadcast setups explain the skipped bans, the missingness would depend on the `league` column, making it MAR instead.

Many of the other columns with large numbers of missing values, such as the 10- and 15-minute statistics and `url`, have missingness that can be explained by `league`, since games from a few leagues (mainly the LPL) were recorded from a different source that does not include these fields. Hence they are MAR rather than NMAR.

### Missingness Dependency

The column `goldat15` (a bot laner's gold 15 minutes into the game) is missing for about 1.8% of bot laners. We used permutation tests to check whether its missingness depends on `league` and on `side`. Since both are categorical, our test statistic is the total variation distance (TVD) between the distribution of each column when `goldat15` is missing and when it is not.

For each test, the null hypothesis is that the distribution of the column is the same whether or not `goldat15` is missing, and the alternative hypothesis is that it is different. We used a significance level of 0.05.

`league`: missingness depends on it. The observed TVD is 0.935, far larger than any TVD from 1,000 shuffles (p ≈ 0), so we reject the null. This matches how the data was collected: almost all missing values come from a few leagues, mainly the LPL, whose games were recorded from a different source without 15-minute snapshots.

<iframe
  src="asset/missingness-tvd.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

`side`: missingness does not appear to depend on it. The observed TVD is 0 (p = 1.0), so we fail to reject the null. This makes sense, since when a game's 15-minute data is missing, it is missing for both teams at once, so Blue and Red side are affected equally.

Since the missingness depends on an observed column (`league`), `goldat15` appears to be MAR. For our prediction model, we only use complete games, which removes these rows.

---

## Hypothesis Testing

Recall our question: do Samira players achieve multikills of three or more more often than bot laners playing other champions?

- Null hypothesis: Samira and bot laners playing other champions have the same distribution of 3+ multikills; any observed difference is due to random chance.
- Alternative hypothesis: Samira players get at least one 3+ multikill in a higher proportion of games than bot laners playing other champions.
- Test statistic: the proportion of Samira's games with at least one 3+ multikill, minus the same proportion for other bot laners.
- Significance level: 0.05

Why these choices:
- We use a permutation test because we are comparing two groups and asking whether they could plausibly come from the same distribution. Shuffling the Samira labels simulates the null hypothesis that being Samira has no connection to getting multikills.
- We compare other bot laners only, rather than all players, because supports and junglers rarely get multikills due to their roles. Including them would make Samira look better simply because she plays bot lane, rather than because of her design.
- We use a difference in proportions because our question is about how often Samira gets multikills, and a yes/no outcome measures that directly, without letting one unusual game with several multikills dominate.
- The test is one-sided because our question asks specifically whether Samira gets multikills more often, not just differently.
- 0.05 is the standard significance level and balances the risk of false positives and false negatives.

We excluded the 340 bot-lane games with missing multikill data (none of them Samira's), since we cannot tell whether those players had a multikill.

<iframe
  src="asset/hypothesis-test.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

Result: Samira gets a 3+ multikill in about 52% of her games, compared to about 13% for other bot laners, an observed difference of about 0.38. None of 10,000 shuffles produced a difference this large, so the p-value is less than 0.0001.

Conclusion: We reject the null hypothesis at the 0.05 significance level. This suggests that Samira players get 3+ multikills more often than other bot laners, consistent with her design.

---

## Framing a Prediction Problem

We predict whether a bot laner's team wins the game (`result`: 1 = win, 0 = loss) using only information available 15 minutes into the game. This is a binary classification problem.

We evaluate our models with accuracy. Wins and losses are almost perfectly balanced in our data (about 50% each), so accuracy is meaningful, and we care equally about correctly predicting wins and losses. Metrics like precision, recall, or F1-score are more useful when one class is rare or when one type of error is more costly, so they do not apply in this case.

At the time of prediction (the 15-minute mark), we would know the players' champions, their side (Blue or Red), and statistics like gold, experience, creep score, kills, deaths, and assists at 15 minutes. We do not use end-of-game statistics, such as final kills or total gold, since those would not be known yet and would leak the answer.

We use only complete games with no missing 15-minute statistics (about 9,760 games), and we randomly keep one bot laner per game. The two bot laners in a game are mirror images of each other (one's gold lead is the other's gold deficit, and one wins while the other loses), so keeping both would let the model effectively see test games during training. We split the data into 75% training and 25% test sets, and use the same split for both models.

---

## Baseline Model

Our baseline model is a logistic regression classifier with two features:

- `golddiffat15` (quantitative): the bot laner's gold lead over their lane opponent at 15 minutes
- `xpdiffat15` (quantitative): the bot laner's experience lead over their lane opponent at 15 minutes

Both features are quantitative (there are no ordinal or nominal features), so no categorical encoding is needed. We standardize both with a `StandardScaler`. All steps are implemented in a single sklearn `Pipeline`.

The baseline model has a training accuracy of 67.8% and a test accuracy of 66.7%. Since the two are close, the model is not overfitting and generalizes well to unseen games. Its accuracy is well above the 50% we would expect from random guessing, which shows that a bot laner's gold and experience leads at 15 minutes provide real information about who wins. Still, we consider it only a moderately good model, since about a third of games are predicted incorrectly. This is likely because many games are decided by team fights and objectives after the 15-minute mark.

---

## Final Model

Our final model is a `RandomForestClassifier`. On top of the baseline's two features, we add `csdiffat15` (creep score lead at 15 minutes, standardized) and engineer two new features:

- `scaling`: 1 if the champion is a late-game carry that tends to be weak early but strong later (Jinx, Kog'Maw, Twitch, Vayne, Aphelios, Smolder, Zeri, Kai'Sa), and 0 otherwise. A bot laner who is behind at 15 minutes on a scaling champion has a better chance of coming back than one on an early-game champion, so the same gold deficit should mean something different depending on the champion.
- `kda15`: (kills + assists) / (deaths + 1) at 15 minutes. The KDA ratio captures how involved a player has been in fights, which gold and experience leads correlate with but don't entirely capture. A high KDA suggests the player's team is winning skirmishes, not just farming well.

We also one-hot encode `side`. Although the two sides of the map are nearly mirror images of each other, Blue side tends to win slightly more often in professional League of Legends (54% of games in our data), so side carries real information about the outcome.

We chose a random forest because it can capture interactions between features, such as being behind in gold on a scaling champion, which a linear model like logistic regression cannot represent directly. We tuned two hyperparameters with 5-fold cross-validation (`GridSearchCV`) on the training set:

- `max_depth` (tried 3, 5, 7, 10, and unlimited): deeper trees can capture more interactions but risk overfitting.
- `n_estimators` (tried 100 and 200): more trees reduce the variance of the forest's predictions.

The best hyperparameters were a maximum depth of 7 and 200 trees. The final model's test accuracy is 66.9%, compared to 66.7% for the baseline, an improvement on unseen games. The improvement is small, which suggests that gold and experience leads at 15 minutes already capture most of the information, but the added features (champion scaling, early fight involvement, and side) give the model some extra information about how the rest of the game is likely to go.

---

## Fairness Analysis

We check whether our final model performs worse for bot laners on late-game scaling champions than for those on other champions. Scaling champions are designed to be weak early and strong later, so their games may depend more on what happens after the 15-minute mark, which could make them harder to predict from 15-minute statistics.

- Group X: bot laners on scaling champions (Jinx, Kog'Maw, Twitch, Vayne, Aphelios, Smolder, Zeri, Kai'Sa)
- Group Y: bot laners on all other champions
- Evaluation metric: accuracy
- Null hypothesis: our model is fair. Its accuracy for scaling and non-scaling champions is roughly the same, and any differences are due to random chance.
- Alternative hypothesis: our model is unfair. Its accuracy for scaling champions is lower than its accuracy for non-scaling champions.
- Test statistic: accuracy for non-scaling champions minus accuracy for scaling champions
- Significance level: 0.05

We ran a permutation test on the test set, shuffling the group labels while keeping the final model's predictions fixed.

<iframe
  src="asset/fairness-test.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

The model's accuracy is about 67.0% for non-scaling champions and 66.7% for scaling champions, an observed difference of about 0.003. The p-value is about 0.48, so we fail to reject the null hypothesis at the 0.05 significance level. Our model does not appear to perform worse for bot laners on scaling champions than for those on other champions.
