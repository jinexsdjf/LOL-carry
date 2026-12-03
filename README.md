# League of Legends ADC vs. Mid Laners: Who Carries More Often?
By: Andrew Jin
## Introduction

League of Legends (LOL) is a popular multiplayer online battle arena (MOBA) game developed by Riot Games. It is one of the most widely played competitive esports games, consisting of dozens of competitive teams competing across different regions around the world. Each team consists of five players, each assigned to their own specific position: Top, Jungle, Mid, Bot(ADC), or Support. Each position contributes to each game, however, some roles have a greater impact on winning games than others.

The dataset that I worked on comes from Oracle's Elixir that contains professional League of Legends match data from 2025. The dataset captures a wide variety of gameplay statistics, including team statistics, match outcomes, and individual player performance. The original dataset contained 165 columns and 120528 rows.  For this project however I selected 12 relevant columns and created 2 additional columns using data from the relevant columns to support my analysis. After filtering for incomplete match data, the cleaned dataset ended up with 92240 rows and 14 columns.

| Column Name | Description |
|---|---|
| `gameid` | Unique identifier assigned to each League of Legends match. |
| `datacompleteness` | Indicates the completeness of the match data. |
| `position` | The player's assigned position or role in the game (Top, Jungle, Middle, Bottom, Support) |
| `side` | Indicates which side the player's team played on (Blue or Red). |
| `result` | Indicates whether the team won or lost the match. |
| `kills` | Total numbers of kills by the player during the match. |
| `deaths` | Total number of times the player died during the match. |
| `assists` | Total number of assists the player had during the match. |
| `dpm` | How much damage a player deals on average per minute in the match. |
| `damageshare` | The percentage of the team's total damage the player contributed to in the match. |
| `earnedgoldshare` | The percentage of the team's total earned gold the player accumulated in the match.|
| `cspm` | The creep score per minute, measuring how many minions and monsters a player farms per minute. |
| `carry_score` | A custom score calculated by adding a player's damage share and earned gold share to measure their overall contribution to the team's resource and damage output. (carry_score = damageshare + earnedgoldshare)  |
| `carry` | A Boolean variable (True or False) indicating whether a player is considered the carry of the match. |

One interesting aspect of League of Legends is how differently each position contributes to the team's success. More specifically, the ADC (Bot) and Mid Lane positions are often expected to be major contributors to the teams damage output and overall performance in the match. Both roles can have significant impacts on the outcome of the match, which raises an interesting question on which of these two positions are more likely to be the leading contributors of their teams.

The central question I am interested in investigating is **Are ADCs or Mid Laners more likely to be classified as the carry on their team?** To answer this question, I will be using the 2 additional columns called carry_score and carry that I created using data from existing columns in the dataset. The carry_score variable combines a player's damage share and gold share, while the carry variable identifies whether or not a player has the highest carry score on their team. These variables will allow me to compare these two positions and determine which one is more frequently classified as their team's carry.

## Data Cleaning and Exploratory Data Analysis
### Data Cleaning
The raw dataset has 165 columns, where each game could appear in up to 12 rows, one for each of the 10 players, and two summary rows for the teams. I first kept 12 relevant columns: `gameid`, `datacompleteness`, `position`, `side`, `result`, `kills`, `deaths`, `assists`, `dpm`, `damageshare`, `earnedgoldshare`, `cspm`.   Since my question is about individual players and not teams, I filtered my dataset so that it only contained player data and not team data. I also filtered on `datacompleteness` so that I only keep complete games. 

I then created two new columns: `carry_score` (a player's damage plus gold share) and `carry` (True for the player with highest `carry_score`, False otherwise). I used the shares rather then just raw stats because carrying means that the player is outperforming and standing out relative to their teammates. This resulted in a dataset containing 92240 player rows across 9224 matches (18448 team-games) played by across all teams.

The first few rows of my cleaned DataFrame are shown below

| gameid           | datacompleteness   | position   | side   |   result |   kills |   deaths |   assists |     dpm |   damageshare |   earnedgoldshare |   cspm |   carry_score | carry   |
|:-----------------|:-------------------|:-----------|:-------|---------:|--------:|---------:|----------:|--------:|--------------:|------------------:|-------:|--------------:|:--------|
| LOLTMNT03_179647 | complete           | top        | Blue   |        0 |       1 |        2 |         1 | 759.648 |         0.402 |             0.29  |  8.819 |         0.692 | True    |
| LOLTMNT03_179647 | complete           | jng        | Blue   |        0 |       0 |        3 |         1 | 187.048 |         0.099 |             0.159 |  5.389 |         0.257 | False   |
| LOLTMNT03_179647 | complete           | mid        | Blue   |        0 |       1 |        2 |         0 | 525.829 |         0.278 |             0.224 |  7.877 |         0.502 | False   |
| LOLTMNT03_179647 | complete           | bot        | Blue   |        0 |       1 |        3 |         1 | 259.975 |         0.138 |             0.239 |  9.46  |         0.376 | False   |
| LOLTMNT03_179647 | complete           | sup        | Blue   |        0 |       0 |        3 |         2 | 157.312 |         0.083 |             0.089 |  1.432 |         0.172 | False   |

### Univariate Analysis
I performed univariate analysis on the carry of each team based on the players position.
<iframe
  src="assets/share-of-team-carries-by-position.html"
  width="800"
  height="450"
  frameborder="0"
></iframe>
The bar chart shows ADCs (Bot lane) and Mid Laners are the most frequent team carries. This makes sense as ADCs and Mid Laners are expected to take on the role of dealing damage and securing kills for the team.

I then plotted the distribution of carry score across all players
<iframe
  src="assets/distribution-of-carry-scores-across-all-players.html"
  width="800"
  height="450"
  frameborder="0"
></iframe>
The plot shows the distribution of carry score is bimodal, with one smaller peak around 0.17 and a larger peak around 0.44. The smaller peak likely reflects the supports while the second larger peak reflects the laners (ADC, Mid, Top), suggesting the position strongly shapes who carries a match.

### Bivariate Analysis

I performed bivariate analysis on the position and carry_score statistics and split by whether the player was the team carry or not.

<iframe
  src="assets/carry-score-by-position-carries-vs-non-carries.html"
  width="800"
  height="450"
  frameborder="0"
></iframe>

According to the plot, the carry score varied roughly around 0.55-0.60 regardless of the position if the player was the carry. While non-carry scores depended more on the position.

### Interesting Aggregates
In this section, I wanted to better visualize the real distribution of carries based on each position. I first grouped by the position and whether they were the carry or not. I then aggregated 3 columns to indicate the total number of carries each position got in respect to the total number of games played, then calculated the carry rate given these values.

| Position | Carries | Games | Carry Rate |
|----------|--------:|------:|-----------:|
| Bot      | 9,081   | 18,448 | 49.22% |
| Jng      | 655     | 18,448 | 3.55% |
| Mid      | 5,723   | 18,448 | 31.02% |
| Sup      | 3       | 18,448 | 0.02% |
| Top      | 2,986   | 18,448 | 16.19% |

This allowed me to better visualize the true distribution of carries based on each position. Interestingly the ADCs (Bot Lane) had a much higher carry rate than any other position. Even compared to the Mid Laners.

## Assessment of Missingness
### NMAR Analysis
I believe the missingness of the `teamid` column is NMAR, because whether or not a team has a recorded ID depends on how well documented that team is in the provider's registry. No column in the dataset captures this. As a result, less established teams may be the ones to have a missing id, so the missingness of this column could depend on the missing value itself. Additional data that could make this columns missingness MAR, is to add a team registry column or a tier column representing which level of competitive play this team is in.

### Missingness Dependency
I will be testing if missingness of the `split` column depends on other columns. The two columns that I am testing the missingness of `split` on are the `league` and `side` columns.

First, I performed a permutation test on `split` and `league`

**Null Hypothesis:** The distribution of `league` when `split` is missing is the same as the distribution of `league` when `split` is not missing.

**Alternative Hypothesis:** The distribution of `league` when `split` is missing is NOT the same as the distribution of `league` when `split` is not missing.

**Test Statistic:** Total Variation Distance (TVD) between the distribution of `league` when `split` is missing and the distribution of `league` when `split` is not missing.

**Significance Level: 0.05**

The distribution of `league` when `split` is missing and not missing is as follows

<iframe
  src="assets/league-by-split-missingness.html"
  width="800"
  height="450"
  frameborder="0"
></iframe>

I ran a permutation test by shuffling the missingness of split 1000 times to collect 1000 simulated TVD values between the two distributions, as described in the test statistic.

<iframe
  src="assets/split-missingness-vs-league.html"
  width="800"
  height="450"
  frameborder="0"
></iframe>

The **observed statistic** for this permutation test is about 0.783, indicated by the vertical red line. We find the **p-value** < 0.001. Since the **p-value** is < 0.05 which is the significance level that I set, we **reject the null hypothesis**. This suggests the missingness of `split` depends on the `league` column

I then ran a second permutation test on `split` and `side`.

**Null Hypothesis:** The distribution of `side` when `split` is missing is the same as the distribution of `side` when `split` is not missing.

**Alternative Hypothesis:** The distribution of `side` when `split` is missing is NOT the same as the distribution of `side` when `split` is not missing.

**Test Statistic:** Total Variation Distance (TVD) between the distribution of `side` when `split` is missing and the distribution of `side` when `split` is not missing.

**Significance Level: 0.05**

The distribution of `side` when `split` is missing and not missing is as follows

<iframe
  src="assets/side-by-split-missingness.html"
  width="800"
  height="450"
  frameborder="0"
></iframe>

I ran another permutation test by shuffling the missingness of split 1000 times to collect 1000 simulated TVD values between the two distributions, as described in the test statistic.

<iframe
  src="assets/split-missingness-vs-side.html"
  width="800"
  height="450"
  frameborder="0"
></iframe>

The **observed statistic** for this permutation test is 0.0, indicated by the vertical red line. We find the **p-value** = 1.0 . Since the **p-value** is > 0.05 which is the significance level that I set, we **fail to reject the null hypothesis**. There is no evidence that the missingness of `split` depends on the `side` column. This is expected because every game has exactly one Blue and Red team, so side is split evenly whether or not `split` is missing.

## Hypothesis Testing
I will be testing whether the win rate differ between games where the ADC (Bot Lane) was the team carry and games where the mid laner was the team carry. The relevant columns are `result` and `position`, where I restricted the rows where `carry` is True and `position` is bot or mid.

**Null hypothesis:** The win rate when the ADC is the team carry is the same as the win rate when the mid laner is the team carry. 

**Alternative hypothesis:** The win rate when the ADC is the team carry differs from the win rate when the mid laner is the team carry.

**Test statistic:** The absolute difference in mean win rate between games where the ADC was the carry and games where the mid laner was the carry.

**Significance level:** 0.05

These are good choices because `result` is a 0/1 outcome, which means the mean of this is the win rate, measuring how often a team wins matches. A permutation test makes no assumptions about the distribution of the data, and shuffling the `position` labels allows us to simulate an environment where the carry's position has no relationship with winning. Each game keeps its true outcome, but it is randomly reassigned to ADC (bot Lane) or mid Lane. The alternative is two-sided because I had no prior expectation of one role to win more often, which is why absolute difference is the matching statistic.

I performed a permutation test with 10,000 shuffles to build the distribution of the test statistic under the null hypothesis. The plot below shows the observed statistic against that distribution.

<iframe
  src="assets/absolute-difference-win-rate.html"
  width="800"
  height="450"
  frameborder="0"
></iframe>

The observed difference I got was about 0.058, indicated by the vertical red line. None of the 10000 permuted differences was as large as the observed one, which gave me a `p-value < 0.0001`, which is below the 0.05 significance level, and we reject the null hypothesis. This suggests the win rate between games where the ADC (bot lane) is the carry differs from games where the mid lane is the carry.

## Framing a Prediction Problem
From the previous sections, we've seen that ADCs (Bot) and mid laners are their team's carry far more often than other roles (about 49% and 31% of team-games). This raises an additional question: **can we predict whether a player was their team's carry using their position and post-game stats?**

This is a classification problem, where I will be using the response variable `carry` (True or False). More specifically, this is a binary classification because each player is either the carry (True) or not (False). Exactly one of the five players on each team is the carry, so about 20% of rows are carries and 80% are not. I chose this variable because it extends the central question: if we can identify the carry solely from position and basic game stats, it tells how much position shapes who carries a match.

I will be evaluating my model with F1-score. This is because only about 20% of the players are the carries of a match, a model that always predicts "not carry" would reach around 80% accuracy while finding no carries at all. As a result, accuracy would be misleading. F1 balances the precision (how often a predicted carry is a real carry) and recall (how many real carries we find), so a model that never finds a carry scores 0. I also report the precision and recall of the model.

I make the prediction after the game ends, so I know each player's `position`, `side`, `kills`, `deaths`, `assists`, `cspm`, and the match `result`. These are the statistics that are collected while the match is played, so I will train my model based on the above features. I do not use `damageshare`, `earnedgoldshare`, `carry_score`, or `dpm`: the first two define the carry label, and dpm is nearly the same as damage share, so using them would make the task trivial. I will also split the data 75% train and 25% test (69,180 and 23,060 rows), using a stratified split to keep the 20% carry rate in both.

## Baseline Model
For the baseline model, I used a logistic regression in a single Pipeline, predicting whether a player was their team's carry. The model uses seven features:

3 of which are **nominal**: `position`, `side`, and `result`. I one-hot encoded both `position` and `side` with `OneHotEncoder`, so each category becomes its own 0/1 column. I did not need to encode result because it was already a binary win/loss indicator that is in 0/1 form. 4 features are **quantitative**: `kills`, `deaths`, `assists`, and `cspm`. I standardized these with `StandardScaler` so that they are on comparable scales. I had 0 features that were **ordinal**.

The encodings and the model are all in one Pipeline, so the same transformations are applied to the training and test data. I fit the model on the training set (69,180 rows) and evaluated it on the held-out test set (23,060 rows), which tests how well it generalizes to unseen data.

The training F1 was around 0.5686, nearly identical to the test F1 of around 0.570, so the model is not overfitting. I consider my current model to be decent because it got an F1 of around 0.57 with around 85.36% accuracy. Accuracy alone is not very informative here, since always predicting "not carry" would reach about %80, so I rely mainly on F1. However, the precision which is around 0.691 is much higher than recall which is around 0.485. This means when the model calls someone a carry it is usually right, but it misses more than half of the actual carries.

## Final Model
In my final model, I added four more team-relative features: `kill_share`, `assist_share`, `death_share`, and `cspm_share`. Each feature is a player's stat divided by their team's total for that game. Being the carry means standing out among your own teammates, and a raw count says little about that. Five kills in a slow game could be the most on a team or the least on the team in a high kill match. A share removes the difference in game pace, and it measures a player's contribution relative to their four teammates. Shares are also natural for this label, because the carry is defined from team-relative shares (damage and gold) in the first place. These features use only stats that are known once the game ends, and never the label or its components, so they respect the time of prediction.

The final modeling algorithm I chose is a random forest classifier in a single Pipeline, which one-hot encodes `position` and `side` and passes the numeric features through unscaled, since tree models are unaffected by feature scale. I chose a random forest over the baseline's logistic regression because it can capture interactions, such as a high kill share meaning something different for a bot laner than for a support, which a linear model cannot.

I tuned three hyperparameters with `GridSearchCV` using 3-fold cross-validation  on only the training set and F1 as the selection metric:

- `max_depth` (5, 10, 15): controls how complex the trees are. Too deep overfits and too shallow underfits.
- `min_samples_leaf` (5, 20): requires a minimum number of rows per leaf, which smooths predictions and limits overfitting.
- `class_weight` (none or balanced): only about 20% of players are carries, and the baseline's recall was low, so I tested weighting the carry class more heavily.

The best combination was `max_depth=15`, `min_samples_leaf=5`, and `class_weight="balanced"`, with a cross-validated F1 of 0.670. The grid search then refit the best model on the whole training set. I evaluated it on the same held-out test set as the baseline, so the comparison reflects the models and not the data.

The final model improves F1 from about 0.570 (baseline) to about 0.681, and the cross-validated F1 which is around 0.670 is close to the test F1, which suggests it generalizes. Recall rose from around 0.485 to around 0.808: the baseline model missed more than half of the carries, now the final model finds about 4 carries in 5. Precision fell from around 0.691 to around 0.589, which means the final model flags more non-carries as carries. Accuracy is essentially unchanged, which is why we judge the models by F1. Training F1 (0.78) is higher than test F1 (0.68), so there is some overfitting, but the test score is still clearly above the baseline's.

## Fairness Analysis
I am going to assess whether or not my model is fair amongst different groups. The question I am examining is: Does my final model identify carries equally well for bot players and mid players?

To do so I made two groups, **Group X:** bot players (ADCs) and **Group Y:** mid players. I evaluated both groups only on the held-out test set, using the final model's predictions without retraining. I used the F1-score evaluation metric because 
only about 20% of players are carries, so accuracy is misleading, and F1 balances precision and recall on the carry class.

**Null hypothesis:** The model is fair. Its F1-score for bot players and mid players is roughly the same, and any difference is due to random chance.

**Alternative hypothesis:** The model is not equally accurate for both groups. Its F1-score for bot players differs from its F1-score for mid players.

**Test statistic:** The absolute difference in F1-score, abs(F1(bot) − F1(mid)).

**Significance level:** 0.05

I performed a permutation test with 1000 shuffles. Each shuffle randomly reassigns the "bot" and "mid" labels while keeping every row's true and predicted carry values together, which simulates an environment where position has no relationship with how well the model performs. The plot below shows the observed statistic against the permuted distribution.

<iframe
  src="assets/absolute-difference-bot-mid.html"
  width="800"
  height="450"
  frameborder="0"
></iframe>

I got the F1-score for bot players was around 0.749 and 0.646 for mid players, with an observed difference of around 0.10. None of the 1000 permuted differences was as large as the observed one, giving a **p-value < 0.001**, which is below the 0.05 significance level, so we reject the null hypothesis. This suggests the model identifies carries more accurately for bot players than for mid players.
