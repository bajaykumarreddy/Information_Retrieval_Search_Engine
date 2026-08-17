# Information Retrieval Search Engine

A Natural Language Processing / Information Retrieval project implementing and evaluating multiple document-ranking approaches on the Cranfield collection.

## Project Components

### Part 2 & 3 — Preprocessing and Vector Space Model
The `Part_2_3/` directory contains the preprocessing pipeline and a basic information-retrieval search engine based on the Vector Space Model (VSM).

Pipeline:
- Sentence segmentation
- Tokenization
- Inflection reduction
- Stopword removal
- Vector Space Model retrieval
- Evaluation using Precision@k, Recall@k, F-score@k, nDCG@k, and MAP

Run from inside `Part_2_3/`:

```bash
python main.py -dataset cranfield/ -out_folder output/
```

For custom queries:

```bash
python main.py -custom -dataset cranfield/ -out_folder output/
```

### Part 5 — Retrieval Model Comparison
The `Part_5/` directory contains implementations and experiments for:

- Vector Space Model (VSM)
- BM25
- Latent Semantic Analysis (LSA)
- Hybrid LSA + BM25
- Hyperparameter selection for LSA
- Hybrid alpha-value selection
- VSM failure-case analysis
- Hypothesis testing
- Retrieval evaluation

The corresponding plots and experiment outputs are retained under `Part_5/Outputs/`.

## Dataset

The project uses the Cranfield information-retrieval collection. Dataset files are stored in:

```text
Part_2_3/cranfield/
Part_5/cranfield/
```

## Requirements

Python 3.x is recommended.

Install the common dependencies with:

```bash
pip install -r requirements.txt
```

The Part 2/3 preprocessing pipeline also requires NLTK resources. Run once:

```python
import nltk
nltk.download('punkt')
nltk.download('stopwords')
nltk.download('wordnet')
```

## Repository Structure

```text
information-retrieval-search-engine/
├── README.md
├── requirements.txt
├── .gitignore
├── docs/
│   ├── PART_1_2_3_4.pdf
│   └── PART_5.pdf
├── Part_2_3/
│   ├── main.py
│   ├── informationRetrieval.py
│   ├── evaluation.py
│   ├── sentenceSegmentation.py
│   ├── tokenization.py
│   ├── inflectionReduction.py
│   ├── stopwordRemoval.py
│   ├── util.py
│   ├── cranfield/
│   └── output/
└── Part_5/
    ├── VSM_IMPLEMENTATION.py
    ├── BM25_IMPLEMENTATION.py
    ├── LSA_IMPLEMENTATION.py
    ├── HYBRID_LSA+BM25_IMPLEMENTATION.py
    ├── LSA_K_VALUE_FINDER.py
    ├── HYBRID_ALPHA_VALUE_FINDER.py
    ├── VSM_FAILURE_CASES.py
    ├── HYPOTHESIS_TESTING.py
    ├── evaluation.py
    ├── cranfield/
    └── Outputs/
```

## Notes

The original assignment reports are included in `docs/` for reference. Generated intermediate files and experiment plots that were already present in the submitted project have been retained where useful.
