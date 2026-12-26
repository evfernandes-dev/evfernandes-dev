# Emanuel Vitor | Software Developer

**Back-end and Applied AI** · Python · FastAPI · Java · Spring Boot · LLMs · RAG · Agents
Seeking an internship in back-end development or AI engineering, in Recife or remotely.

📧 emanuelvitorfn7@gmail.com · [LinkedIn](https://www.linkedin.com/in/emanuel-vitor-fernandes-6a3796421/) · [Portfolio](https://evfernandes-dev.vercel.app/)

I build REST APIs and LLM-powered apps, and I measure whether they work.
My rule: **the code owns the truth, the model only proposes.**

## AI projects

- **[estoque-ia](https://github.com/evfernandes-dev/estoque-ia)**: local agent with tool calling over a pharmacy stock. The model never writes SQL: the code validates every tool call, the database opens read-only, and drug names and dates in the answer are checked against the tool output. One without backing gets a warning, the answer is not blocked. 166 tests.
- **[hanoi-eval](https://github.com/evfernandes-dev/hanoi-eval)**: eval lab for small local LLMs. With the same prompt (v7) the model solved 0/30 with RAG and 0/30 without it. A different, procedural prompt (v6, no RAG) solved **9/10** in a 10-game pilot. What changed the result was the prompt, not RAG. 210 tests.
- **[cube-eval](https://github.com/evfernandes-dev/cube-eval)**: RAG lab on a 2×2 cube with Qwen2.5 3B. It solved 0/60 with examples and 11/60 without, but that gap does not measure RAG: without examples the model almost always repeated `R'`, and at T=0 it tied with a policy that only plays `R'`. The app also compares two hybrid RAG strategies side by side. 245 tests.
- **[assistente-financeiro](https://github.com/evfernandes-dev/assistente-financeiro)**: AI Telegram bot that records expenses and income from text or voice and generates monthly reports.
- **[rastro-zero-ai](https://github.com/evfernandes-dev/rastro-zero-ai)**: arcade pilot trained with the cross-entropy method (policy optimization, not an LLM). On 100 unseen seeds it averaged 130,677 points against 129,868 for a hand-tuned pilot. The 95% interval of that gap includes zero, so I do not claim it is better.

## Back-end and real use

- **[digital-banking-api](https://github.com/evfernandes-dev/digital-banking-api)**: bank account REST API with Java 25, Spring Boot 4 and MySQL. Every balance change goes to an append-only ledger, and transfers lock both accounts in a fixed order so crossed transfers do not deadlock. Tested against a real MySQL with Testcontainers. Study project, no authentication.
- **[calculadora-valproato](https://github.com/evfernandes-dev/calculadora-valproato)**: desktop app used daily by **4 people** at the public pharmacy where I work in Recife. Cut valproate dispensing planning from **20 to 5 minutes** (CustomTkinter + MySQL).
- **[helpdesk-pro](https://github.com/evfernandes-dev/helpdesk-pro)**: help desk REST API with Spring Boot, Spring Security, MySQL and Docker.

## Stack

**AI:** Ollama, local LLMs (Qwen), RAG, tool calling, agents, LLM evaluation
**Back end:** Python, FastAPI, Java, Spring Boot, JPA, Spring Security
**Data:** MySQL, SQLite
**Quality:** Git, Docker, GitHub Actions, pytest, JUnit 5, Mockito

AI courses: Databricks, IBM · Systems Analysis and Development, Estácio (2026–2029) · Portuguese (native), English (B1) · Recife, Brazil
