---
title: "More Reviews, Better Recipes?"
permalink: /
---

## Introduction

This project uses recipe and review data from Food.com to answer the question: Do recipes with more reviews tend to have higher average ratings?

This is useful because people often look at both ratings and the number of reviews when choosing recipes.

There are 83,782 recipes and 731,927 interactions in the dataset.

The relevant columns are:

- `id`: unique recipe ID
- `recipe_id`: ID of the recipe being reviewed
- `rating`: rating given by a user
- `avg_rating`: average valid rating of a recipe
- `n_reviews`: number of recorded reviews for a recipe

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

I left merged the recipes and interactions datasets using their recipe IDs to keep all recipes. I replaced ratings of 0 with NaN because they represent reviews without a rating and would otherwise lower the average ratings.

I calculated the average rating for each recipe and merged it back into the recipes dataset. I created `n_reviews` by counting all interactions, including those without ratings, since they still represent engagement. Recipes without valid ratings were excluded from rating comparisons.

The first five rows of the cleaned DataFrame are shown below.

| name                                 |   minutes |   n_steps |   n_ingredients |   avg_rating |   n_reviews |
|:-------------------------------------|----------:|----------:|----------------:|-------------:|------------:|
| 1 brownies in the world    best ever |        40 |        10 |               9 |            4 |           1 |
| 1 in canada chocolate chip cookies   |        45 |        12 |              11 |            5 |           1 |
| 412 broccoli casserole               |        40 |         6 |               9 |            5 |           4 |
| millionaire pound cake               |       120 |         7 |               7 |            5 |           1 |
| 2000 meatloaf                        |        90 |        17 |              13 |            5 |           2 |

### Univariate Analysis

<iframe src="assets/reviews_distribution.html" width="100%" height="500" frameborder="0"></iframe>

The distribution is right-skewed, meaning most recipes receive only a few reviews. The plot is limited to 30 reviews to make the distribution easier to see.

### Bivariate Analysis

<iframe src="assets/ratings_by_reviews.html" width="100%" height="500" frameborder="0"></iframe>

Recipes with more reviews tend to have higher average ratings, suggesting a positive relationship between review count and average rating.

### Interesting Aggregates

The table shows the mean average rating grouped by review count and ingredient count.

| Number of Reviews | 1-5 Ingredients | 6-10 Ingredients | 11+ Ingredients |
|:---------------|------:|-------:|------:|
| 1              |  4.59 |   4.56 |  4.58 |
| 2-3            |  4.66 |   4.64 |  4.65 |
| 4-5            |  4.72 |   4.7  |  4.71 |
| 6-10           |  4.76 |   4.72 |  4.72 |
| 11+            |  4.78 |   4.71 |  4.73 |

Average ratings generally increase with review count across all three ingredient groups.


## Assessment of Missingness

### NMAR Analysis

I believe `rating` could be NMAR because users who disliked a recipe may be less likely to leave a rating. Collecting information about their satisfaction with the recipe could help explain the missingness and make it MAR.

### Missingness Dependency

I performed permutation tests to determine whether the missingness of `rating` depends on `n_steps` or `main_dish`. For each test, the null hypothesis is that rating missingness is independent of the selected column, and the alternative hypothesis is that it depends on that column. I used the absolute difference in means as the test statistic, 1,000 permutations, and a significance level of 0.05.

For `n_steps`, the p-value was 0.001. I reject the null hypothesis, suggesting that rating missingness depends on the number of steps.

For `main_dish`, the p-value was 0.8312. I fail to reject the null hypothesis because there is insufficient evidence that rating missingness depends on whether a recipe is a main dish.

<iframe src="assets/missingness.html" width="100%" height="500" frameborder="0"></iframe>

Recipes with missing ratings have an average of 11.27 steps compared to 9.93 steps for recipes with present ratings. This suggests that rating missingness depends on `n_steps`, an observed variable that may help explain the missingness.


## Hypothesis Testing

I wanted to test whether recipes with more reviews tend to have higher average ratings.

**Null Hypothesis:** Recipes with one review and recipes with at least 11 reviews have the same mean average rating.

**Alternative Hypothesis:** Recipes with at least 11 reviews have a higher mean average rating than recipes with one review.

**Test Statistic:** Mean average rating of recipes with at least 11 reviews minus that of recipes with one review.

**Significance Level:** 0.05

I chose these hypotheses and this test statistic because they directly compare the ratings of recipes with low and high review counts. I chose a significance level of 0.05 to limit the probability of a Type I error to 5%.

After performing 1,000 permutations, I obtained an observed difference of 0.1603 and a p-value of 0.001.

Since the p-value is less than 0.05, I reject the null hypothesis. There is evidence that recipes with at least 11 reviews tend to have higher average ratings than recipes with one review.


## Framing a Prediction Problem

My prediction problem is to predict whether a recipe will receive at least five reviews. This is a binary classification problem.

The response variable is `has_5_reviews`, which is 1 if a recipe has at least five reviews and 0 otherwise. I chose this variable because I want to predict recipe popularity.

I chose F1-score over accuracy because the classes are imbalanced, with only about 14% of recipes having at least five reviews. F1-score accounts for both precision and recall.

My time of prediction is when a recipe is first submitted. At that time, I know its cooking time, number of steps, number of ingredients, and submission date. I use the reviews recorded in the dataset to determine the response variable, but I do not use review counts or ratings as features because they are not available at the time of prediction.


## Baseline Model

My baseline model is a logistic regression model using three quantitative features: `minutes`, `n_steps`, and `n_ingredients`. There are no ordinal or nominal features, so no categorical encoding was needed. I standardized all three features using StandardScaler and used balanced class weights to account for class imbalance.

I used 80% of the data for training and 20% for testing. The model had a test F1-score of 0.2425 and an accuracy of 0.4902.

I do not consider this a good model because the low F1-score indicates poor performance in identifying recipes with at least five reviews. Additional features may help improve the model.


## Final Model

I added two features to improve my logistic regression model:

- `log_minutes`: I applied a log transformation to cooking time because cooking times are right-skewed and contain extreme values. This helps capture differences in cooking time without extreme values having as much influence.
- `submitted_year`: I extracted the year from the submission date because older recipes have generally had more time to accumulate reviews.

I used GridSearchCV with 3-fold cross-validation to select the hyperparameters with the highest mean validation F1-score. I tested C values of 0.01, 1, and 100 to control regularization and class weights of None and balanced to account for class imbalance. The best parameters were C = 100 and class_weight = balanced.

I evaluated the final model using the same training and testing split as the baseline model. The F1-score increased from 0.2425 to 0.2708, an improvement of about 11.7%. Although accuracy decreased slightly, the final model performs better based on my chosen evaluation metric.


## Fairness Analysis

I wanted to determine whether my model performs worse for recipes that take longer to make.

Group X: Recipes taking more than 30 minutes.

Group Y: Recipes taking 30 minutes or less.

I chose recall as my evaluation metric because I want to compare how well the model identifies recipes that actually receive at least five reviews.

**Null Hypothesis:** The model is fair. Recall is the same for both groups, and any differences are due to random chance.

**Alternative Hypothesis:** The model is unfair. Recall is lower for recipes taking more than 30 minutes.

**Test Statistic:** Recall for Group Y minus recall for Group X.

**Significance Level:** 0.05

The recall was 0.5710 for Group X and 0.7725 for Group Y. After performing 1,000 permutations, I obtained an observed difference of 0.2015 and a p-value of 0.001.

Since the p-value is less than 0.05, I reject the null hypothesis. There is evidence that the model has lower recall for recipes taking more than 30 minutes.
