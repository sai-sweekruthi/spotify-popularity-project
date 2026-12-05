# Can Audio Features Predict a Popular Spotify Song?

** By Sai Korada and Sarayu Kocharlakota**


## Introduction

Our dataset contains audio and metadata features for 114,000 tracks across 114 genres, from the Spotify Web API. The audio features are computed by Spotify's algorithms and the metadata includes features like genre and whether a genre is explicit. We decided to focus on six musically distinct genres: classical, hip-hop, metal, ambient, reggae, and country.

**Our question:** Do more danceable tracks tend to be more popular and how well can audio features predict whether a track is popular?

Although danceability is often seen as the key to a hit song, we test whether its relationship to popularity is actually true. Following this, we explore how well audio features can be the key to a popular song. 

**Number of rows:** 5571 in our six-genre sample after data cleaning

**Relevant columns:**
- 'popularity': Spotify's popularity score (1-100)
- 'danceability': how suitable a track is for dancing (0-1)
- 'track_genre': genre of track
- 'tempo': estimated beats per minute

## Data Cleaning and Exploratory Data Analysis

**Data Cleaning**

We started with 114,000 tracks and 22 columns. Each row represents one track listed under one genre. First, we checked for duplicate rows and found none. The only missing values were in tempo (22,114 rows), and one row was missing its artist, track name, and album. We kept the missing tempo values because we explore why they are missing in the next section.

Next, we checked the ranges of our variables. Danceability was always between 0 and 1, and popularity was always between 0 and 100. Since all values were within the expected ranges, we did not need to remove any rows. We also dropped 'Unnamed: 0' because it was an unnecessary index column.

We then selected six genres (classical, metal, hip-hop, ambient, reggae, and country), giving us 6,000 rows. Since a track can belong to multiple genres, the same track can appear more than once. We removed the 175 tracks that appeared in multiple selected genres and 79 repeated rows within the same genre, leaving 5,571 unique tracks. This ensured that each track was counted only once and prevented the same track from appearing in both our training and test sets later.

| artists | track_name | track_genre | danceability | popularity |
| --- | --- | --- | --- | --- |
| Cigarettes After Sex | K. | ambient | 0.454 | 78 |
| Cigarettes After Sex | Kiss It Off Me | ambient | 0.521 | 63 |
| Cigarettes After Sex | Apocalypse | ambient | 0.37 | 84 |
| Cigarettes After Sex | Cry | ambient | 0.406 | 76 |
| Cigarettes After Sex | Sweet | ambient | 0.45 | 75 |

**Univariate Analysis**

<iframe
  src="assets/danceability-hist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Danceability has a roughly bell-shaped distribution centered around 0.54, with most tracks having a danceability score between 0.4 and 0.7.

<iframe
  src="assets/popularity-hist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Popularity has a very skewed distribution. About 31% of tracks have a popularity score of 0, while only about 10% have a score of 70 or higher.


**Bivariate Analysis**

<iframe
  src="assets/danceability-popularity-genre.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The relationship between danceability and popularity varies by genre. For reggae and hip-hop, popularity decreases as danceability increases. For classical, country, and metal, popularity increases slightly, while ambient shows almost no change. When all genres are combined, these different trends cancel each other out.


**Interesting Aggregates**

The table shows the average popularity of each genre across different danceability ranges. A blank cell means there are no tracks in that group.

When we look at all tracks together, popularity does not change much as danceability increases. However, when we look at each genre separately, we see noticeable differences. For example, the average popularity of hip-hop decreases from 62.4 to 32.5, while classical increases from 5.7 to 25.2. This shows us that genre plays an important role in the relationship between danceability and popularity.

| track_genre | 0–0.2 | 0.2–0.4 | 0.4–0.6 | 0.6–0.8 | 0.8–1.0 |
| --- | --- | --- | --- | --- | --- |
| ambient | 39.4 | 48.4 | 48 | 35.4 | 56.7 |
| classical | 5.7 | 11.7 | 14.5 | 25.2 | |
| country | 48 | 14 | 17.8 | 16.6 | 24.8 |
| hip-hop | | 62.4 | 52.5 | 46.1 | 32.5 |
| metal | 44.9 | 40.8 | 45.2 | 43.7 | 40 |
| reggae | | 48.1 | 33.2 | 22.5 | 21 |

## Assessment of Missingness

### NMAR Analysis
The only column with a significant amount of missing values is 'tempo'. We believe 'tempo' may be NMAR (not missing at random). Spotify estimates tempo using an algorithm to detect beats so tracks with no proper detectable beat (like classical music) won't have a proper tempo reading. Due to this, whether tempo is recorded depends on the tempo value itself, thus making it NMAR. Additional data that could make the missingness MAR would be a measure of rhythmic strength for each track. This additional column would explain the missingness in the tempo column, thus making it MAR. 

### Missingness Dependency 

We ran permutation tests (1,000 shuffles each) on our sample to see what the missingness of `tempo` depends on. We used the difference in means as the test statistic for numeric columns and the total variation distance (TVD) for categorical columns, with a significance level of 0.05.


## Hypothesis Testing

**Null Hypothesis:** There is no correlation between danceability and popularity among tracks in our six genres (classical, hip-hop, metal, ambient, reggae, country).
**Alternate Hypothesis:** There is a nonzero correlation between danceability and popularity among tracks in our six genres.
**Test Statistic:** Pearson Correlation Coefficient
**Significance Level:** 0.05
**Resulting P-Value:** 0.0939
**Conclusion:** Since our p-value is greater than the significance level (0.0939 > 0.05), we fail to reject the null hypothesis.

## Framing a Prediction Problem

**Prediction problem:** Can we predict whether a track will be popular on Spotify from its audio features and metadata?

**Type:** Binary Classification 

**Response Variable:** `high_popularity`
This returns 1 if a track's Spotify popularity score is at least 70 and 0 otherwise. We chose this variable because it continues the theme of our project. In Hypothesis Testing, we found that danceability has a very weak relationship with popularity, so now we’ve decided to explore how to predict popularity by exploring more features. We chose binary classification for easier distinction of ‘popular’ and ‘not popular’ tracks. The value 70 was chosen since it gives enough popular tracks to evaluate on.

**Evaluation metric:** F1 score on the popular class
We chose this metric because it combines precision and recall. It checks how often the model is right when it identifies a track as popular and how many actual popular tracks it detects. We didn’t choose accuracy because the results would be misleading. Due to only 10% of our dataset’s tracks being popular, a model that predicted “not popular” for every track would be right 90% of the time while not finding popular tracks at all.

**Time of prediction:** In this case, we are predicting a track’s popularity at the time it was released. This means we would know all the audio features (like danceability, energy, tempo, etc.) and metadata that is fixed at release (like whether the track is explicit and number of artists). 


## Baseline Model

We used logistic regression in a single sklearn pipeline. The model predicts whether a track has popularity greater than or equal to 70 (1) or not (0). It uses class_weight='balanced' due to the fact that only 10% of tracks are popular, so the model pays more attention to the rare popular tracks. We split the data 80/20 into training and testing sets, stratified on the target so both sets have the same share of popular tracks.

There are 4 features total:
- Quantitative (2): danceability and energy (left as is)
- Ordinal (0): None
- Nominal (2): track_genre and explicit

One-hot encoding was used on track_genre and explicit. This turns each category into its own 0/1 column so it's easy for the model to use. We performed the encoding inside the pipeline. The quantitative columns listed above were left as is. We also set handle_unknown='ignore', so that the model wouldn't crash if it's exposed to a new category that it didn't recognize from training.

On the test set, our model got an F1 score of 0.274 and its precision was 0.164. Its recall was 0.830 and its accuracy was 0.559. On the training set, the F1 score was 0.272, which is very similar. This shows that the model generalizes similarly to the new data as on the training data, so it's not overfitting.

However, we do not think our baseline model is working well. Its precision is very low, being 0.164. This means only about ⅙ of the tracks it labels as popular are actually popular. Its recall is high, being 0.830, but that's only because the model calls many songs popular, making a lot of incorrect guesses. Its accuracy is also low (0.559) because class_weight='balanced' causes the model to flag many tracks as popular, meaning it misclassifies many of the unpopular tracks. A model that always guessed "not popular" would be right about 90% of the time, so we used F1 instead of accuracy. The model is most likely performing badly because it only has 4 features, and logistic regression can only learn linear patterns, not patterns where a feature behaves differently across genres.

## Final Model

### Features We Added
- **`release_year`:** We believe popularity is also based on recency. Newer songs tend to have more recent listening so we decided to add a feature that represents that. We parsed from 'release_date' to get the year by taking the first four characters as the year.
- **`n_artists`:** This feature counts the number of artists. We counted names in 'artists' which were separated by semicolons. Since collaborations combine audiences of several artists, we believe they would reach more listeners and therefore be more likely to become popular.
- **`tempo` with a missing-value indicator:** Our missingness analysis showed that `tempo` is missing mostly for ambient and classical tracks. We filled the gaps with the median so the model can run, and added a 0/1 column marking which tracks were filled. That way the model can use the pattern of missingness as a signal instead of losing it.
- **Additional audio features:** (`loudness`, `speechiness`, `acousticness`, `instrumentalness`, `liveness`, `valence`, `duration_ms`) These features were not used by the baseline so we decided to incorporate them this time. Since each of them describes a different aspect of how a track sounds, we believed that together they could give the model more valuable information to separate popular from unpopular tracks than danceability and energy alone.

### Model and Hyperparameter Selection

**Algorithm:** RandomForestClassifier
We used 300 trees inside a single sklearn Pipeline with all preprocessing.Because only about 10% of tracks are popular, we weighted popular tracks more heavily during training so the model doesn't just predict "not popular" for everything.
We chose this algorithm because the baseline's main weakness was that logistic regression gives each feature one fixed weight for every track. Our EDA showed that the danceability and popularity relationship changes direction by genre. A Random Forest Classifier can learn such relationship changes by genre unlike logistic regression. 

**Hyperparameters tuned:**
- `max_depth` (options 4, 8, 12, None) - limits how complex each tree can get in order to control overfitting.
- `min_samples_leaf` (options 1, 5, 10, 20) - requires several tracks in each leaf, thus smoothing predictions on noisy data.

**Method for Selecting Hyperparameters:** `GridSearchCV` with 5-fold cross-validation on the training set only, scored by F1 on the popular class
The best combination was `max_depth = 12` and `min_samples_leaf = 20`, with a cross-validated F1 of 0.321.

**Choosing the overall model:** We also trained a logistic regression with the same new features, tuned over its regularization strength `C` (best `C = 10`, cross-validated F1 = 0.276). We picked the final model by cross-validated F1, which favored the random forest (0.321 vs. 0.276).

### Performance Compared to the Baseline

All numbers below are on the same held-out test set.

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Baseline: Logistic Regression (4 features) | 0.559 | 0.164 | 0.830 | 0.274 |
| Logistic Regression + new features | 0.559 | 0.162 | 0.812 | 0.270 |
| **Final: Random Forest + new features** | **0.783** | **0.242** | **0.545** | **0.335** |

Our final model improves on the baseline's F1 (0.335 vs. 0.274) and precision (0.242 vs. 0.164). Also, its recall is lower (0.545 vs. 0.830) meaning it detects less of the popular tracks but a greater portion of the tracks it detects are actually popular. Accuracy rose for the same reason.

To see where the improvement came from (adding new features or changing the algorithm), we separated the changes. Adding the new features to logistic regression did not help (F1 0.274 → 0.270), so a linear model could not use them. For the random forest, we compared a forest on the baseline's four features to a forest on all features, using the same hyperparameters and the same repeated 5-fold cross-validation on the training set. The new features raised mean cross-validated F1 from 0.299 to 0.323 and the full-feature forest did better in 12 of 15 folds. Both forests used the hyperparameters tuned for the full feature set, which may slightly favor it, so we treat this comparison as supporting evidence. This means that the two changes made an impact: the forest captured nonlinear and genre-specific patterns that logistic regression couldn't and it benefited from the new features.


## Fairness Analysis

**Group X:** high-danceability tracks (danceability at or above the test-set median) 
**Group Y:** low-danceability tracks (below the median)

**Evaluation metric:** precision on the popular class, meaning how often a track the model flags as popular really is popular. 

**Null hypothesis:** The model is fair. Its precision for high- and low-danceability tracks is the same, and any difference is due to random chance.

**Alternative hypothesis:** The model is unfair. Its precision differs between high- and low-danceability tracks.

**Test statistic:** precision (high danceability) minus precision (low danceability), computed with a permutation test of 5,000 shuffles of the group labels. 

**Significance level:** 0.05 (two-sided)

**Result:** Precision was 0.272 for high-danceability tracks (147 flagged) and 0.200 for low-danceability tracks (105 flagged), an observed difference of 0.072. 
**Resulting p-value:** 0.171

**Conclusion:** Our p-value is above the significance level (0.171 > 0.05) so we fail to reject the null hypothesis. The model was a little more precise for high-danceability tracks, but a gap this size can easily be due to chance. This means there's no evidence that the model treats the 2 groups different.

