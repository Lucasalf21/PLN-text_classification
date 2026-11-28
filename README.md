# Central Bank Statement Classification

A natural language processing project that classifies sentences from central bank communications by monetary policy stance, whether they are forward-looking, and how certain they are. It compares classical classifiers using bag-of-words, TF-IDF, and sentence embeddings.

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

The modeling notebook uses one shared split for sparse and dense features. It fits the TF-IDF and bag-of-words vectorizers on training data only. The saved outputs are historical and predate these changes. Rerun the notebook before quoting scores for the revised pipeline.

## Dataset attribution

The included CSV comes from the WCB dataset by Agam Shah, Siddhant Sukhani, Huzaifa Pardawala, and collaborators. The upstream dataset is licensed under CC BY-NC-SA 4.0. [Dataset card and citation](https://huggingface.co/datasets/gtfintechlab/all_annotated_sentences_25000)
