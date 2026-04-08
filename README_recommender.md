# Restaurant Recommender System 🍽️
### Content-Based Filtering using TF-IDF & Cosine Similarity

A content-based recommendation engine that suggests similar restaurants based on cuisine type and location, using real-world restaurant data from the Zomato dataset.

---

## Overview

This project builds a **content-based filtering recommender system** — the same core logic used by apps like Yelp, Google Maps, and Zomato to suggest "restaurants you might like." Given a restaurant name and location, the system finds the top 10 most similar restaurants based on cuisine similarity scores.

---

## How it works

```
Dataset (Zomato) → Filter by City/Location → Feature Extraction (Cuisines)
→ TF-IDF Vectorizer → Cosine Similarity Matrix → Top 10 Recommendations
```

1. **Load & filter** — Load Zomato restaurant data, filter by city (Noida) and locality (Connaught Place)
2. **Feature extraction** — Parse and clean cuisine tags per restaurant
3. **TF-IDF vectorization** — Convert cuisine text into numerical vectors
4. **Cosine similarity** — Compute pairwise similarity between all restaurants
5. **Ranking** — Sort by similarity score + aggregate rating combined
6. **Output** — Return top 10 recommended restaurants with scores

---

## Sample output

**Input:** Find restaurants similar to `Pizza Hut` in Connaught Place

| Restaurant Name | Aggregate Rating | Cosine Similarity |
|----------------|-----------------|-------------------|
| Domino's Pizza | 3.8 | 1.00 |
| Pizza Express | 3.5 | 0.94 |
| California Pizza Kitchen | 4.1 | 0.87 |
| ... | ... | ... |

**Input:** Find restaurants similar to `Barbeque Nation` in Connaught Place
→ Returns top 10 BBQ/Grill cuisine restaurants ranked by similarity + rating

---

## Tech stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Pandas | Data loading, filtering, manipulation |
| NumPy | Numerical operations |
| Scikit-learn (TfidfVectorizer) | Text feature extraction |
| Scikit-learn (cosine_similarity) | Similarity computation |
| Matplotlib / Seaborn | Data visualization & EDA |
| Regex (re) | Cuisine text cleaning |

---

## How to run

```bash
# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn

# Run the notebook
jupyter notebook RestaurantRecommenderSystem-ContentBasedFiltering.ipynb
```

> **Note:** Update the dataset file path in Cell 7 to your local path, or use the public dataset URL provided in the notebook header.

---

## Key concepts demonstrated

- **Content-based filtering** — recommending based on item features (cuisines), not user behavior
- **TF-IDF vectorization** — converting text cuisine tags into weighted numerical vectors
- **Cosine similarity** — measuring how similar two restaurants are based on their cuisine vectors
- **Reverse index mapping** — efficiently looking up restaurants by name
- **Combined ranking** — sorting by both similarity score AND aggregate rating

---

## Dataset

- **Source:** Zomato restaurant dataset
- **Features used:** Restaurant Name, Cuisines, Locality, City, Aggregate Rating
- **Scope:** Filtered to Connaught Place, New Delhi

---

## Author

**Atageldi Kakabayev** — AI/ML Developer | GenAI · NLP · Recommender Systems  
[LinkedIn](https://linkedin.com/in/atageldi-kakabayev) · [GitHub](https://github.com/Atash22)
