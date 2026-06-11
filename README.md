# Patent Similarity and Novelty Detection

This project is a deep learning-based system for finding patents similar to a user idea and estimating how novel the idea is.

## What Has Been Done So Far

- Loaded the patent dataset from `dl_set.csv` in `project.ipynb`.
- Checked the dataset shape, columns, missing values, and duplicates.
- Identified duplicate patent records using `patent_id`, `title`, and `abstract` checks.
- Cleaned the text by normalizing case and spacing, and saved a cleaned dataset.
- Created cleaned text columns such as `title_clean` and `abstract_clean` for later use.

## Current Notebook Workflow

The work is being done in `project.ipynb`.

Current focus:

1. Basic data cleaning
2. Duplicate removal
3. Text normalization
4. Train/dev/holdout splitting
5. Embedding generation with a Transformer model
6. Similarity search with FAISS
7. Novelty score estimation

## Files in the Workspace

- `dl_set.csv` - raw patent dataset
- `project.ipynb` - main notebook used for exploration and preprocessing
- `README.md` - project summary and progress tracking

## Next Steps

- Split the cleaned data into train, dev, and holdout sets.
- Generate embeddings for the dev set using Sentence-BERT or PatentBERT.
- Build a FAISS index for similarity search.
- Add a FastAPI or Flask endpoint for querying similar patents.

## Goal

The final goal is to let a user submit an invention idea, retrieve the most similar existing patents, and produce a novelty score.