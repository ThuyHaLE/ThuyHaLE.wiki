# Natural Language Understanding (NLU)

**Natural Language Understanding (NLU)** focuses on enabling computers to comprehend the meaning and context of human language, allowing machines to interpret text similarly to humans.

---

## 1. Core Functionalities

- **Extracting Meaning**: 
  Aims to understand the intent, sentiment, and overall message conveyed in a sentence or passage.
  
- **Analyzing Context**: 
  Considers the surrounding context of the language. For instance, the phrase "the bank is closed" can have different meanings depending on whether it refers to a financial institution or a riverbank.
  
- **Disambiguation**: 
  Addresses ambiguities in language, resolving situations where a word or phrase may have multiple meanings.

---

## 2. How NLU Works

- **Breaking it Down**: 
  Breaks down the input text into smaller components, such as words, phrases, and sentences.
  
- **Understanding Relationships**: 
  Analyzes relationships between components, involving part-of-speech tagging (identifying nouns, verbs, etc.) and recognizing grammatical structures.
  
- **Deriving Meaning**: 
  Infers the meaning of the text based on the analysis, often considering the context in which the language is used.

---

## 3. Common NLU Tasks

- **Text Classification**: 
  Automatically categorizes text into predefined categories. Examples include:
  - Sentiment analysis (positive, negative, neutral)
  - Spam filtering (spam, not spam)
  - Topic labeling (sports, politics, entertainment)
  - [Sentence Classifier using Dependency Parsing (Trankit)](https://colab.research.google.com/drive/1T76FLqelbCPs59RjpeiwqO3d7cjaLaAb?usp=sharing)

- **Named Entity Recognition (NER)**: 
  Identifies and classifies named entities in text, such as people, organizations, locations, dates, and monetary values, for information extraction or question answering.

- **Text Summarization**: 
  Generates a concise summary of long texts while preserving key points and meaning, useful for grasping main ideas quickly.

- **Machine Translation**: 
  Understands the source language (e.g., English) and translates it accurately into the target language (e.g., Spanish) while preserving meaning and intent.

- **Question Answering**: 
  Answers questions for information retrieval from a knowledge base or responds to more challenging open-ended questions requiring reasoning and inference.

- **Part-of-Speech Tagging (POS)**: 
  Assigns grammatical labels (e.g., noun, verb, adjective) to each word in a sentence. This fundamental step provides valuable information about sentence structure for various downstream tasks.
  - [Part-Of-Speech Tagging using Hidden Markov Model](https://colab.research.google.com/drive/1h_DSf0bV5d0kHEpFeWkpCIC3ghSjA3_O?usp=sharing)

- **Sentiment Analysis**: 
  Goes beyond simple classification (positive, negative) to analyze a text's emotional tone or opinion, applicable to product reviews, social media posts, or customer feedback.

- **Dialogue Management**: 
  Enables chatbots or virtual assistants to understand user intent in conversations, track dialogue flow, and generate appropriate responses.

- **Textual Entailment**: 
  Determines if the meaning of one sentence (hypothesis) is entailed by another (text), requiring the NLU system to understand logical relationships between sentences.

- **Natural Language Inference**: 
  Similar to textual entailment, it involves reasoning about the relationship between two sentences to determine if the hypothesis can be inferred from the premise.
