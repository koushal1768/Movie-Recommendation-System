# Movie Recommender

Lightweight movie recommendation service (FastAPI backend + Streamlit frontend) using TMDB + local TF-IDF recommendations.

## Project structure
- app.py — Streamlit frontend (UI + calls to API)
- main.py — FastAPI backend (TMDB proxy + TF-IDF recommendations)
- movies_metadata.csv — raw dataset used to build TF-IDF
- df.pkl, indices.pkl, tfidf.pkl, tfidf_matrix.pkl — serialized resources used by the API
- requirements.txt — Python dependencies
- runtime.txt — Python runtime version

## Features
- Browse TMDB home feeds (trending, popular, top rated)
- Search TMDB by keyword (autocomplete + results grid)
- Movie details with posters and overview
- Recommendations:
  - TF-IDF based similar titles (local dataset)
  - Genre-based recommendations via TMDB discover

## Requirements
- Python (see `runtime.txt`) — recommended Python 3.11
- TMDB API key (set as `TMDB_API_KEY` in a `.env` file)

Install dependencies:

```bash
pip install -r requirements.txt
```

## Setup
1. Create a `.env` file in the project root with:

```
TMDB_API_KEY=your_tmdb_api_key_here
```

2. Ensure the pickle files (`df.pkl`, `indices.pkl`, `tfidf_matrix.pkl`, `tfidf.pkl`) are present in the project folder. These are loaded on FastAPI startup.

## Running

Run the API (from the project folder):

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Run the Streamlit frontend (separate terminal):

```bash
streamlit run app.py
```

The Streamlit app expects the API base to be reachable. By default `app.py` points at `https://movie-rec-466x.onrender.com` or `http://127.0.0.1:8000`.

## Important notes
- You must provide a valid `TMDB_API_KEY` or the backend will raise an error on startup.
- If you want to rebuild TF-IDF resources from `movies_metadata.csv`, open `movies.ipynb` (data cleaning and feature engineering steps are present).
- Pickle files can be large; keep them alongside the code or update paths in `main.py`.

## API quick reference
- `GET /health` — health check
- `GET /home?category=popular&limit=24` — home feed
- `GET /tmdb/search?query=...` — TMDB search results (raw TMDB shape)
- `GET /movie/id/{tmdb_id}` — movie details
- `GET /recommend/genre?tmdb_id=...&limit=18` — genre-based recommendations
- `GET /recommend/tfidf?query=...` — TF-IDF based recommendations (local dataset)

## Next steps
- (Optional) Add a `.gitignore` entry for local `.env` and large pickle files if committing.
- (Optional) Add dockerization for easier deployment.

---
Generated README based on the repository files.
