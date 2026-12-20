# Spotify Music Analysis

## Project Overview
This project explores Spotify music data using Python and Exploratory Data Analysis (EDA). It focuses on understanding music trends, track popularity, artist performance, music genres, and audio characteristics.

The analysis aims to identify patterns in popular tracks and understand how different audio features relate to track popularity.

## Dataset
- **Source:** [Spotify Tracks Dataset – Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)
- **Original Records:** 114,000
- **Records After Cleaning:** 113,999
- **Features:** 20 columns before removing the unnecessary index column.
- **Genres:** 114 unique genres

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

1. Data loading and inspection
2. Data quality analysis
3. Handling missing values
4. Removing unnecessary columns
5. Exploratory Data Analysis (EDA)
6. Track popularity distribution analysis
7. Genre and artist analysis
8. Spotify audio feature analysis
9. Popular vs less popular track comparison
10. Musical characteristics analysis
11. Correlation analysis

## Analysis Performed

### 1. Track Popularity
- Analyzed the distribution of Spotify track popularity.
- Identified the most popular tracks.
- Compared low, medium, and high popularity categories.

### 2. Genre Analysis
- Identified genres with the highest number of tracks.
- Compared average popularity across genres.

### 3. Artist Analysis
- Identified artists with the most tracks.
- Compared average artist popularity.

### 4. Audio Features Analysis
Explored the following audio characteristics:
- Danceability
- Energy
- Valence
- Acousticness
- Instrumentalness
- Speechiness
- Liveness
- Tempo
- Loudness

### 5. Additional Analysis
- Explicit vs non-explicit tracks
- Major vs minor musical modes
- Musical key distribution
- Time signature distribution
- Correlation between audio features and popularity

## Key Findings

- The dataset contains 114,000 original records and 113,999 records after cleaning.
- Tracks were grouped into low, medium, and high popularity categories.
- High-popularity tracks showed slightly higher average danceability.
- Average energy was similar across popularity categories.
- Explicit tracks had a higher average popularity than non-explicit tracks in this dataset.
- Audio feature correlations were explored to identify relationships with popularity.

## Project Files

- `spotify_music_analysis.ipynb` – Complete analysis and visualizations.
- `popularity_distribution.png` – Track popularity distribution.
- `audio_correlation_heatmap.png` – Audio feature correlation heatmap.
- `spotify_tracks_cleaned.csv` – Cleaned dataset (kept locally).

## How to Run the Project

1. Clone this repository.
2. Install the required Python libraries.
3. Download the dataset from Kaggle.
4. Place the CSV file inside the `data` folder.
5. Open `spotify_music_analysis.ipynb` in Jupyter Notebook.
6. Run the notebook cells sequentially.

## Author
B.Tech Artificial Intelligence and Data Science Student