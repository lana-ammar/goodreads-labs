Lab3:

Data Processing in Databricks

Notebooks: load_silver_data.ipynb (loads raw to Silver, creates Delta table curated_reviews), Final_cleaning.ipynb (final cleaning and saving to Gold).
Bronze: Raw JSON/GZ files loaded as-is.
Silver: Parsed JSON, schema enforcement, basic validation (e.g., drop nulls in critical fields like rating/review_text).
Gold: Advanced cleaning:
Dropped duplicates (review_id, user_id + book_id).
Normalized text: Trim/lower review_text, title, name; regex replace non-alphanum chars.
Filtered short reviews (<10 chars).
Cast types (e.g., rating to float).
Added features: review_length_words (word count), aggregations (avg_rating, num_reviews per book).
Saved as Delta: abfss://lakehouse@goodreadsreviews60107216.dfs.core.windows.net/gold/curated_reviews/ and gold/features_v1/.

Explanations:
Deduplication avoids bias in ML models.
Normalization ensures text consistency for feature extraction.
Aggregations provide book-level insights (e.g., avg_rating as a feature).
Columns: Clear names (e.g., review_text string cleaned, rating float, review_length_words int); types appropriate for ML (numerical for stats, string for text).


Output

Final Gold dataset: 4128 rows (sample shown in notebook).
Schema: book_id (str), review_id (str), title (str), author_id (str), name (str), user_id (str), rating (float), review_text (str), language (str), n_votes (long), date_added (str), review_length_words (int), avg_rating (double), num_reviews (long).
