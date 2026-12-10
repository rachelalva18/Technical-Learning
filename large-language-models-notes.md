# Large Language Models (LLMs): Study Notes

## 1. What Is an LLM?

A **Large Language Model (LLM)** is a neural network, almost always based on the **Transformer** architecture, trained on huge amounts of text (and increasingly images, audio, code and video) to **predict the next token**. From that simple objective, it picks up grammar, facts, reasoning patterns, coding ability and more.

- **Large** = billions (sometimes trillions) of parameters, trained on massive datasets
- **Language** = works with human language and code
- **Model** = a learned mathematical function that maps input tokens to output probabilities

**Examples of model families:** GPT (OpenAI), Claude (Anthropic), Gemini (Google), Llama (Meta), Mistral, Qwen, DeepSeek, Gemma, Command (Cohere).

**Core idea:**

```
"The capital of France is"  →  model predicts next token  →  "Paris"
```

By repeating this one token at a time, it writes full answers, code, summaries and more.

---

## 2. Where LLMs Fit (Ties to Your Other Notes)

```
AI
 └── Machine Learning (Traditional ML)
       └── Deep Learning
             └── NLP models (Transformers)
                   └── Large Language Models
                         └── Agentic AI systems (LLM + tools + memory + planning)
```

- **NLP notes:** LLMs are the modern evolution of language models.
- **Agentic AI notes:** an LLM is the "brain" of an agent.
- **Traditional ML notes:** LLMs are trained with the same core ideas (loss, gradients, overfitting) at massive scale.

---

## 3. How LLMs Work

### 3.1 Tokens
Text is split into **tokens** (words, subwords or characters). Each token is mapped to a number ID.

"Unbelievable" → `["Un", "believ", "able"]`

- Tokenizers: BPE, WordPiece, SentencePiece
- Roughly: **1 token ≈ 4 characters ≈ 0.75 English words** (varies by language; non-English text often uses more tokens)
- Cost, speed and limits are measured in tokens

### 3.2 Embeddings
Each token ID becomes a **vector** (list of numbers) that captures meaning. Similar meanings land near each other in this space.

### 3.3 Transformer Architecture
- **Self-attention:** each token looks at all other tokens to decide what is relevant ("it" in "The animal didn't cross the road because it was tired" attends to "animal").
- **Multi-head attention:** several attention patterns in parallel.
- **Feed-forward layers:** transform each token's representation.
- **Positional encoding:** tells the model the order of tokens.
- **Residual connections and layer normalization:** keep training stable.
- **Stacked layers:** dozens to 100+ layers.

Most modern chat LLMs are **decoder-only** Transformers that generate text left to right.

### 3.4 Generation (Inference)
1. Convert the prompt to tokens.
2. Run through the model to get a **probability distribution** over the next token.
3. **Pick a token** (sampling).
4. Append it and repeat until a stop token or length limit.

### 3.5 Sampling Controls
| Setting | Effect |
|---|---|
| **Temperature** | Low (0-0.3) = focused, deterministic; high (0.8+) = more creative, varied |
| **Top-k** | Sample only from the k most likely tokens |
| **Top-p (nucleus)** | Sample from the smallest set of tokens whose probabilities sum to p |
| **Max tokens** | Limit on output length |
| **Stop sequences** | Strings that end generation |

### 3.6 Context Window
The maximum number of tokens (prompt + output) the model can consider at once. Longer context allows bigger documents but costs more and can dilute attention ("lost in the middle" effects).

### 3.7 KV Cache
During generation, the model caches intermediate attention results to avoid recomputing earlier tokens. This speeds up inference and is why long contexts use lots of memory.

---

## 4. How LLMs Are Trained

### Stage 1: Pretraining
- Train on trillions of tokens from the web, books, code, papers and other sources.
- Objective: **next-token prediction** (self-supervised, no human labels needed).
- Requires huge compute (thousands of GPUs/TPUs for weeks or months).
- Result: a **base model** with broad knowledge, but not necessarily helpful or safe in conversation.

### Stage 2: Supervised Fine-Tuning (SFT) / Instruction Tuning
- Train on curated examples of instructions and good responses.
- Teaches the model to follow instructions and chat in a useful format.

### Stage 3: Alignment / Preference Tuning
Make the model helpful, honest and harmless.
- **RLHF** (Reinforcement Learning from Human Feedback): humans rank outputs; a reward model guides optimization.
- **DPO** and similar methods: learn directly from preference pairs.
- **Constitutional / AI-feedback approaches:** use written principles and AI-generated feedback.
- **Reinforcement learning on verifiable tasks** (math, code) to improve reasoning.

### Stage 4: Safety Training and Evaluation
- Red-teaming, refusal behavior, jailbreak resistance, bias and toxicity testing.

### Scaling Laws
Performance tends to improve predictably with more **parameters, data and compute**, though data quality, architecture and training method matter just as much.

---

## 5. Key Capabilities

- Writing, editing, rewriting, translation, summarization
- Question answering and explanation
- Code generation, debugging and review
- Reasoning, math and planning (stronger in "reasoning" models)
- Information extraction and classification
- Brainstorming and tutoring
- Tool use and function calling
- **Multimodal** input/output (images, audio, documents, video in many models)
- Long-document analysis

### Emergent and Advanced Abilities
- **In-context learning:** learn a task from examples in the prompt, no retraining
- **Zero-shot / few-shot** performance
- **Chain-of-thought reasoning:** step-by-step thinking improves accuracy
- **Reasoning models:** models trained to spend extra "thinking" tokens before answering

---

## 6. Limitations and Failure Modes

| Limitation | Description | Mitigation |
|---|---|---|
| **Hallucination** | Fluent but false statements, invented citations | RAG, citations, verification, lower temperature |
| **Knowledge cutoff** | Doesn't know events after training | Web search, retrieval, tools |
| **Context limits** | Can't handle unlimited text | Chunking, summarization, retrieval |
| **Inconsistency** | Different answers to similar prompts | Clear prompts, structured output, evals |
| **Reasoning errors** | Struggles with some math, logic, long multi-step tasks | Reasoning models, tools (calculator, code), verification |
| **Bias** | Reflects biases in training data | Evaluation, guardrails, diverse testing |
| **Prompt injection** | Malicious text overrides instructions | Treat external content as untrusted, least privilege |
| **Privacy and data leakage** | Sensitive data in prompts or memorized training data | Data controls, redaction, enterprise agreements |
| **Cost and latency** | Large models are expensive and slower | Smaller models, caching, batching, routing |
| **Lack of true grounding** | Predicts text, doesn't "know" truth | Ground in trusted sources |
| **Non-determinism** | Sampling makes outputs vary | Temperature 0, seeds where supported, validation |

---

## 7. Using LLMs: Techniques (From Simple to Advanced)

### 7.1 Prompt Engineering
Craft instructions to get better outputs.
- Be **clear and specific** about task, audience, format and length
- Provide **context** and **examples** (few-shot)
- Specify **output format** (JSON, table, bullet list)
- Ask for **step-by-step reasoning** when helpful
- Give the model a **role** and constraints
- Break complex tasks into steps
- Iterate and test prompts like code

### 7.2 Structured Outputs and Function Calling
- Ask for JSON that matches a schema, validate it in code.
- **Tool/function calling:** the model returns a structured request to call an API; your code executes it and returns the result.

### 7.3 RAG (Retrieval-Augmented Generation)
Give the model relevant documents at query time.

```
Question → Embed → Search vector DB → Retrieve top chunks → Add to prompt → LLM answers (with sources)
```

- Grounds answers in your own, current data
- Reduces hallucinations and avoids retraining
- Key choices: chunking, embedding model, retrieval method (semantic + keyword hybrid), reranking, citations

### 7.4 Fine-Tuning
Further train a model on your data.
- **Full fine-tuning:** update all weights (expensive).
- **Parameter-efficient (LoRA, QLoRA, adapters):** train small add-on weights (cheap).
- Best for: consistent style/format, domain terminology, specialized tasks.
- **Not ideal** for adding fast-changing facts (use RAG).

### 7.5 Agents and Tool Use
LLM + tools + memory + planning loop (see your Agentic AI notes).

### 7.6 Distillation and Quantization (Making Models Smaller/Faster)
- **Distillation:** train a smaller "student" to mimic a larger "teacher".
- **Quantization:** store weights in lower precision (e.g. 8-bit, 4-bit) to cut memory and speed up inference.
- **Pruning, speculative decoding, batching** for further efficiency.

### 7.7 Choosing the Technique

| Need | Start with |
|---|---|
| Better answers on a task | Prompt engineering, examples |
| Answers from your documents | RAG |
| Fresh, changing information | RAG or web search tools |
| Consistent tone, format, or domain behavior | Fine-tuning (after prompting/RAG) |
| Take actions in systems | Tools / agents |
| Lower cost and latency | Smaller model, caching, distillation, quantization |

---

## 8. Example: Calling an LLM API (Generic Python Pattern)

```python
# pip install anthropic   (the pattern is similar for other providers)
import anthropic

client = anthropic.Anthropic()   # reads API key from environment variable

response = client.messages.create(
    model="your-chosen-model",
    max_tokens=500,
    temperature=0.2,
    system="You are a concise technical assistant.",
    messages=[
        {"role": "user", "content": "Explain RAG in three sentences."}
    ],
)

print(response.content[0].text)
```

### Simple RAG Sketch

```python
def answer(question, vector_db, llm):
    chunks = vector_db.search(question, top_k=4)          # retrieve
    context = "\n\n".join(c.text for c in chunks)
    prompt = f"""Answer using only the context below.
If the answer is not in the context, say you don't know.

Context:
{context}

Question: {question}"""
    return llm(prompt)                                     # generate
```

---

## 9. Evaluating LLMs

| Method | What it measures |
|---|---|
| **Benchmarks** (MMLU, GSM8K, HumanEval, etc.) | General knowledge, math, coding; useful for comparing models, not a guarantee for your task |
| **Task-specific eval sets** | Your real use cases (most important) |
| **Human evaluation** | Quality, helpfulness, tone |
| **LLM-as-judge** | Scalable grading of outputs against criteria (validate against humans) |
| **RAG metrics** | Retrieval relevance, faithfulness to sources, answer correctness |
| **Safety evals / red-teaming** | Harmful outputs, jailbreaks, bias |
| **Operational metrics** | Latency, cost per request, throughput, failure rate |

**Tip:** build your own eval set early, run it on every change to prompts, models or retrieval.

---

## 10. Real-World Applications

| Area | Examples |
|---|---|
| **Customer support** | Chatbots, ticket summarization and routing, suggested replies |
| **Software engineering** | Code completion, review, test generation, documentation, bug triage |
| **Enterprise search / knowledge** | Q&A over internal documents with RAG |
| **Data and analytics** | Natural-language-to-SQL, report generation, insight summaries |
| **Content and marketing** | Drafts, translation, personalization |
| **Legal and compliance** | Contract analysis, clause extraction, policy Q&A |
| **Healthcare admin** | Clinical note summarization, coding assistance |
| **Education** | Tutoring, practice questions, feedback |
| **Operations** | Log and incident summarization, runbook assistants (ties to your CRM/bug/log notes) |
| **Agents** | Multi-step automation across tools and systems |

---

## 11. Open vs Closed Models

| Aspect | Closed / API models | Open-weight models |
|---|---|---|
| Access | Through provider API | Download and run yourself |
| Examples | GPT, Claude, Gemini | Llama, Mistral, Qwen, DeepSeek, Gemma |
| Pros | Top capability, easy to use, managed infrastructure | Control, privacy, customization, no per-call fees |
| Cons | Ongoing cost, data leaves your environment (check terms), less control | You manage infrastructure, tuning, safety and updates |
| Best for | Fast start, cutting-edge quality | Data sensitivity, cost control at scale, custom needs |

**Serving tools for self-hosting:** vLLM, llama.cpp, Ollama, TGI, TensorRT-LLM.

---

## 12. LLMOps (Ties to CI/CD and MLOps)

Operating LLM apps in production:
- **Version** prompts, models, retrieval settings and eval sets
- **Test** with automated evals in CI/CD before release
- **Observability:** trace requests, log prompts and responses (with privacy controls), monitor quality, cost and latency
- **Guardrails:** input/output filters, PII redaction, policy checks
- **Caching and routing:** cheap model for easy tasks, strong model for hard ones
- **Rate limits, retries, fallbacks** across providers or models
- **Feedback loops:** capture user ratings and failures to improve prompts, data and models
- **Governance:** access control, audit logs, compliance

---

## 13. Safety, Ethics and Responsible Use

- **Accuracy:** verify important outputs; don't treat LLM text as authoritative.
- **Privacy:** don't send sensitive data to tools without approved agreements and controls.
- **Bias and fairness:** test across groups and languages (including Indian languages and code-mixed text).
- **Security:** defend against prompt injection, data exfiltration and over-permissioned tools.
- **Transparency:** tell users when they interact with AI.
- **Copyright and licensing:** understand data and output rights.
- **Human oversight:** keep humans in the loop for high-stakes decisions.
- **Environmental cost:** large training and inference use significant energy; right-size models.

---

## 14. Best Practices

1. Start with the **simplest approach** (prompting) before RAG, fine-tuning or agents.
2. Write **clear prompts** with examples and an output format.
3. Use **RAG** for private or fresh knowledge; ask for citations.
4. Build an **eval set** from real tasks and track results over time.
5. **Validate outputs** (schemas, tests, fact checks) before acting on them.
6. Keep **temperature low** for factual or structured tasks.
7. Manage **context carefully**: include what matters, trim the rest.
8. Pick a **model size** that fits the task, balancing quality, cost and latency.
9. Protect **data and secrets**; treat external text as untrusted.
10. Add **human review** for high-impact outputs.
11. Monitor in production and **iterate**.

---

## 15. Common Pitfalls

- Trusting confident answers without checking
- Using fine-tuning when RAG or better prompts would work
- No eval set, so changes are judged by gut feeling
- Stuffing too much irrelevant text into the context
- Ignoring token costs at scale
- Forgetting the knowledge cutoff
- Prompt injection through documents, emails and web pages
- Assuming benchmark scores equal performance on your task
- Over-engineering with frameworks when plain API calls suffice

---

## 16. Glossary

| Term | Meaning |
|---|---|
| **Token** | Basic text unit the model processes |
| **Parameter / weight** | Learned number inside the model |
| **Context window** | Max tokens the model can consider at once |
| **Inference** | Running the model to produce output |
| **Prompt** | The input instructions and context |
| **System prompt** | Instructions that set behavior and role |
| **Embedding** | Vector representing meaning |
| **Vector database** | Store for embeddings, enabling similarity search |
| **RAG** | Retrieval-Augmented Generation |
| **Fine-tuning** | Further training on specific data |
| **LoRA** | Efficient fine-tuning using small added weights |
| **RLHF** | Reinforcement learning from human feedback |
| **Hallucination** | Plausible but incorrect output |
| **Temperature** | Randomness control in sampling |
| **Chain-of-thought** | Step-by-step reasoning in the output |
| **Multimodal** | Handles multiple input types (text, image, audio) |
| **MoE (Mixture of Experts)** | Architecture activating only some sub-networks per token for efficiency |
| **Quantization** | Reducing numeric precision to shrink and speed up models |
| **Guardrails** | Rules and filters limiting model behavior |
| **Agent** | LLM that plans and uses tools in a loop |

---

## 17. One-Paragraph Summary

Large Language Models are Transformer-based neural networks trained on vast amounts of text to predict the next token, and that single objective, scaled up and refined with instruction tuning and human or AI feedback, produces systems that can write, reason, code, translate and converse. They work by turning text into tokens and embeddings, using attention to understand context, and generating output one token at a time. They are powerful but fallible: they can hallucinate, have knowledge cutoffs and are vulnerable to prompt injection, so practical systems combine good prompts, retrieval (RAG), tools, evaluation, guardrails and human oversight.

---

## 18. Revision Questions

1. What is an LLM and what is its core training objective?
2. What is a token and why does tokenization matter for cost and limits?
3. Explain self-attention in simple terms.
4. Describe the stages of training: pretraining, instruction tuning and alignment.
5. What do temperature, top-k and top-p control?
6. What is the context window and what happens when it is exceeded?
7. Why do LLMs hallucinate and how can you reduce it?
8. Compare prompting, RAG and fine-tuning: when would you use each?
9. Describe the steps of a RAG pipeline.
10. What is function/tool calling?
11. How would you evaluate an LLM application before deploying it?
12. Compare open-weight and closed API models.
13. What is prompt injection and how do you defend against it?
14. What is LLMOps and how does it relate to CI/CD?
15. How does an LLM differ from an agent?
