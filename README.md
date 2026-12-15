# Emanuel Vitor | Software Developer

**Back-end and Applied AI · Python · FastAPI · Java · Spring Boot · LLMs · RAG**

Seeking an internship in back-end development or AI engineering, in Recife or remotely.

---

## About Me

I build REST APIs and LLM-powered applications, and I measure whether they actually work.

In **[hanoi-eval](https://github.com/evfernandes-dev/hanoi-eval)**, a reproducible lab with `qwen2.5:3b` (via Ollama), the model solved 9 out of 10 episodes with a procedural prompt (v6) in a pilot, while with RAG (retrieval-augmented generation) over a corpus of rules it solved 0 out of 30 episodes (v7). Every move is validated in code, and the model never evaluates itself.

In **[estoque-ia](https://github.com/evfernandes-dev/estoque-ia)**, an agent with tool calling (the model chooses which function to call) that queries a pharmacy's inventory (fictional data), I measured the LLM working alone (6 out of 12) and with deterministic routing (12 out of 12) on a fixed set of 12 questions, to separate what comes from the model from what comes from the engineering.

On the Java back end, I have built REST APIs with Spring Boot, MySQL, Spring Security, Docker, and automated tests.

At a public pharmacy in Recife, I built a Python desktop app to plan medication dispensing ([calculadora-valproato](https://github.com/evfernandes-dev/calculadora-valproato)). That is where I learned to write software for a real operational need.

---

## AI Engineering

I build AI systems around small local models and measure their behavior instead of trusting it. My projects share one design principle: **the code owns the truth, and the model only proposes.** The application holds the state, validates every move or tool call, runs parameterized queries, and records results so experiments can be reproduced. I never ask the model to grade itself.

### Top 3 AI Projects

#### 1. [hanoi-eval](https://github.com/evfernandes-dev/hanoi-eval) — LLM evaluation and retrieval architectures

- Reproducible lab that tests whether small local models (`qwen2.5:3b` and `qwen2.5:7b`, via Ollama) can solve the Tower of Hanoi with and without RAG.
- Implements four composable retrieval architectures over one synthetic corpus: hybrid (dense + BM25), multi-query (four rewrites fused with reciprocal rank fusion, RRF), hierarchical (parent-child routing) and corrective RAG (CRAG with deterministic verification).
- Retrieval finding: the dense embedding model (`nomic-embed-text`) ranked the exact state document 0/7, while BM25 with atomic pins-with-contents tokens (for example, `a=[3,2]`) reached 7/7; the hybrid reached 7/7 and 15/15 top-1 on the optimal paths for 3 and 4 disks.
- Model finding: even when the correct rule was retrieved (252/252 top-1), the 3B model solved 0/30 episodes under the v7 prompt; a procedural v6 prompt solved 9/10 episodes in a pilot. The negative result is documented with pre-registration, controls, ITT analysis, Wilson confidence intervals and McNemar's test.
- 210 tests, a deterministic move validator, fixed seeds and no LangChain or vector database.

#### 2. [estoque-ia](https://github.com/evfernandes-dev/estoque-ia) — local agent with tool calling and grounding

- Local agent that answers questions about a fictional pharmacy's inventory using Ollama (`qwen2.5:7b`), SQLite and RAG.
- The model never writes SQL: it chooses a tool, the code validates the arguments, and queries run with parameters against a read-only database.
- RAG without a vector database: `nomic-embed-text` embeddings and cosine similarity in pure Python over three internal procedure documents, with a similarity threshold and an explicit response when no relevant context is found.
- Grounding checks compare drug names and dates with the tool output and the question; truncated or incomplete answers are flagged.
- A labeled evaluation suite checks the expected tool, required facts and refusal cases; the pytest suite uses a fake Ollama, so the contract is tested without calling the real model.

#### 3. [cube-eval](https://github.com/evfernandes-dev/cube-eval) — RAG ablation on the 2×2 cube

- Controlled experiment in which the same local `qwen2.5:3b` plays the same 20 positions with and without retrieved examples at three temperatures.
- Measures solve rate, repeated states and invalid answers, while Python validates every move, applies it and keeps score.
- Resumable benchmark writes one JSONL line per finished game; the offline unittest suite uses simulated replies only in tests; standard library only.

**Other AI work:** [professor-java-voz](https://github.com/evfernandes-dev/professor-java-voz) (voice tutor with faster-whisper, Ollama and pyttsx3), [space-wars](https://github.com/evfernandes-dev/space-wars) (Java shooter with enemies driven by `llama3.2:1b`), [xadrez-java](https://github.com/evfernandes-dev/xadrez-java) (chess with an optional Ollama opponent) and [f1-neural-predictor](https://github.com/evfernandes-dev/f1-neural-predictor) (win probabilities with scikit-learn).

---

## Stack

- **Back-end:** Python, FastAPI, Java, Spring Boot, Spring Data JPA, Spring Security, REST APIs
- **AI and LLMs:** Ollama (local models), RAG (hybrid, multi-query, hierarchical, corrective), tool calling, grounding checks, evaluation (pre-registration, ITT, Wilson confidence intervals, McNemar's test)
- **Other AI tools:** `nomic-embed-text`, faster-whisper, scikit-learn
- **Data:** MySQL, SQLite
- **Quality and infrastructure:** Git, Docker, GitHub Actions (CI), pytest, JUnit 5, Mockito

---

## Education

- Systems Analysis and Development, Estácio (2026 to 2029)

---

## Contact

- **Email:** [emanuelvitorfn7@gmail.com](mailto:emanuelvitorfn7@gmail.com)
- **LinkedIn:** [Emanuel Vitor Fernandes](https://www.linkedin.com/in/emanuel-vitor-fernandes-6a3796421/)
- **Portfolio:** [evfernandes-dev.vercel.app](https://evfernandes-dev.vercel.app/)
- **Location:** Recife, Brazil
- **Languages:** Portuguese (native) · English (B1)
