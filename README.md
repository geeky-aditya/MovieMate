# MovieMate
🎬 MovieMate

MovieMate is a movie recommendation web application built using FastAPI, Streamlit, and Machine Learning (TF-IDF).

The system provides personalized movie recommendations based on content similarity rather than simple genre matching. Users can search for movies, view detailed information, and discover similar movies through a TF-IDF recommendation engine. Movie posters, ratings, release dates, and additional metadata are fetched using the TMDB API.

Features

- 🔍 Movie search with autocomplete suggestions
- 🎥 Detailed movie information and posters
- 🤖 Content-based recommendations using TF-IDF
- 🎭 Genre-based fallback recommendations
- ⚡ FastAPI backend for recommendation services
- 🎨 Interactive Streamlit frontend
- 🌐 TMDB API integration for real-time movie data

Tech Stack

- Python
- FastAPI
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- TMDB API

How It Works

The recommendation engine uses TF-IDF vectorization on movie metadata to calculate cosine similarity between movies. When a user selects a movie, the system identifies the most similar titles from the dataset and displays them alongside movie details fetched from TMDB.

Future Improvements

- User authentication
- Hybrid recommendation system
- Watchlist functionality
- Movie ratings and reviews
- Advanced filtering and sorting options
