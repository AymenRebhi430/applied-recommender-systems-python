# How the approaches fit together

This guide explains how the recommender families covered in the notebooks relate to each other and how to choose between them.

![Landscape](images/recsys-landscape.svg)

## 1. A generic recommender pipeline

```mermaid
flowchart LR
    A[Raw data<br/>orders, products, customers] --> B[Cleaning and EDA]
    B --> C[Feature building<br/>basket, text, matrix, graph]
    C --> D[Candidate generation<br/>similar, popular, related]
    D --> E[Ranking<br/>score and sort]
    E --> F[Top-N recommendations]
    F --> G[Evaluation<br/>offline metrics, A/B tests]
    G -.feedback.-> B
```

Each notebook mostly implements the candidate-generation and ranking steps with a different technique.

## 2. What each family needs

| Approach | Needs | Handles new users | Handles new items | Personalised |
|---|---|---|---|---|
| Popularity / buy again | Transactions | Yes | No | No / partly |
| Association rules | Baskets | Yes (given a basket) | No | No |
| Content-based | Item descriptions | Needs a profile | Yes | Yes |
| Collaborative filtering | User–item interactions | No | No | Yes |
| Hybrid | Interactions and features | Partly | Partly | Yes |
| Clustering | Features | Yes, via a segment | Yes, via a group | Group level |
| Neural CF | Many interactions | No | No | Yes |
| Graph-based | Relationships | Partly | Partly | Yes |

"New users" and "new items" are the **cold-start** problem, which is the main reason to combine approaches.

## 3. Choosing an approach

```mermaid
flowchart TD
    S[Start] --> Q1{Do you have<br/>user history?}
    Q1 -- No --> P[Popularity, or content-based<br/>if you have item text]
    Q1 -- Yes --> Q2{Do you have item<br/>or user features?}
    Q2 -- No --> CF[Collaborative filtering<br/>KNN, SVD, NMF]
    Q2 -- Yes --> Q3{Enough data and<br/>compute for deep models?}
    Q3 -- No --> H[Hybrid, e.g. LightFM]
    Q3 -- Yes --> N[Neural CF, or graph methods<br/>if relationships matter]
```

## 4. Evaluation checklist

- Compare every model against a **popularity baseline**.
- Split data **by time** when possible, so you do not train on the future.
- Look at ranking metrics (precision@k, recall@k, NDCG), not only rating error.
- Check **coverage and diversity**, not just accuracy.
- Validate with an online **A/B test** before trusting offline results.

## 5. Concepts glossary

| Term | Meaning |
|---|---|
| Cold start | No history for a new user or item |
| Implicit feedback | Behaviour such as purchases, as opposed to explicit ratings |
| Sparsity | Most user–item pairs have no interaction |
| Support / confidence / lift | Metrics for association rules |
| Cosine similarity | Angle-based similarity between two vectors |
| Matrix factorisation | Learns hidden factors for users and items from the interaction matrix |
