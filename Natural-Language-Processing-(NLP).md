# Natural Language Processing (in a Big Picture)

**Natural Language Processing (NLP)** focuses on enabling computers to understand human language in both written and verbal forms, involving machine learning and deep learning techniques.  
Three main components that help machines understand natural language are (1) Tokenization, (2) Embedding, and (3) Model Architectures. 

- **Tokenization**: The initial step in NLP projects, dividing text into individual units, or "tokens," which can be words or punctuation marks.
- **Embedding**: Transforming tokens into numerical vectors to represent words. Two main concepts here are:
  - *Text Vectorization*: Turning words into numerical vectors in a one-dimensional space.
  - *Word Embedding*: Vectorization through deep learning to create dense vectors in high-dimensional space.

These numerical vectors are then fed to models for specific tasks.

---

## 1. Natural Language Processing Pipelines

### 1.1 Preprocessing

Includes tokenization, stemming, lemmatization, and stop-word removal.

- **Tokenization**
  - [Sentence-based](https://colab.research.google.com/drive/1CWyJzCyD1pc2u0JXG4C0NFyZtcJjTqK6#scrollTo=Kf2RKlgKzsro)
  - [Word-based](https://colab.research.google.com/drive/1CWyJzCyD1pc2u0JXG4C0NFyZtcJjTqK6#scrollTo=Kf2RKlgKzsro)
  - [Character-based](https://colab.research.google.com/drive/1CWyJzCyD1pc2u0JXG4C0NFyZtcJjTqK6#scrollTo=Kf2RKlgKzsro)
  - **Subword-based**
    - [BPE Algorithm – Frequency-based Model](https://colab.research.google.com/drive/1CWyJzCyD1pc2u0JXG4C0NFyZtcJjTqK6#scrollTo=Kf2RKlgKzsro)
    - [WordPiece Algorithm](https://colab.research.google.com/drive/1CWyJzCyD1pc2u0JXG4C0NFyZtcJjTqK6#scrollTo=Kf2RKlgKzsro)
    - [Unigram Algorithm – Probability-based Model](https://colab.research.google.com/drive/1CWyJzCyD1pc2u0JXG4C0NFyZtcJjTqK6#scrollTo=Kf2RKlgKzsro)
- Preprocessing Tools:
  - [spaCy](https://colab.research.google.com/drive/1VChFh5pcY-yKzXWCIHUX6DNbMmgT0RoK?usp=sharing)
  - [nltk](https://colab.research.google.com/drive/1aoimloh3KtrrkjrkgG9MlU1U_xA65lwn?usp=sharing)

### 1.2 Feature Extraction

Converting text to numerical representations.

- **Text Vectorization**:
  - Traditional Approaches
    - [One-Hot Encoding](https://colab.research.google.com/drive/1oljXnBEnNFsWQBR1ebl-u_C8bhM22-Ik?usp=sharing)
    - [Bag of Words](https://colab.research.google.com/drive/1oljXnBEnNFsWQBR1ebl-u_C8bhM22-Ik?usp=sharing)
    - [CountVectorizer](https://colab.research.google.com/drive/1oljXnBEnNFsWQBR1ebl-u_C8bhM22-Ik?usp=sharing)
    - [TF-IDF](https://colab.research.google.com/drive/1oljXnBEnNFsWQBR1ebl-u_C8bhM22-Ik?usp=sharing)
- **Word Embedding**:
  - Context-independent
    - *Neural Word Embedding*: [Word2Vec](https://colab.research.google.com/drive/1_YijyM-9mHKujbW5_PoDdvks1k5rMSt_?usp=sharing)
    - *Pretrained Word Embedding*:
      - [GloVe](https://colab.research.google.com/drive/1_YijyM-9mHKujbW5_PoDdvks1k5rMSt_?usp=sharing)
      - [FastText](https://colab.research.google.com/drive/1_YijyM-9mHKujbW5_PoDdvks1k5rMSt_?usp=sharing)
  - Context-dependent
    - *RNN-based*:
      - [ELMO](https://colab.research.google.com/drive/1MkNmcfM6Pfb2yzTUYIcPSyvTFH2Ubpnd?usp=sharing)
      - [CoVe](https://colab.research.google.com/drive/1RkPi17NjwRUOzXAsT5uUFZqBBQQPkP8Z?usp=sharing)
    - *Transformer-based*:
      - [BERT](https://colab.research.google.com/drive/1sJ6umr6JsH2VmV2gmmyq7YVMMspktYri?usp=sharing)
      - XML, RoBERTa, ALBERT
- **Document Embedding**:
  - [Doc2Vec](https://colab.research.google.com/drive/1Vq4nFMg58rvDy_pCLJv5VVDHczCrKNOX?usp=sharing)
    - Distributed Memory (DM)
    - Distributed Bag of Words (DBOW)

### 1.3 Modeling

Applying machine learning or deep learning models to process data for specific tasks. Main model architectures include:

- **Recurrent Neural Networks (RNNs)**: Effective for sequential data
  - *Long Short-Term Memory (LSTM)*
  - *Gated Recurrent Units (GRUs)*
- **Convolutional Neural Networks (CNNs)**: Suitable for capturing local patterns
- **Transformers**: State-of-the-art models like BERT and GPT, excel at capturing long-range dependencies in text.

### 1.4 Post-processing

Refining and formatting the model's output for the end application.

---

## 2. Fundamental Sub-fields of Natural Language Processing (NLP)

- **Speech Recognition**: Converting spoken language into text.
- **Natural Language Understanding (NLU)**: Interpreting the meaning of text.
- **Natural Language Generation (NLG)**: Producing human-like text based on input data.
- **Text-to-Speech (TTS)**: Converting text back into spoken language.
