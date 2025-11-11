Lab4:

Text Cleaning and Normalization
- Converted all `review_text` to lowercase.
- Removed punctuation, extra whitespace, and malformed characters using regex.
- Replaced URLs, numbers, and emojis with standardized placeholders (`<URL>`, `<NUM>`, `<EMOJI>`) using the `re` and `emoji` libraries.
- Trimmed and filtered out reviews shorter than 10 characters to remove noise.
- Created a clean column: `cleaned_text`.

Feature Extraction in Databricks
Notebook: `Lab_4_Feature_Engineering.ipynb`

a. Basic Text Features
- `review_length_words` → `int` (word count via `split(" ")`)
- `review_length_chars` → `int` (character count)
> These capture reviewer verbosity and writing style.

b. TF-IDF with N-grams
- Used `TfidfVectorizer(max_features=1000, ngram_range=(1,2), stop_words='english')`
- Reduced dimensionality with TruncatedSVD (10 components) → columns: `tfidf_svd_0` to `tfidf_svd_9` (`float`)
> Captures term importance and common phrases (e.g., "highly recommend", "waste of time").

c. Sentiment Analysis
- Applied `TextBlob` to compute polarity score → `sentiment_polarity` (`float`, range [-1, 1])
> Quantifies emotional tone (negative → neutral → positive).

d. Semantic Embeddings (Sentence-BERT + PCA)
- Used `sentence-transformers/all-MiniLM-L6-v2` (384-dim embeddings)
- Applied PCA (n_components=10) fitted **only on train** → columns: `bert_emb_0` to `bert_emb_9` (`float`)
> Captures deep semantic meaning (e.g., "amazing plot twist" ≈ "mind-blowing ending").

Final Output
- Training dataset saved to:  
`abfss://lakehouse@goodreadsreviews60107216.dfs.core.windows.net/gold/feature_v2/train/`
- Contains **all original columns + 24 engineered features**:
- 2 length features (`int`)
- 10 TF-IDF SVD components (`float`)
- 1 sentiment score (`float`)
- 10 BERT embeddings (`float`)
- All feature names are consistent, types are appropriate, and derivations are meaningful.
