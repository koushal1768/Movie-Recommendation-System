# 🎬 Movie Recommendation System

A comprehensive movie recommendation system that combines content-based filtering using TF-IDF vectorization with TMDB API integration for a rich, interactive movie discovery experience.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
- [How It Works](#how-it-works)
- [Data Processing](#data-processing)
- [Deployment](#deployment)
- [Contributing](#contributing)

## 🎯 Overview

This project is a full-stack movie recommendation system that provides intelligent movie suggestions based on:
- **Content-Based Filtering**: Uses TF-IDF (Term Frequency-Inverse Document Frequency) vectorization and cosine similarity to find movies with similar content
- **Genre-Based Recommendations**: Leverages TMDB API to discover movies in similar genres
- **Interactive UI**: Streamlit-based frontend for seamless movie browsing and discovery

The system processes movie metadata (overview, genres, taglines) to create a recommendation engine that suggests movies based on content similarity.

## ✨ Features

- 🔍 **Movie Search**: Search movies by title with autocomplete suggestions
- 📊 **Home Feed**: Browse trending, popular, top-rated, upcoming, and now-playing movies
- 🎭 **Content-Based Recommendations**: Get movie suggestions based on TF-IDF similarity scores
- 🏷️ **Genre-Based Recommendations**: Discover movies in similar genres
- 📱 **Movie Details**: View comprehensive movie information including overview, genres, release date, and posters
- 🖼️ **Poster Display**: Beautiful poster grid layout for easy browsing
- 🔄 **Real-time API Integration**: Live data from TMDB (The Movie Database) API

## 🏗️ Architecture

The project follows a client-server architecture:

```
┌─────────────────┐         ┌──────────────────┐         ┌─────────────┐
│  Streamlit UI   │ ◄─────► │   FastAPI Backend │ ◄─────► │  TMDB API   │
│    (app.py)     │         │     (main.py)     │         │             │
└─────────────────┘         └──────────────────┘         └─────────────┘
                                      │
                                      ▼
                            ┌──────────────────┐
                            │  Pickle Files     │
                            │  (TF-IDF Models) │
                            └──────────────────┘
```

### Components:

1. **Frontend (Streamlit)**: Interactive web interface for users
2. **Backend (FastAPI)**: RESTful API server handling recommendations and TMDB integration
3. **ML Models**: Pre-trained TF-IDF vectorizer and similarity matrices stored as pickle files
4. **External API**: TMDB for movie metadata, posters, and discovery

## 🛠️ Technology Stack

### Backend
- **FastAPI** (0.111.0): Modern, fast web framework for building APIs
- **Uvicorn** (0.30.1): ASGI server for running FastAPI
- **Pandas** (2.2.2): Data manipulation and analysis
- **NumPy** (2.0.1): Numerical computing
- **Scikit-learn** (1.5.1): Machine learning library for TF-IDF vectorization
- **SciPy** (1.13.1): Scientific computing for cosine similarity
- **httpx** (0.27.0): Async HTTP client for TMDB API calls
- **python-dotenv** (1.0.1): Environment variable management

### Frontend
- **Streamlit** (1.36.0): Interactive web application framework

### Data Processing
- **NLTK**: Natural language processing for text preprocessing
- **Jupyter Notebook**: Data exploration and model training

## 📁 Project Structure

```
movie-rec-main/
│
├── app.py                 # Streamlit frontend application
├── main.py                # FastAPI backend server
├── movies.ipynb           # Jupyter notebook for data processing
├── movies_metadata.csv     # Raw movie dataset
│
├── df.pkl                 # Processed DataFrame (pickled)
├── indices.pkl            # Title-to-index mapping (pickled)
├── tfidf_matrix.pkl       # TF-IDF similarity matrix (pickled)
├── tfidf.pkl              # TF-IDF vectorizer object (pickled)
│
├── requirements.txt       # Python dependencies
├── runtime.txt           # Python runtime version for deployment
└── README.md             # Project documentation
```

## 🚀 Installation

### Prerequisites

- Python 3.11.9 (as specified in `runtime.txt`)
- TMDB API Key ([Get one here](https://www.themoviedb.org/settings/api))

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd movie-rec-main
```

### Step 2: Create Virtual Environment

```bash
python -m venv venv

# On Windows
venv\Scripts\activate

# On macOS/Linux
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Download NLTK Data

If you're processing data from scratch, you'll need NLTK data:

```python
import nltk
nltk.download('stopwords')
nltk.download('wordnet')
```

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the project root:

```env
TMDB_API_KEY=your_tmdb_api_key_here
```

**Important**: The application requires a valid TMDB API key to function. Without it, the backend will fail to start.

### API Base URL

The Streamlit app (`app.py`) is configured to use:
- Production: `https://movie-rec-466x.onrender.com`
- Local: `http://127.0.0.1:8000`

You can modify the `API_BASE` variable in `app.py` to point to your backend server.

## 💻 Usage

### Running the Backend Server

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at `http://localhost:8000`

### Running the Frontend

```bash
streamlit run app.py
```

The UI will open in your browser at `http://localhost:8501`

### Accessing API Documentation

FastAPI provides automatic interactive API documentation:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## 🔌 API Endpoints

### Health Check
- **GET** `/health`
  - Returns server status

### Home Feed
- **GET** `/home?category={category}&limit={limit}`
  - Categories: `trending`, `popular`, `top_rated`, `upcoming`, `now_playing`
  - Returns list of movie cards with posters

### Movie Search
- **GET** `/tmdb/search?query={query}&page={page}`
  - Searches TMDB for movies matching the query
  - Returns raw TMDB search results

### Movie Details
- **GET** `/movie/id/{tmdb_id}`
  - Returns detailed information about a specific movie

### Recommendations

#### TF-IDF Recommendations
- **GET** `/recommend/tfidf?title={title}&top_n={n}`
  - Returns content-based recommendations using TF-IDF similarity

#### Genre Recommendations
- **GET** `/recommend/genre?tmdb_id={id}&limit={n}`
  - Returns movies in similar genres

#### Combined Search Bundle
- **GET** `/movie/search?query={query}&tfidf_top_n={n}&genre_limit={n}`
  - Returns movie details + TF-IDF recommendations + genre recommendations in one response

## 🧠 How It Works

### Content-Based Filtering (TF-IDF)

1. **Text Preprocessing**:
   - Combines movie overview, genres, and tagline into a single text field
   - Converts to lowercase, removes punctuation
   - Removes stopwords and applies lemmatization

2. **Vectorization**:
   - Uses TF-IDF vectorizer with:
     - Max features: 50,000
     - N-gram range: (1, 2) - captures unigrams and bigrams
     - English stopwords removed

3. **Similarity Calculation**:
   - Computes cosine similarity between movie vectors
   - Higher similarity scores indicate more similar content

4. **Recommendation**:
   - For a given movie, finds top N movies with highest cosine similarity
   - Excludes the query movie itself from results

### Genre-Based Recommendations

1. Fetches movie details from TMDB
2. Extracts the primary genre
3. Uses TMDB's discover API to find popular movies in that genre
4. Filters out the original movie from results

### Data Flow

```
User Input (Movie Title)
    ↓
TMDB Search → Get TMDB ID
    ↓
Fetch Movie Details
    ↓
┌─────────────────┬──────────────────┐
│  TF-IDF Search  │  Genre Discovery  │
│  (Local Dataset)│  (TMDB API)       │
└─────────────────┴──────────────────┘
    ↓                    ↓
Similar Movies      Genre Matches
    ↓                    ↓
    └────────┬───────────┘
             ↓
    Combined Recommendations
```

## 📊 Data Processing

The data processing pipeline (documented in `movies.ipynb`) includes:

1. **Data Loading**: Reads `movies_metadata.csv` (45,466 entries)
2. **Data Cleaning**:
   - Removes duplicates
   - Drops rows with missing titles
   - Fills missing overviews and taglines with empty strings
3. **Feature Engineering**:
   - Extracts genre names from JSON format
   - Combines overview, genres, and tagline into `tags` column
4. **Text Preprocessing**:
   - Lowercasing
   - Punctuation removal
   - Stopword removal
   - Lemmatization
5. **Model Training**:
   - Creates TF-IDF matrix
   - Builds title-to-index mapping
   - Saves models as pickle files

### Pickle Files Explained

- **df.pkl**: Processed DataFrame with cleaned movie data
- **indices.pkl**: Mapping from movie title to DataFrame index
- **tfidf_matrix.pkl**: Precomputed TF-IDF vector matrix (sparse)
- **tfidf.pkl**: Trained TF-IDF vectorizer object

## 🚢 Deployment

### Backend Deployment (Render/Heroku/etc.)

1. Ensure `runtime.txt` specifies Python version
2. Set environment variable `TMDB_API_KEY` in deployment platform
3. Ensure all pickle files are included in deployment
4. Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`

### Frontend Deployment

Streamlit apps can be deployed on:
- **Streamlit Cloud**: Connect GitHub repo
- **Heroku**: Use `Procfile` with `streamlit run app.py`
- **Docker**: Containerize the application

### Environment Variables for Production

```env
TMDB_API_KEY=your_production_api_key
```

## 🔧 Troubleshooting

### Common Issues

1. **TMDB API Key Missing**
   - Error: `RuntimeError: TMDB_API_KEY missing`
   - Solution: Create `.env` file with your API key

2. **Pickle Files Not Found**
   - Error: `FileNotFoundError` when loading pickles
   - Solution: Ensure all `.pkl` files are in the project root

3. **Port Already in Use**
   - Error: `Address already in use`
   - Solution: Change port or kill existing process

4. **NLTK Data Missing**
   - Error: `Resource 'stopwords' not found`
   - Solution: Run `nltk.download('stopwords')` and `nltk.download('wordnet')`

## 📝 Notes

- The TF-IDF model is pre-trained and stored in pickle files. To retrain:
  1. Run all cells in `movies.ipynb`
  2. This will regenerate all pickle files
  3. Restart the backend server

- The system uses cosine similarity for recommendations, which works well for text-based content similarity.

- TMDB API has rate limits. The application includes error handling for API failures.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available for educational purposes.

## 🙏 Acknowledgments

- **TMDB (The Movie Database)**: For providing comprehensive movie data and API
- **Streamlit**: For the excellent web framework
- **FastAPI**: For the modern Python web framework
- **Scikit-learn**: For machine learning utilities

---

**Built with ❤️ for movie enthusiasts**
