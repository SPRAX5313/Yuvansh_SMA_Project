# Yuvansh_SMA_Project

# What Do Users Really Think About Generative-AI Apps?
### An NLP Analysis of 70,000 Google Play Reviews



---

## 1. Project Overview

Generative-AI assistants such as ChatGPT, Gemini, Copilot, Perplexity, Claude, DeepSeek and Grok are now mass-market mobile apps. Their Google Play reviews are a large, unfiltered record of what users love, what frustrates them and why they switch.

This project applies the full text-analytics toolkit from the course to that data and turns the output into product and strategy insights.

**Business questions**
1. What is the overall sentiment towards Gen-AI apps, and how does it differ across apps?
2. Which words, entities and themes dominate user conversation?
3. What do unhappy users complain about, and what do happy users praise?
4. Do two different sentiment methods (rule-based vs deep-learning) agree, and which one aligns better with the star rating?

---

## 2. Dataset

| Item | Detail |
|---|---|
| **Name** | *User Perception of Generative AI in Mobile Applications: Google Play Store Reviews Dataset* |
| **Source** | Mendeley Data (Version 1) |
| **Link** | https://data.mendeley.com/datasets/dnkdxxdpzk |
| **DOI** | 10.17632/dnkdxxdpzk.1 |
| **Size** | 70,000 reviews x 19 columns |
| **Apps covered** | ChatGPT, Google Gemini, Microsoft Copilot, Perplexity AI, Claude AI, DeepSeek, Grok |
| **File used** | `reviews_all_GenAI.csv` (download from the link above) |

**Key columns used:** `content` (review text), `score` (1-5 stars), `app_name`.

**Why this dataset:** it is large, recent, covers several competing products (allowing between-app comparison) and has star ratings that serve as an approximate benchmark for sentiment methods.

**Data flow**

| Stage | Rows |
|---|---|
| Raw file | 70,000 |
| After removing empty, duplicate and non-English-looking reviews | 44,891 |
| Analysis sample (stratified by app, capped at 40,000) | 40,004 |
| After text cleaning | 35,893 |
| With usable tokens (used for topic modelling) | 30,777 |
| RoBERTa sentiment sample | 6,000 |

> The raw CSV is not included in this repository because of its size. Download it from the Mendeley link above and place it as shown in the *How to run* section.

---

## 3. Methodology

| # | Stage | What was done | Why |
|---|---|---|---|
| 1 | **Data collection** | Downloaded the published dataset from Mendeley Data (repository route) | Large, ready-made, multi-app corpus |
| 2 | **EDA** | Reviews per app, rating distribution, review length | Detect bias and skew before modelling |
| 3 | **Preprocessing** | URL/HTML removal, emoji-to-text, stretched-word reduction, contraction expansion, lowercasing, stopword removal (negations kept), spaCy lemmatisation, POS filtering (noun/adj/verb/proper noun) | Clean input for topic models |
| 4 | **POS tagging** | spaCy on lightly-cleaned text; top nouns, adjectives and verbs; adjectives compared between 1-2 star and 4-5 star reviews | Separates *what* users discuss from *how* they feel |
| 5 | **NER** | spaCy `en_core_web_sm`; top ORG, PRODUCT, PERSON, GPE, MONEY, DATE entities; competitor-mention counts | Competitive and pricing intelligence |
| 6 | **Sentiment, Method 1** | **VADER** (lexicon and rule based) | Fast, built for social-media text |
| 7 | **Sentiment, Method 2** | **RoBERTa** (`cardiffnlp/twitter-roberta-base-sentiment-latest`) | Context-aware transformer |
| 8 | **Method comparison** | Distribution, agreement, Cohen's kappa, accuracy and F1 against the star-rating benchmark, confusion matrices, disagreement examples | Judge which method to trust |
| 9 | **Topic modelling, Technique 1** | **LDA** on word counts, k chosen with c_v coherence | Probabilistic, broad themes |
| 10 | **Topic modelling, Technique 2** | **NMF** on TF-IDF, k chosen with c_v coherence | Sharper topics on short text |
| 11 | **Topic comparison and linkage** | Jaccard overlap of LDA and NMF top words; share of negative reviews and average rating per topic; topic mix per app | Turns themes into priorities |

**Design choice:** two text versions are kept. `review_light` (minimal cleaning, keeps casing, punctuation and negations) feeds VADER, RoBERTa, POS and NER. `review_clean` / `tokens` (full pipeline) feeds word clouds, LDA and NMF.

---

## 4. Key Results

### Dataset overview
Average star rating by app (sample of 40,004 reviews):

| App | Reviews | Avg. rating |
|---|---|---|
| Qrok / Grok | 5,251 | 4.49 |
| Microsoft Copilot | 5,840 | 4.48 |
| ChatGPT | 4,995 | 4.27 |
| Perplexity AI | 6,486 | 4.17 |
| Google Gemini | 3,561 | 3.89 |
| Claude AI | 7,418 | 3.86 |
| DeepSeek | 6,453 | 3.72 |

Reviews are short: the median is 8 words and the mean is about 15 words.

### Sentiment: VADER vs RoBERTa
Sentiment share (%) on the 6,000-review sample:

| | VADER | RoBERTa | Star-rating benchmark |
|---|---|---|---|
| Positive | 72.7 | 64.5 | 74.6 |
| Neutral | 12.4 | 12.5 | 5.9 |
| Negative | 14.9 | 23.0 | 19.5 |

Agreement with the star-rating benchmark:

| Method | Accuracy | Macro-F1 | Weighted-F1 |
|---|---|---|---|
| VADER | 0.758 | 0.533 | 0.777 |
| RoBERTa | **0.797** | **0.603** | **0.824** |

- The two methods disagreed on **21.0%** of reviews.
- RoBERTa is the better match to the star ratings. It finds more negative reviews than VADER (23.0% vs 14.9%), whose lexicon misses sarcasm and contextual complaints.
- On the full 40k set, VADER labels 73.4% of reviews positive, 14.8% negative and 11.8% neutral.

### Sentiment by app (RoBERTa, % of sample)

| App | Positive | Neutral | Negative |
|---|---|---|---|
| Microsoft Copilot | 75.2 | 10.9 | 13.9 |
| Qrok / Grok | 72.8 | 11.2 | 15.9 |
| Perplexity AI | 71.3 | 10.3 | 18.4 |
| ChatGPT | 65.9 | 14.2 | 20.0 |
| Claude AI | 58.3 | 11.5 | 30.2 |
| Google Gemini | 57.0 | 20.0 | 22.9 |
| DeepSeek | 54.1 | 13.8 | 32.1 |

### Topic modelling

| | LDA | NMF |
|---|---|---|
| Input | word counts | TF-IDF |
| k values tested | 4, 6, 8, 10, 12 | 4, 6, 8, 10, 12 |
| Best k by c_v coherence | 6 (0.488) | 12 (0.517) |

- Both methods surface a praise theme (*love, great, thank, helpful, easy*) and an emoji/appreciation theme (*smile, face, heart*).
- LDA also separates product-experience words (*image, voice, response, feature, update*) from pricing/access words (*free, pay, version, download*) and answer-quality words (*answer, question, information, accurate, wrong*).
- Linking topics to sentiment: the topics with the highest share of negative reviews (NMF topics 11 and 5, about 24% negative) have noticeably lower average ratings (about 3.5-3.65) than the praise topics (4.5-4.7 stars, 3-6% negative).

> Replace this section with the final topic labels and insights once you have written them in Section 14 of the notebook.

---

## 5. Repository Structure

```
.
├── Yuvansh_MBA25301_SMA_Project.ipynb   # Full analysis with markdown commentary
├── README.md
├── requirements.txt                     # (optional) dependencies
└── data/
    ├── genai_reviews_processed.csv          # output: cleaned reviews + VADER + topic labels
    └── genai_reviews_sentiment_sample.csv   # output: 6,000-review VADER vs RoBERTa sample
```

The raw file `reviews_all_GenAI.csv` is **not** committed (download it from Mendeley).

---

## 6. How to Run

**Option A: Google Colab (recommended)**
1. Upload `Yuvansh_MBA25301_SMA_Project.ipynb` to Colab.
2. Download the dataset from https://data.mendeley.com/datasets/dnkdxxdpzk and upload it as `/content/reviews_all_GenAI.csv`.
3. Switch to a GPU runtime (*Runtime > Change runtime type*) so the RoBERTa step runs faster.
4. Run all cells. The first cell installs dependencies. Restart the runtime if prompted.

**Option B: Local**
```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install pandas numpy matplotlib seaborn wordcloud scikit-learn gensim spacy vaderSentiment transformers torch emoji
python -m spacy download en_core_web_sm
jupyter notebook Yuvansh_MBA25301_SMA_Project.ipynb
```
Set `DATA_PATH` in Section 3 to the location of the CSV.

**Tunable parameters:** `MAX_ROWS` (rows in the main analysis), `TRANSFORMER_SAMPLE` (rows scored by RoBERTa), `K_RANGE`, `K_LDA`, `K_NMF`.

---

## 7. Tech Stack

Python | pandas, NumPy | matplotlib, seaborn, WordCloud | spaCy | VADER | Hugging Face Transformers + PyTorch | scikit-learn (LDA, NMF, metrics) | gensim (coherence) | emoji

---

## 8. Limitations

- **Selection bias:** app-store reviewers are self-selected and skew towards very happy or very unhappy users.
- **English-only filter:** an ASCII-ratio rule removes non-English reviews, so regional views are under-represented.
- **Model limits:** VADER cannot read context or sarcasm; RoBERTa was trained on tweets, not app reviews; `en_core_web_sm` mislabels some app names and slang in NER.
- **Sampling:** RoBERTa was run on a 6,000-review sample for speed.
- **Benchmark is approximate:** star ratings do not always match review text.
- **Topic modelling is subjective:** the choice of k and the topic labels involve judgement.
- **Snapshot in time:** opinions change quickly with every model release.

---

## 9. References

- Dataset: *User Perception of Generative AI in Mobile Applications: Google Play Store Reviews Dataset*, Mendeley Data, DOI 10.17632/dnkdxxdpzk.1.
- Hutto, C. and Gilbert, E. (2014). VADER: A Parsimonious Rule-based Model for Sentiment Analysis of Social Media Text.
- Loureiro, D. et al. (2022). TimeLMs: Diachronic Language Models from Twitter (source of `cardiffnlp/twitter-roberta-base-sentiment-latest`).
- Blei, D., Ng, A. and Jordan, M. (2003). Latent Dirichlet Allocation. *JMLR*.
- Lee, D. and Seung, H. (1999). Learning the parts of objects by non-negative matrix factorization. *Nature*.
- spaCy, scikit-learn, gensim and Hugging Face Transformers documentation.
