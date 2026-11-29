# Central Bank Statement Classification

A classical NLP project that compares ways to classify **25,000 sentences from central bank communications**.

## Key Features

- **Three classification tasks** cover monetary policy stance, forward-looking language, and certainty.
- **Feature comparison** evaluates bag-of-words, TF-IDF, and MiniLM embeddings on the same held-out examples. The revised pipeline fits vocabularies on training data only. [Modeling notebook](project.ipynb)
- **Exploratory analysis** shows how class balance and vocabulary differ across tasks. [Exploratory notebook](data_analysis.ipynb)

The modeling notebook includes refreshed outputs from the revised pipeline.

## Run the notebooks

Use Python 3.12 and launch Jupyter from the repository root so the notebooks can resolve the dataset path.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m spacy download en_core_web_sm
jupyter lab
```

1. Open [data_analysis.ipynb](data_analysis.ipynb) and run it from the top to explore class balance, document length, and vocabulary.
2. Open [project.ipynb](project.ipynb) and run its cells from top to bottom to compare the classifiers. The first embedding run downloads the `all-MiniLM-L6-v2` model.

## Snapshot status

Both notebooks, the [25,000-sentence dataset](dataset/all_annotated_sentences_25000.csv), and the [assignment brief](description.md) are included. The Python dependencies are listed in [requirements.txt](requirements.txt). The spaCy language model is installed separately as shown above. The exploratory notebook was exercised successfully.

The modeling notebook uses one shared split for sparse and dense features. It fits the TF-IDF and bag-of-words vectorizers on training data only. The closing discussion in the notebook is retained from the original coursework.

## Dataset attribution

The included CSV comes from the WCB dataset by Agam Shah, Siddhant Sukhani, Huzaifa Pardawala, and collaborators. The upstream dataset is licensed under CC BY-NC-SA 4.0. [Dataset card and citation](https://huggingface.co/datasets/gtfintechlab/all_annotated_sentences_25000)
