# Cosine Similarity Document Search (`cosine_similarity.ipynb`)

This notebook implements a TF-IDF-based document search using `TfidfVectorizer` and `cosine_similarity` from `scikit-learn`. It converts a small corpus of five sample technology sentences and a user-entered search query into TF-IDF vectors, computes the cosine similarity score between the query and each document, prints all similarity scores, and identifies the most relevant matching document using `argmax()`.
