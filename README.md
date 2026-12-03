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

## Framing a Prediction Problem

## Baseline Model

## Final Model

## Fairness Analysis
