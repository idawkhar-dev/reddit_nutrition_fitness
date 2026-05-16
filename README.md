# Unveiling Topics in Online Nutrition and Fitness Discourse on Reddit

> BERTopic-based topic modelling analysis of community discussions on r/nutrition and r/fitness.

---

## Problem Statement

Fitness and nutrition conversations have increasingly moved to social media, where influencer-driven content can be misleading or conflicting — contributing to issues like eating disorders and muscle dysmorphia in young users. Despite growing concerns about the impact of online health discourse, there is limited research into what topics actually dominate community-driven (non-influencer) fitness and nutrition discussions on Reddit. Understanding these themes can help identify gaps between online narratives and evidence-based health guidance.

---

## Project Objective

**Research Question:** What are the common topics of online discussions about nutrition and fitness on Reddit?

---

## Method Used

### Dataset
- **Sources:** r/nutrition and r/fitness subreddits on Reddit
- **Collection:** Top 500 posts per subreddit (search limit set to 600 to account for posts without a body), collected via **PRAW API** over two weeks starting March 8, 2025
- **Final dataset:** 1,000 posts (combined from both subreddits)
- Top posts were preferred over hot posts to avoid temporal bias and ensure higher-quality, community-upvoted content

### Preprocessing (NLTK)
- Lowercasing, URL removal, special character removal
- Tokenization and lemmatization via `WordNetLemmatizer`
- Standard English stop words removed + custom domain-specific stop words (e.g., "day", "week", "exercise", "fitness", "lose")
- Common bigrams preserved as single tokens (e.g., `weight_loss`, `intermittent_fasting`, `caloric_deficit`) to maintain phrase context
- Rare words (frequency ≤ 5) removed

### Model: BERTopic
- **Sentence Transformer** (`all-MiniLM-L6-v2`) used to generate contextual word embeddings
- **CountVectorizer** applied for text feature extraction (unigrams + bigrams, max_df=0.85, min_df=2)
- BERTopic clustered embeddings into topics; importance scores computed via **TF-IDF**
- Two configurations compared: `min_topic_size = 5` and `min_topic_size = 10`

---

## Results

### Topics Identified (min_topic_size = 5) — 12 Topics

| Topic ID | Theme | Description |
|---|---|---|
| 0 | Fitness & Workout | Personal fitness journeys, gym routines, and progress |
| 1 | Hydration & Beverages | Water intake, artificial sweeteners, alcohol, stevia |
| 2 | Healthy vs. Unhealthy Food | Debates on food quality and portion size |
| 3 | Calorie Management | Calorie counting, meal planning, weight management |
| 4 & 9 | Vitamins & Supplements | Nutritional deficiencies, multivitamins, natural sources |
| 5 | Mental Health & Well-being | Mindful living, mental health impact on fitness |
| 6 | Gut Health | Fiber, microbiome, probiotic discussions |
| 7 | Ketogenic Diet | Keto lifestyle, ketosis, low-carb routines |
| 8 | Oil & Mortality Risks | Health impacts of oil and spicy food consumption |
| 10 | Obesity in America | Lifestyle choices and obesity as a public health issue |
| 11 | Carbohydrates & Processed Food | White rice, bread, refined carbs, processed food impact |
| 12 | Protein Sources | Chicken, beef, soy, milk, plant vs. animal protein |

### Topics Identified (min_topic_size = 10) — 3 Topics

| Topic ID | Theme | Description |
|---|---|---|
| 0 | Health & Nutrition | General health requirements and nutrition advice |
| 1 | Gym & Fitness | Fitness regimes, workout sharing, progress tracking |
| 2 | Keto & Intermittent Fasting | Ketogenic diet and fasting lifestyle posts |

### Key Finding
`min_topic_size = 5` produced richer, more granular topic representations — capturing niche themes like gut health, mental well-being, and vitamin deficiencies that were missed at `min_topic_size = 10`. The larger minimum size produced only 3 broad, high-coherence topics, losing important nuance.

Word cloud and importance score histograms confirmed that at size 5, more words contribute broadly to topics (gradual score distribution), while at size 10, word contributions are more selective and clustered around lower scores (0.05 or less).

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3.x-blue) ![BERTopic](https://img.shields.io/badge/BERTopic-Topic%20Modelling-purple) ![PRAW](https://img.shields.io/badge/PRAW-Reddit%20API-orange)

`Python` · `BERTopic` · `Sentence Transformers` · `NLTK` · `PRAW` · `CountVectorizer` · `TF-IDF` · `Matplotlib` · `Seaborn` · `WordCloud`

---

## Author

Ishwari Sandeep Dawkhar — SP25-639-SMM (Spring 2025)
