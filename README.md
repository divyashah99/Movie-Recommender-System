# 🎬 Movie Recommender System

A full-stack movie recommendation web application that combines **TF-IDF content-based filtering** with **TMDB API** integration to deliver personalized movie suggestions. Built with **FastAPI** (backend) and **Streamlit** (frontend).

---

## 📸 Overview

The app lets users:
- Browse **home feeds** (trending, popular, top-rated, now playing, upcoming) powered by TMDB
- **Search movies** by keyword with live autocomplete suggestions
- View **movie details** (poster, backdrop, overview, genres, release date)
- Get **two types of recommendations** per movie:
  - 🔎 **TF-IDF Similar Movies** — content-based similarity from a local dataset
  - 🎭 **Genre-based Recommendations** — popularity-sorted picks from TMDB Discover API

---

## 🏗️ Architecture

```
┌─────────────────────┐         ┌──────────────────────────┐
│   Streamlit (app.py)│ ──────► │   FastAPI API (main.py)  │
│   (Frontend / UI)   │         │   (Backend / REST API)   │
└─────────────────────┘         └────────────┬─────────────┘
                                              │
                            ┌─────────────────┴──────────────┐
                            │                                │
                   ┌────────▼──────────┐       ┌────────────▼────────┐
                   │  Local Pickle DB  │       │    TMDB REST API    │
                   │ df.pkl, tfidf.pkl │       │  (Posters, Search,  │
                   │ tfidf_matrix.pkl  │       │   Discover, Detail) │
                   │ indices.pkl       │       └─────────────────────┘
                   └───────────────────┘
```

---

## 📁 Project Structure

```
movie-rec-system/
├── app.py                  # Streamlit frontend
├── main.py                 # FastAPI backend
├── movies.ipynb            # Data preprocessing & model building notebook
├── movies_metadata.csv     # Source movie metadata dataset
├── df.pkl                  # Preprocessed movie DataFrame
├── indices.pkl             # Title-to-index mapping for TF-IDF lookup
├── tfidf.pkl               # Fitted TF-IDF vectorizer
├── tfidf_matrix.pkl        # Precomputed TF-IDF sparse matrix
├── requirements.txt        # Python dependencies
├── runtime.txt             # Python version specification
└── .gitignore
```

---

## ⚙️ Tech Stack

| Layer       | Technology                                      |
|-------------|--------------------------------------------------|
| Frontend    | Streamlit 1.36                                  |
| Backend API | FastAPI 0.111, Uvicorn 0.30                     |
| ML/NLP      | Scikit-learn (TF-IDF), SciPy (sparse matrix), NumPy, Pandas |
| Data Source | TMDB API (posters, search, genre discovery)     |
| HTTP Client | HTTPX (async)                                   |
| Runtime     | Python 3.11.9                                   |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11.9
- A [TMDB API key](https://www.themoviedb.org/settings/api)

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/movie-rec-system.git
cd movie-rec-system
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
source .venv/bin/activate        # On Windows: .venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Set Up Environment Variables

Create a `.env` file in the project root:

```env
TMDB_API_KEY=your_tmdb_api_key_here
```

### 5. Run the FastAPI Backend

```bash
uvicorn main:app --reload --port 8000
```

The API will be available at `http://127.0.0.1:8000`.  
Interactive docs at `http://127.0.0.1:8000/docs`.

### 6. Run the Streamlit Frontend

In a separate terminal:

```bash
streamlit run app.py
```

---

## 🔌 API Endpoints

| Method | Endpoint              | Description                                              |
|--------|-----------------------|----------------------------------------------------------|
| GET    | `/health`             | Health check                                             |
| GET    | `/home`               | Home feed — trending, popular, top_rated, etc.          |
| GET    | `/tmdb/search`        | Keyword search (returns raw TMDB results for suggestions)|
| GET    | `/movie/id/{tmdb_id}` | Full movie details by TMDB ID                            |
| GET    | `/recommend/genre`    | Genre-based recommendations by TMDB ID                  |
| GET    | `/recommend/tfidf`    | TF-IDF recommendations by movie title                    |
| GET    | `/movie/search`       | Bundle: details + TF-IDF recs + genre recs by query     |

### Example Requests

```bash
# Get trending movies
GET /home?category=trending&limit=24

# Search for a movie
GET /tmdb/search?query=avengers

# Get recommendations bundle
GET /movie/search?query=The+Dark+Knight&tfidf_top_n=12&genre_limit=12

# Genre-based recommendations
GET /recommend/genre?tmdb_id=155&limit=18
```

---

## 🧠 How the Recommendation Works

### TF-IDF Content-Based Filtering

1. During preprocessing (`movies.ipynb`), movie metadata (overview, genres, keywords, etc.) is vectorized using **TF-IDF**.
2. The resulting sparse matrix and title-to-index mappings are serialized to pickle files.
3. At runtime, the API loads these pickles on startup.
4. For a given query title, cosine similarity is computed against all movies using matrix multiplication, and the top-N results are returned.

### Genre-Based Recommendations

Uses TMDB's `/discover/movie` endpoint filtered by the primary genre of the selected movie, sorted by popularity.

---

## 🌐 Deployment

The backend is deployed on [Render](https://render.com) at:

```
https://movie-rec-466x.onrender.com
```

The Streamlit frontend points to this URL by default (see `API_BASE` in `app.py`). For local development, update `API_BASE` to `http://127.0.0.1:8000`.

---

## 🔒 Environment Variables

| Variable       | Description                     | Required |
|----------------|---------------------------------|----------|
| `TMDB_API_KEY` | Your TMDB API v3 read key       | ✅ Yes   |

---

## 📦 Dependencies

```
fastapi==0.111.0
uvicorn==0.30.1
python-dotenv==1.0.1
httpx==0.27.0
pandas==2.2.2
numpy==2.0.1
scipy==1.13.1
scikit-learn==1.5.1
streamlit==1.36.0
```

---

## 📝 Notes

- The pickle files (`df.pkl`, `indices.pkl`, `tfidf.pkl`, `tfidf_matrix.pkl`) must be generated from `movies.ipynb` before running the API. They are prebuilt and included in the repo.
- Poster images are fetched from TMDB's CDN (`https://image.tmdb.org/t/p/w500`).
- TF-IDF recommendations gracefully fall back to the user's search query if the exact movie title isn't found in the local dataset.

---

## 📄 License

This project is open-source. Feel free to use and modify it for personal or educational purposes.