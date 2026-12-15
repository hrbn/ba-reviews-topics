# British Airways Customer Reviews Analysis


This project uses sentiment analysis and topic modeling to understand how passengers feel about British Airways from reviews posted on [Skytrax](https://www.airlinequality.com/airline-reviews/british-airways/).


## Methodology

The notebooks clean the review data, extract text features, and assign each review a sentiment score. BERTopic groups reviews by theme, and GPT-4o mini generates a short label for each topic.

## Installation

```bash
git clone https://github.com/hrbn/british-airways-reviews.git
cd british-airways-reviews
uv sync
```



### Usage

Run these sequentially:

1. `british_airways_1_clean.ipynb`: cleaning and preprocessing
2. `british_airways_2_nlp.ipynb`: sentiment analysis and feature extraction
3. `british_airways_3_topic_model.ipynb`: topic model with BERTopic


### Collect new reviews

To refresh the dataset, run the Skytrax scraper from the repository root.

```bash
python scraper/scrape_reviews.py
```

Then pseudonymize reviewer names before running the notebooks.

```bash
python scraper/pseudonymize.py
```
