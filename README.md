# movie-recommender
Movie recommender using genre similarity, KNN and a hybrid method
# Movie Recommender System

Give it a movie you like and it suggests similar movies.

## Problem
There are too many movies to choose from. This project narrows 9,742 movies down to a short list.

## Methods
- **Genre-based (content-based):** compares movie genres using cosine similarity.
- **Rating-based (collaborative filtering):** uses K-Nearest Neighbors with cosine distance on ratings, after subtracting each user's average.
- **Hybrid:** 40% genre similarity + 40% rating similarity + 20% average rating.

## Evaluation
The rating-based method is checked with leave-one-out HitRate@10 and compared with a popularity baseline. The hybrid method is not evaluated yet.

## Dataset
MovieLens Latest Small from [GroupLens](https://grouplens.org/datasets/movielens/): 9,742 movies and 100,836 ratings.

The data is not included in this repository.

## How to run
1. Download `ml-latest-small.zip` from the link above.
2. Unzip it in the same folder as the notebook.
3. Install the libraries: `pip install -r requirements.txt`
4. Open `movie_recommender.ipynb` and run all cells in order.

## Tools
Python, pandas, NumPy, SciPy, scikit-learn, Jupyter

## Limitations and next steps
- Hybrid weights were chosen by hand and are not tuned.
- Movies with fewer than 20 ratings are not recommended by the rating-based or hybrid methods.
- A front end with movie posters is a possible next step.
