<div align="center">

# 🛒 Applied Recommender Systems with Python

### Study Companion · Notes, Roadmap and Run Guide

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-deep%20learning-FF6F00?logo=tensorflow&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-graph-008CC1?logo=neo4j&logoColor=white)

</div>

> **Attribution.** This repository is a fork of the official code for the book
> [*Applied Recommender Systems with Python*](https://link.springer.com/book/10.1007/978-1-4842-8954-9)
> by **Akshay Kulkarni, Adarsha Shivananda, Anoosh Kulkarni and V Adithya Krishnan** (Apress, 2023).
> The notebooks and datasets are the authors' work and remain under their [license](LICENSE.txt).
> What I added are the guides in this README and in [`docs/`](docs/), written while learning the topic.
> If you want the book, please [get it from the publisher](https://link.springer.com/book/10.1007/978-1-4842-8954-9).

---

## Why this repo

Recommender systems are the engine behind "customers also bought", personalised feeds and product suggestions. This collection walks through the main families of approaches on one retail dataset, from a simple bestseller list to neural networks and graph databases. This companion adds a map of the topic, clear run instructions and a list of the practical problems you will hit when running the notebooks today.

## The big picture

![Recommender systems landscape](docs/images/recsys-landscape.svg)

Read the notebooks in order. Each step adds a new kind of signal or a more powerful model, and the concepts build on each other. A deeper explanation of when to choose each approach is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Chapter map

| Chapter | Technique | Notebook | Main libraries | Data |
|---|---|---|---|---|
| 1 | Popularity and "buy again" rules | `Chapter - 1/` | pandas, seaborn | `data.csv` |
| 2 | EDA and market basket analysis (Apriori) | `Chapter - 2/` | mlxtend, networkx, wordcloud | `data.csv` |
| 3 | Content-based filtering (TF-IDF, Word2Vec, fastText, GloVe) | `Chapter - 3/` | scikit-learn, gensim | `Rec_sys_content.csv` |
| 4 | Collaborative filtering: user–user, item–item, KNN | `Chapter - 4, 5/` | scikit-learn, scipy | `data.csv` |
| 5 | Collaborative filtering: NMF, SVD, co-clustering | `Chapter - 4, 5/` | Surprise | `Rec_sys_data.xlsx` |
| 6 | Hybrid recommender | `Chapter - 6/` | LightFM | `Rec_sys_data.xlsx` |
| 7 | Clustering-based recommendation | `Chapter - 7/` | scikit-learn, NLTK | `Rec_sys_data.xlsx` |
| 9 | Neural collaborative filtering | `Chapter - 9/` | TensorFlow, Microsoft Recommenders | `Rec_sys_data.xlsx` |
| 10 | Graph-based recommendation | `Chapter - 10/` | Neo4j, py2neo | `Rec_sys_data.xlsx` |

There is no notebook for chapter 8 in the repository.

## Datasets

| File | Rows | Content |
|---|---|---|
| `Data/data.csv` | 541,909 | Online retail transactions: invoice, product, quantity, date, price, customer, country (4,372 customers, 4,070 products, 38 countries) |
| `Data/Rec_sys_content.csv` | 3,958 | Product name, description, category, brand and price |
| `Data/Rec_sys_data.xlsx` | | Three sheets: `order` (272,404 rows), `customer` (4,372 rows with gender, age, income, zip code, segment) and `product` (29,912 rows) |

`Data/mba_data` is a byte-for-byte copy of `data.csv`.

## Getting started

```bash
git clone https://github.com/AymenRebhi430/applied-recommender-systems-python.git
cd applied-recommender-systems-python
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

The notebooks load their data with relative paths, so **copy or link the file you need next to the notebook** (or edit the path in the first data cell) before running it.

## Known gotchas

Things that will trip you up when you run the notebooks, so you can save time:

| Chapter | Issue | Fix |
|---|---|---|
| 4 | Reads `xyz.csv`, which is not in the repository | Use `Data/data.csv` |
| 5 | Installs `surprise` | The package is published as `scikit-surprise` |
| 3 | Needs pre-trained word vectors (Word2Vec, GloVe, fastText) that are not included | Download them using the links inside the notebook; GloVe is read from `glove.6B.300d.txt` |
| 10 | Reads `Rec_sys_data-1.xlsx` and needs a running Neo4j database | Point the path to `Rec_sys_data.xlsx` and start Neo4j locally or on AuraDB |
| 9 | Part of it reads from `/content/drive/My Drive/`, a Google Colab path | Run on Colab with Drive mounted, or change the path; a GPU is recommended |
| 6 | `lightfm` can fail to build on recent Python versions | Use Python 3.9 or 3.10, or a prebuilt wheel |

## What I learned

- **Start simple.** Popularity and "buy again" rules are quick to build and hard to beat on new users.
- **Frequently bought together is not personalisation.** Association rules describe baskets, not individuals.
- **Content-based methods solve the cold-start problem for new items**, because they only need descriptions.
- **Collaborative filtering needs interactions**, and gets better with more of them, but struggles with new users and items.
- **Hybrid models combine both**, which is why they are common in production.
- **Always evaluate against a baseline.** A sophisticated model should beat "most popular".

## Repository layout

```
.
├── Chapter - 1/ … Chapter - 10/   # Notebooks from the book's authors
├── Data/                          # Datasets from the book's authors
├── docs/
│   ├── ARCHITECTURE.md            # How the approaches relate and when to use them
│   └── images/recsys-landscape.svg
├── LICENSE.txt                    # The authors' license (unchanged)
├── requirements.txt
└── README.md
```

## License and credits

The code and data are © 2023 Akshay Kulkarni, Adarsha Shivananda, Anoosh Kulkarni and V Adithya Krishnan, under the license in [LICENSE.txt](LICENSE.txt), which allows personal use and learning and does **not** allow commercial reuse or reuse in educational materials without permission from the copyright holders. Please read it before reusing anything. The documentation I added is my own writing.
