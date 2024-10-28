# Retrieval-Augmented Generation (RAG)

## 1. Retrieval-Augmented Generation (RAG)
Retrieval-augmented generation (RAG) enhances traditional generative models by combining information retrieval and text generation. It first understands queries (inputs) and then generates outputs by retrieving relevant information and generating text. This combination allows each model to compensate for the other's weaknesses, resulting in more accurate and relevant responses.

**Flow**: 
**Question + Retrieval-Augmented Generation (RAG) => Answer**

### Components of Retrieval-Augmented Generation (RAG)

#### Retrieval
- **[Query (or Question) Translation](https://colab.research.google.com/drive/1gYN-LV3rjpX4YnOQ4I5_qvrB7vP6Rv0_?usp=drive_link)**: Transforming the user query into a format suitable for retrieval.
- **[Routing](https://colab.research.google.com/drive/1GVUJU9ViVF6Pt5eJfPxq2BXBlQn1r0Tl?usp=drive_link)**: Directing the query to the appropriate retrieval method or source.
- **[Query Construction](https://colab.research.google.com/drive/1tPeU7WWlM4Z4DkXXtmiC3S_toQagGBFW?usp=drive_link)**: Creating a well-defined query to maximize retrieval effectiveness.
- **[Indexing](https://colab.research.google.com/drive/10t6wsGxWT4Yd8pOLYRgUZ7gbW12njMcd?usp=drive_link)**: Organizing data to facilitate fast and efficient retrieval.
- **[Retrieval](https://colab.research.google.com/drive/1c8KAuqoc7WRyQvv7hlugyBvT_jYPxKzs?usp=drive_link)**: Extracting relevant information from the indexed data based on the query.

#### Generation
- **[Generation](https://colab.research.google.com/drive/1aJYZcQCsVia4Vay7tT53mRthgsmARwUY?usp=drive_link)**: Creating text output based on the retrieved information.

---

## 2. Retrieval-Augmented Fine-Tuning (RAFT)
Retrieval-augmented fine-tuning (RAFT) builds on RAG by integrating domain-specific fine-tuning, enhancing the model's performance for specific tasks or knowledge areas.

**Flow**: 
**RAG + Fine-Tuning => RAFT**

### Components of Retrieval-Augmented Fine-Tuning (RAFT)
- **Retrieval-Augmented Generation (RAG)**: The foundational model integrating retrieval and generation.
- **[Fine-Tuning](https://colab.research.google.com/drive/1FKaIwp_7ZugNRBAk0MBEuLSXvlbKz_Nb?usp=drive_link)**: The process of adapting the RAG model to specific tasks or domains to improve accuracy and relevance.
