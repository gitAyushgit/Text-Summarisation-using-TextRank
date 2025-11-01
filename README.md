# Textrank_algo
## Text Summarization using TextRank

This repository contains a Python implementation of the TextRank algorithm for text summarization. The implementation leverages `nltk` for text clean-up, including tokenization and stopwords removal. It uses ConceptNet word vectors/embeddings to meaningfully quantify and vectorize words and sentences. The cosine similarity measure is employed for the preparation of the similarity matrix, while `networkx` is utilized to apply the TextRank algorithm and calculate sentence scores. This combination of tools ensures a robust and efficient text summarization process.

# Input/Output

reads a csv data file 'demo_articles.csv'
and sumarizes the article/text, to ten sentences.
