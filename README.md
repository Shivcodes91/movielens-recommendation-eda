# Movie Recommendation System – EDA & Proposed Solution

## Overview

This project presents an exploratory data analysis (EDA) of the MovieLens dataset to understand user–movie interactions, rating behavior, genre preferences, and tagging patterns. Based on the insights obtained, I propose a hybrid movie recommendation approach that balances personalization, reliability, and coverage.

## Dataset

The analysis uses the **MovieLens (ml-latest-small)** dataset, which includes:

* **movies.csv**: Movie titles and genres
* **ratings.csv**: User ratings on a 5-star scale
* **tags.csv**: User-generated descriptive tags
* **links.csv**: External identifiers (IMDb, TMDB)

These datasets are linked using `movieId` and `userId` where applicable.

## Exploratory Data Analysis

Key findings from the EDA include:

* Ratings are positively biased, with most values concentrated between **3.5 and 4.0 stars**.
* A small number of popular movies receive a disproportionately high number of ratings.
* Movies with perfect or very high average ratings often have **few ratings**, making rating count essential for reliability.
* Filtering movies by a minimum rating count provides a more balanced view of quality and popularity.
* Niche genres such as **Film-Noir** and **War** achieve higher average ratings, while popular genres do not always score highest.
* User activity is highly uneven, with a few very active users and many casual users.
* Tags add semantic context (themes, moods, viewing intent) beyond numeric ratings.

## Proposed Solution

I propose a **hybrid recommendation system** that combines:

* **Collaborative Filtering** using user–movie rating interactions to capture shared preferences.
* **Content-Based Filtering** using movie genres and user-generated tags to handle cold-start scenarios.
* **Popularity-Aware Ranking** that balances average ratings with rating counts to reduce bias from sparsely rated movies.

This hybrid strategy improves recommendation reliability while maintaining personalization.

## Evaluation Strategy

To assess the effectiveness of the proposed approach, the following evaluation plan can be applied:

* **RMSE / MAE** for rating prediction accuracy
* **Precision@K and Recall@K** for top-N recommendation relevance
* Comparison against a **popularity-based baseline model**

These metrics ensure both accuracy and practical usefulness.

## How to Run

1. Clone the repository
2. Install required Python libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`
3. Open and run the notebook:

   ```
   surprise_assignment_shivang.ipynb
   ```

## Future Work

* Implement collaborative filtering models (e.g., matrix factorization)
* Incorporate temporal dynamics to capture evolving user preferences
* Explore embedding-based or deep learning recommendation models

---

**Author:** Shivang
