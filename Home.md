Welcome to the movie-recommender-streamlit wiki!
import streamlit as st
import pandas as pd
import ast
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.metrics.pairwise import cosine_similarity

@st.cache_data
def load_data():
    movies = pd.read_csv('tmdb_5000_movies.csv')
    credits = pd.read_csv('tmdb_5000_credits.csv')
    movies = movies.merge(credits, left_on='id', right_on='movie_id')
    movies = movies[['movie_id', 'title', 'genres', 'keywords', 'overview', 'cast', 'crew']]
    
    def convert(obj):
        L = []
        for i in ast.literal_eval(obj):
            L.append(i['name'])
        return L
    
    def get_top_cast(obj):
        L = []
        counter = 0
        for i in ast.literal_eval(obj):
            if counter < 3:
                L.append(i['name'])
                counter += 1
            else:
                break
        return L
    
    def get_director(obj):
        for i in ast.literal_eval(obj):
            if i['job'] == 'Director':
                return i['name']
        return ''
    
    def clean_text(text):
        return str(text).lower().replace(" ", "")
    
    movies['genres'] = movies['genres'].apply(convert)
    movies['keywords'] = movies['keywords'].apply(convert)
    movies['cast'] = movies['cast'].apply(get_top_cast)
    movies['crew'] = movies['crew'].apply(get_director)
    movies['genres'] = movies['genres'].apply(lambda x: [clean_text(i) for i in x])
    movies['keywords'] = movies['keywords'].apply(lambda x: [clean_text(i) for i in x])
    movies['cast'] = movies['cast'].apply(lambda x: [clean_text(i) for i in x])
    movies['crew'] = movies['crew'].apply(clean_text)
    movies['overview'] = movies['overview'].apply(lambda x: str(x).lower().split())
    movies['tags'] = movies['overview'] + movies['genres'] + movies['keywords'] + movies['cast'] + [movies['crew']]
    movies['tags'] = movies['tags'].apply(lambda x: ' '.join(x))
    return movies

@st.cache_resource
def get_similarity(movies):
    cv = CountVectorizer(max_features=5000, stop_words='english')
    vectors = cv.fit_transform(movies['tags']).toarray()
    similarity = cosine_similarity(vectors)
    return similarity

movies = load_data()
similarity = get_similarity(movies)

st.title("🎬 Movie Recommendation System")
movie_list = movies['title'].sort_values().unique()
selected_movie = st.selectbox("Choose a movie", movie_list)

if st.button("Recommend"):
    idx = movies[movies['title'] == selected_movie].index[0]
    distances = similarity[idx]
    movie_list = sorted(list(enumerate(distances)), reverse=True, key=lambda x: x[1])[1:6]
    st.write(f"Top 5 movies similar to **{selected_movie}**:")
    for i in movie_list:
        st.write(movies.iloc[i[0]].title)[text](url)