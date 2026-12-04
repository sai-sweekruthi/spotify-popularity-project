# Can Audio Features Predict a Popular Spotify Song?

** By Sai Korada and Sarayu Kocharlakota**


## Introduction

Our dataset contains audio and metadata features for 114,000 tracks across 114 genres, from the Spotify Web API. The audio features are computed by Spotify's algorithms and the metadata includes features like genre and whether a genre is explicit. We decided to focus on six musically distinct genres: classical, hip-hop, metal, ambient, reggae, and country.

**Our question:** Do more danceable tracks tend to be more popular and how well can audio features predict whether a track is popular?

Although danceability is often seen as the key to a hit song, we test whether its relationship to popularity is actually true. Following this, we explore how well audio features can be the key to a popular song. 

**Number of rows:** -- in our six-genre sample after data cleaning

**Relevant columns:**
- 'popularity': Spotify's popularity score (1-100)
- 'danceability': how suitable a track is for dancing (0-1)
- 'track_genre': genre of track
- 'tempo': estimated beats per minute

## Data Cleaning and Exploratory Data Analysis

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
**Resulting P-Value:** --
**Conclusion:** --

## Framing a Prediction Problem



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

## Fairness Analysis
