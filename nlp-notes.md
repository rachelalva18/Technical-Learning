# Natural Language Processing (NLP): Study Notes

## 1. What Is NLP?

**Natural Language Processing (NLP)** is the field of AI that enables computers to **understand, interpret, generate and respond to human language** (text and speech).

It sits at the intersection of:
- **Linguistics** (grammar, meaning, context)
- **Computer science**
- **Machine learning / deep learning**

**Why it is hard:** human language is ambiguous, context-dependent, full of slang, idioms, sarcasm and spelling variations, and differs across languages.

> "I saw her duck." (the bird, or the action?)
> "Great, another Monday." (praise, or sarcasm?)

---

## 2. Two Big Sub-Areas

| Area | Meaning | Examples |
|---|---|---|
| **NLU** (Natural Language Understanding) | Extract meaning and intent from language | Sentiment analysis, intent detection, entity extraction |
| **NLG** (Natural Language Generation) | Produce human-like text | Summaries, chatbots, translation, content writing |

---

## 3. Common NLP Tasks

| Task | What it does | Example |
|---|---|---|
| **Tokenization** | Split text into words or pieces | "I love NLP" → ["I", "love", "NLP"] |
| **Part-of-speech (POS) tagging** | Label words as noun, verb, etc. | "runs" → verb |
| **Named Entity Recognition (NER)** | Find people, places, organizations, dates | "Apple opened a store in Delhi" → Apple (ORG), Delhi (LOC) |
| **Sentiment analysis** | Detect positive, negative or neutral tone | Product reviews |
| **Text classification** | Assign a category | Spam vs not spam, topic labeling |
| **Intent detection and slot filling** | Understand what a user wants | "Book a flight to Goa tomorrow" |
| **Machine translation** | Translate between languages | English → Hindi |
| **Summarization** | Shorten while keeping the key points | News, meeting notes |
| **Question answering** | Answer questions from text or knowledge | Search assistants |
| **Text generation** | Write new text | Chatbots, drafts, code |
| **Speech recognition (ASR)** | Speech → text | Voice assistants |
| **Text-to-speech (TTS)** | Text → speech | Screen readers |
| **Information extraction** | Pull structured data from text | Invoices, contracts |
| **Topic modeling** | Discover themes in documents | LDA |
| **Coreference resolution** | Link pronouns to entities | "Riya said she was late" |
| **Semantic search** | Find results by meaning, not just keywords | Document retrieval |

---

## 4. The Classic NLP Pipeline

```
Raw text → Cleaning → Tokenization → Normalization → Feature extraction → Model → Output
```

### 4.1 Text Preprocessing
- **Lowercasing**
- **Removing noise:** HTML tags, punctuation, extra spaces, emojis (when not needed)
- **Tokenization:** words, subwords or characters
- **Stop-word removal:** drop very common words ("the", "is", "and"); not always helpful
- **Stemming:** crude chopping of word endings ("running" → "run", "studies" → "studi")
- **Lemmatization:** converts to the proper base form ("better" → "good", "was" → "be")
- **Handling negations, spelling errors, abbreviations**

### 4.2 Turning Text into Numbers (Feature Representation)
Models need numbers, not words.

| Method | Idea | Pros / Cons |
|---|---|---|
| **Bag of Words (BoW)** | Count each word in a document | Simple; ignores word order and meaning |
| **TF-IDF** | Weight words by frequency in the document and rarity across documents | Better than BoW; still no semantics |
| **N-grams** | Sequences of n words ("not good") | Captures a little context; grows large |
| **Word embeddings (Word2Vec, GloVe, FastText)** | Dense vectors where similar words are close together | Captures meaning; one vector per word, so no context |
| **Contextual embeddings (BERT, GPT, etc.)** | Vector depends on the surrounding sentence | "bank" (river) vs "bank" (money) get different vectors |

**Famous embedding idea:** king − man + woman ≈ queen.

---

## 5. Evolution of NLP

1. **Rule-based (1950s-80s):** hand-written grammar rules and dictionaries.
2. **Statistical (1990s-2000s):** probabilities, n-gram models, Naive Bayes, HMMs, CRFs, SVMs.
3. **Neural (2010s):** word embeddings, RNNs, LSTMs, GRUs, seq2seq with attention.
4. **Transformers (2017 onward):** "Attention Is All You Need" introduced the Transformer; enabled BERT, GPT, T5 and modern LLMs.
5. **LLM era (2020s):** very large pretrained models, prompting, fine-tuning, RAG and agents.

---

## 6. Key Deep Learning Models

### 6.1 RNN, LSTM, GRU
- Process text word by word, keeping a hidden "memory".
- LSTM/GRU handle longer dependencies better than a plain RNN.
- Limitations: slow (sequential), still struggle with very long text.

### 6.2 Attention
Lets the model focus on the **most relevant words** when producing each output, instead of compressing everything into a single vector.

### 6.3 Transformer
- Built on **self-attention**: every word looks at every other word in parallel.
- Parallelizable, so it scales to huge data and models.
- Components: embeddings, positional encoding, multi-head attention, feed-forward layers.

### 6.4 Transformer Families

| Type | Examples | Best for |
|---|---|---|
| **Encoder-only** | BERT, RoBERTa, DistilBERT | Understanding: classification, NER, search embeddings |
| **Decoder-only** | GPT family, Llama, Claude, Gemini, Mistral | Generation, chat, reasoning |
| **Encoder-decoder** | T5, BART | Translation, summarization |

### 6.5 Large Language Models (LLMs)
- Trained on massive text to **predict the next token**.
- Gain general abilities: writing, coding, reasoning, translation, Q&A.
- Adapted by **prompting, fine-tuning, RLHF/preference tuning, RAG and tool use**.

---

## 7. Important Concepts

- **Token:** a unit of text the model sees (word, subword, character). Common tokenizers: BPE, WordPiece, SentencePiece.
- **Vocabulary:** the set of tokens a model knows.
- **Context window:** how many tokens the model can consider at once.
- **Pretraining vs fine-tuning:** learn general language first, then specialize on a task.
- **Transfer learning:** reuse a pretrained model for new tasks with little data.
- **Embedding:** a numeric vector capturing meaning.
- **Cosine similarity:** measure of how close two embeddings are.
- **Perplexity:** how well a language model predicts text (lower is better).
- **Hallucination:** fluent but false generated content.
- **Prompt engineering:** crafting inputs to get better outputs.
- **RAG (Retrieval-Augmented Generation):** fetch relevant documents and feed them to the model for grounded answers.
- **Zero-shot / few-shot:** performing a task with no or few examples in the prompt.

---

## 8. Evaluation Metrics

| Task | Metrics |
|---|---|
| Classification / sentiment / NER | Accuracy, Precision, Recall, F1 |
| Machine translation | BLEU, METEOR, COMET, human evaluation |
| Summarization | ROUGE, BERTScore, human evaluation |
| Language modeling | Perplexity |
| Question answering | Exact Match, F1 |
| Retrieval / search | Precision@k, Recall@k, MRR, nDCG |
| Generation quality | Human review, LLM-as-judge, task-specific evals |

---

## 9. Example: Sentiment Analysis in Python

### Classic approach (TF-IDF + Logistic Regression)

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline

texts = ["I love this phone", "Terrible battery life", "Absolutely fantastic", "Worst purchase ever"]
labels = [1, 0, 1, 0]

model = make_pipeline(TfidfVectorizer(), LogisticRegression())
model.fit(texts, labels)

print(model.predict(["The camera is amazing"]))   # → [1] (positive)
```

### Modern approach (pretrained transformer)

```python
from transformers import pipeline

classifier = pipeline("sentiment-analysis")
print(classifier("The delivery was late but the product is great"))
```

### Named Entity Recognition with spaCy

```python
import spacy

nlp = spacy.load("en_core_web_sm")
doc = nlp("Google opened a new office in Bengaluru in 2024.")

for ent in doc.ents:
    print(ent.text, ent.label_)
# Google ORG / Bengaluru GPE / 2024 DATE
```

---

## 10. Popular Libraries and Tools

| Category | Tools |
|---|---|
| Classic NLP | NLTK, spaCy, TextBlob, Gensim |
| Transformers and models | Hugging Face Transformers, Sentence-Transformers |
| Deep learning | PyTorch, TensorFlow, JAX |
| LLM apps | LangChain, LlamaIndex, provider APIs |
| Vector search | FAISS, Chroma, Pinecone, pgvector, Elasticsearch/OpenSearch |
| Speech | Whisper, wav2vec, Kaldi |
| Annotation | Label Studio, Prodigy |
| Experiment tracking | MLflow, Weights & Biases |

---

## 11. Real-World Applications

| Domain | Use |
|---|---|
| **Customer support** | Chatbots, ticket routing, sentiment monitoring |
| **Search and recommendations** | Semantic search, query understanding |
| **Healthcare** | Clinical note extraction, medical coding, summarization |
| **Finance** | Earnings call analysis, fraud and compliance monitoring, KYC document parsing |
| **Legal** | Contract review, clause extraction, e-discovery |
| **E-commerce** | Review analysis, product categorization, Q&A |
| **HR** | Resume parsing, candidate matching |
| **Media** | Summarization, content moderation, translation |
| **Voice assistants** | Speech recognition + intent understanding |
| **Software** | Code completion, documentation search |
| **Education** | Tutoring, auto-grading, language learning |

---

## 12. Challenges in NLP

- **Ambiguity** and context dependence
- **Sarcasm, humor and cultural nuance**
- **Low-resource languages** with little data (many Indian languages are still under-served)
- **Code-mixing** (for example Hinglish: "kal meeting hai, don't forget")
- **Bias and fairness** inherited from training data
- **Hallucinations** in generative models
- **Privacy** of sensitive text
- **Domain shift** (a model trained on news may fail on medical text)
- **Evaluation difficulty** for open-ended text
- **Cost and latency** of large models
- **Adversarial inputs** and prompt injection

---

## 13. Best Practices

1. Start with a **simple baseline** (TF-IDF + logistic regression) before going big.
2. Look at the **data**: label quality matters more than model size.
3. Choose preprocessing to fit the task (don't blindly remove stop words or punctuation; "not good" needs "not").
4. Use **pretrained models** and fine-tune only if needed.
5. Use **RAG** when answers must come from your own documents.
6. Evaluate with **task-appropriate metrics** plus human review.
7. Watch for **data leakage** and class imbalance.
8. Test on **real, messy inputs** (typos, slang, mixed languages).
9. Check for **bias** and **safety** issues.
10. Monitor in production and retrain when language or data drifts.

---

## 14. Common Pitfalls

- Over-cleaning text and destroying useful signal
- Treating accuracy as enough on imbalanced classes
- Ignoring multilingual and code-mixed input
- Trusting generated text without verification
- Fine-tuning when better prompting or RAG would do
- Exceeding the context window silently
- Not versioning data, prompts and models

---

## 15. How It Connects to Your Other Notes

- **Traditional ML:** classic NLP uses ML models (Naive Bayes, SVM, logistic regression) on TF-IDF features.
- **Agentic AI:** agents are LLM-based, so NLP is the foundation; agents add tools, memory and planning on top.
- **Kafka:** streams of text events (tickets, chats, social posts) can flow through Kafka into NLP models for real-time sentiment, routing or moderation.
- **CI/CD / MLOps:** NLP models and prompts need automated testing, versioning, deployment and monitoring.

---

## 16. Quick Comparison: Which Approach When?

| Situation | Suggested approach |
|---|---|
| Small labeled dataset, simple classification | TF-IDF + logistic regression / SVM |
| Need better accuracy on text classification or NER | Fine-tune BERT-style model |
| Answers must come from your documents | RAG with embeddings + LLM |
| Open-ended generation, chat, summarization | LLM with good prompting |
| Search by meaning | Sentence embeddings + vector database |
| Strict latency and cost limits | Smaller distilled model |
| Sensitive data, on-premises | Self-hosted open-weight model |

---

## 17. One-Paragraph Summary

NLP is the branch of AI that lets machines work with human language. Text is cleaned and tokenized, converted into numbers (from simple word counts to rich contextual embeddings), and fed to models that classify, extract, translate, summarize, search or generate text. The field moved from rules to statistics to neural networks, and Transformers, which use attention to understand context, now power today's large language models. Good NLP work combines the right model, quality data, suitable metrics and attention to bias, safety and real-world messiness.

---

## 18. Revision Questions

1. What is the difference between NLU and NLG?
2. Why is human language hard for computers?
3. Compare stemming and lemmatization.
4. How do Bag of Words, TF-IDF and word embeddings differ?
5. Why do contextual embeddings (BERT) beat Word2Vec for ambiguous words?
6. What is the attention mechanism and why did it matter?
7. Compare encoder-only, decoder-only and encoder-decoder Transformers with examples.
8. What is a token and what is a context window?
9. Which metrics would you use for NER, translation and summarization?
10. What is RAG and when would you choose it over fine-tuning?
11. Name three challenges specific to Indian-language NLP.
12. Build a plan: how would you classify customer support tickets by urgency?
