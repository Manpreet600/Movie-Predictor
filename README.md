# Netflix Movie Recommendation System

A content-based recommender that suggests 5 Netflix titles similar to the one you pick. It uses **TF-IDF** and **cosine similarity** on the show descriptions, with a **Streamlit** web interface.

## How It Works

1. Load the Netflix titles dataset (8,807 rows, 12 columns).
2. Drop rows with a missing title or description.
3. Convert each description to a TF-IDF vector (English stop words removed).
4. Compute the cosine similarity between every pair of titles.
5. For the selected title, return the 5 most similar titles (skipping the title itself).

## Tech Stack

- Python, Pandas
- scikit-learn (`TfidfVectorizer`, `cosine_similarity`)
- Streamlit (web app)
- Google Colab and pyngrok (to run and share the app from a notebook)

## Dataset

[Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) from Kaggle (`netflix_titles.csv`). The columns include `show_id`, `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in` and `description`.

Download it and put it in the project folder (or upload it to Colab).

## Project Structure

```
├── project_movie_predictor.ipynb   # data prep, model, app and ngrok launch
├── app.py                          # Streamlit app (created by the notebook)
├── movies.pkl                      # cleaned dataframe (generated)
├── similarity.pkl                  # similarity matrix (generated)
└── netflix_titles.csv              # dataset (not included)
```

## Run It

### Option 1: Google Colab (as in the notebook)

1. Upload `netflix_titles.csv` and the notebook to Colab.
2. Run all cells in order. This creates `movies.pkl`, `similarity.pkl` and `app.py`.
3. Add your own ngrok auth token from https://dashboard.ngrok.com in the ngrok cell.
4. The last cell prints a public URL. Open it to use the app.

### Option 2: Run locally

```bash
pip install pandas scikit-learn streamlit
```

1. Run the notebook cells up to the pickle step to generate `movies.pkl` and `similarity.pkl` (change the CSV path to your local file).
2. Save the code from the `%%writefile app.py` cell as `app.py`.
3. Start the app:
```bash
   streamlit run app.py
```
4. Open http://localhost:8501.

## Usage

1. Pick a title from the dropdown.
2. Click **Recommend**.
3. The app shows 5 similar titles.

## Limitations and Ideas for Improvement

- Recommendations use only the text of the description, so they don't consider genre, cast, director or rating.
- Combining more columns into the `tags` feature (for example `listed_in`, `cast`, `director`) can improve results; the notebook has a commented-out line for this.
- The full similarity matrix is large (8,807 x 8,807), so the app uses a lot of memory and `similarity.pkl` is a big file. Computing similarity for the selected title only would avoid this.
- Adding posters (for example from the TMDB API) and a search box would improve the interface.

## License

MIT
