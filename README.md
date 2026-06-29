# 🎬 Movie Recommender System

A content-based movie recommendation system built using Python, Streamlit, and TMDB (The Movie Database) dataset. It recommends similar movies based on user selection using Cosine Similarity.

[![Hugging Face Spaces](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Spaces-blue)](https://huggingface.co/spaces/Abhisheknanaware/movie-recommender)

🚀 **Live Demo:** [Hugging Face Space - Movie Recommender](https://huggingface.co/spaces/Abhisheknanaware/movie-recommender)

---

## 🌟 Features
- **Content-Based Filtering**: Suggests top 5 movies similar to the selected movie.
- **Dynamic Poster Fetching**: Fetches high-quality posters in real-time from TMDB API.
- **Interactive UI**: Clean, interactive dropdown selection and visual display using Streamlit.
- **Dockerized**: Easy setup and deployment via Docker.

---

## 🛠️ Technology Stack
- **Frontend**: [Streamlit](https://streamlit.io/)
- **Data Manipulation**: [Pandas](https://pandas.pydata.org/)
- **Machine Learning**: Cosine Similarity (Text Vectorization)
- **API Integration**: [The Movie Database (TMDB) API](https://www.themoviedb.org/)
- **Deployment**: Hugging Face Spaces (Docker-based)

---

## 📁 Project Structure

```text
recommendation/
│
├── model/
│   ├── movie_list.pkl           # Pickled dataframe of movie metadata
│   └── similarity.pkl           # Cosine similarity matrix (serialized)
│
├── tmdb_5000_movies.csv         # TMDB Movies dataset
├── tmdb_5000_credits.csv        # TMDB Credits dataset
│
├── app.py                       # Main Streamlit web application
├── recommendation.ipynb         # Jupyter Notebook for data analysis & model building
├── requirements.txt             # Python dependencies
├── Dockerfile                   # Docker container configuration
└── README.md                    # Project documentation
```

---

## 🚀 Running the Project Locally

### Prerequisites
Make sure you have Python 3.9+ installed.

### Step 1: Install Dependencies
Navigate to the directory and run:
```bash
pip install -r requirements.txt
```

### Step 2: Run the Application
Start the Streamlit development server:
```bash
streamlit run app.py
```
Open your browser and navigate to `http://localhost:8501`.

---

## 🐳 Running with Docker

You can also run the application using Docker:

### Step 1: Build the Docker Image
```bash
docker build -t movie-recommender .
```

### Step 2: Run the Container
```bash
docker run -p 8501:8501 movie-recommender
```
Open `http://localhost:8501` to view the running app.

---

## 🌐 Deployment to Hugging Face Spaces

This application is configured for deployment on Hugging Face Spaces using the Docker SDK.

1. Create a new Space on [Hugging Face](https://huggingface.co/spaces).
2. Choose **Docker** as the SDK.
3. Push the files in this directory to your Hugging Face Space repository. Hugging Face will automatically build and deploy the container based on the `Dockerfile`.
