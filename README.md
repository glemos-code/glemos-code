<details>
<summary><b>🇧🇷 Versão em português</b> (clique para abrir)</summary>

### Olá, eu sou o Guilherme 👋

Engenheiro de software com **5+ anos de back-end em Java** (Spring Boot, Kafka, RabbitMQ, APIs e integrações), cursando pós-graduação em **Engenharia de Software em IA Aplicada** (conclusão prevista em jul/2027). Hoje construo **aplicações com LLM**: RAG, agentes com LangGraph, servidores MCP e times de agentes com Claude Code, sempre com testes e cuidado com segurança.

**Stack:** Java · Spring Boot · Python · FastAPI · TypeScript · Node.js · PostgreSQL/pgvector · Neo4j · LangGraph · MCP · Claude Code

#### Projetos em destaque

**🔎 [RAG Pet Shop](https://github.com/glemos-code/rag-petshop-demo) · chatbot que responde com base nos documentos da empresa**
- **Problema:** pequenos negócios respondem as mesmas perguntas o dia todo; chatbot genérico inventa resposta.
- **O que fiz:** API em Python/FastAPI com ingestão de `.md`/`.txt`/`.pdf`, embeddings locais, **busca híbrida** (significado + palavra-chave), citação de fonte, "não sei" quando falta informação, streaming e upload protegido.
- **Resultado:** 21 testes automatizados. A busca híbrida corrigiu um caso real de falha ("Aceita pix?" trazia o trecho errado). Riscos de segurança documentados em [SECURITY.md](https://github.com/glemos-code/rag-petshop-demo/blob/main/SECURITY.md).

**🧠 [Nexo](https://github.com/glemos-code/pos/tree/main/disciplina2/exercicio/projeto-integrador/nexo) · assistente interno de conhecimento para pequenas equipes**
- **Problema:** a informação do time fica espalhada em PDFs, wikis e dados, e cada dúvida depende de alguém responder.
- **O que fiz:** projeto integrador da pós, construído do zero em TypeScript com **LangGraph**: guardrails, autorização por cenário e isolamento por workspace, extração de preferências do usuário e consultas a um grafo **Neo4j** em que o modelo só sugere a consulta e o código valida que ela é somente leitura.
- **Resultado:** 6 entregas documentadas, guia de arquitetura e cálculo de métricas de avaliação.

**🔌 [Change Evidence MCP](https://github.com/glemos-code/pos/tree/main/disciplina3) · servidor MCP para auditoria de mudanças de software**
- **Problema:** as evidências de uma mudança (ticket, PR, pipeline, aprovações) ficam espalhadas, e quem audita perde tempo procurando.
- **O que fiz:** servidor **MCP** em TypeScript + Zod, somente leitura, que devolve os fatos e as **lacunas** de uma mudança. Regra central: ausência de registro nunca equivale a aprovação.
- **Resultado:** testes automatizados, inspeção com o MCP Inspector e uso no VS Code Copilot. Dados inteiramente fictícios.

**🎫 [Triagem de tickets com LLM](https://github.com/glemos-code/pos/tree/main/disciplina2/exercicio/modulo3/03-support-ticket-triage-template) · exercício da pós**
- **O que fiz:** a partir do enunciado do curso, implementei o fluxo em LangGraph (Fastify, *structured output* com Zod): o LLM classifica e extrai os dados, e o código decide a prioridade, garante idempotência e recusa instruções suspeitas.
- **Destaque:** testes do grafo com **LLM falso**, sem gastar créditos de API.

#### Como eu trabalho com IA
- **Teste antes de confiar:** casos de falha viram teste automatizado (no RAG, a busca híbrida nasceu de um teste que falhou).
- **Segurança desde o começo:** cada commit passa por revisão automática de segurança; os achados são corrigidos e documentados.
- **LLM sugere, o código decide:** regras de negócio, permissões e consultas a banco ficam em código determinístico.

📫 Aberto a projetos de **IA aplicada e back-end**: me chame pelo [LinkedIn](https://www.linkedin.com/in/guilhermelemossilva/).

</details>

### Hi, I'm Guilherme 👋

Software engineer with **5+ years of Java back-end experience** (Spring Boot, Kafka, RabbitMQ, APIs and integrations), currently pursuing a postgraduate specialization in **Applied AI Software Engineering** (expected Jul 2027). I build **LLM applications**: RAG, LangGraph agents, MCP servers and Claude Code agent teams, always with tests and security in mind.

**Stack:** Java · Spring Boot · Python · FastAPI · TypeScript · Node.js · PostgreSQL/pgvector · Neo4j · LangGraph · MCP · Claude Code

---

## Featured projects

### 🔎 [RAG Pet Shop](https://github.com/glemos-code/rag-petshop-demo): a chatbot that answers from the company's own documents
- **Problem:** small businesses answer the same questions all day, and a generic chatbot makes answers up.
- **What I built:** a Python/FastAPI API that ingests `.md`/`.txt`/`.pdf` files, uses local embeddings and **hybrid search** (semantic + keyword), cites its sources, says "I don't know" when the information is missing, streams answers and protects document upload.
- **Result:** 21 automated tests. Hybrid search fixed a real failure case: a short question about Pix payments returned the wrong passage. Security risks are documented in [SECURITY.md](https://github.com/glemos-code/rag-petshop-demo/blob/main/SECURITY.md).

### 🧠 [Nexo](https://github.com/glemos-code/pos/tree/main/disciplina2/exercicio/projeto-integrador/nexo): an internal knowledge assistant for small teams
- **Problem:** team knowledge is scattered across PDFs, wikis and data, and every question depends on someone answering it.
- **What I built:** my capstone project for the postgraduate program, built from scratch in TypeScript with **LangGraph**: guardrails, per-scenario authorization and workspace isolation, user preference extraction, and **Neo4j** graph queries where the model only suggests the query and the code validates that it is read-only.
- **Result:** 6 documented milestones, an architecture guide and evaluation metrics.

### 🔌 [Change Evidence MCP](https://github.com/glemos-code/pos/tree/main/disciplina3): an MCP server for auditing software changes
- **Problem:** the evidence of a change (ticket, PR, pipeline, approvals) lives in different tools, and auditors waste time hunting for it.
- **What I built:** a read-only **MCP** server in TypeScript + Zod that returns the facts and the **gaps** of a change. Core rule: a missing record never counts as an approval.
- **Result:** automated tests, inspection with the MCP Inspector and use from VS Code Copilot. All data is fictional.

### 🎫 [LLM ticket triage](https://github.com/glemos-code/pos/tree/main/disciplina2/exercicio/modulo3/03-support-ticket-triage-template): course exercise
- **What I built:** from the course brief, I implemented the LangGraph flow (Fastify, structured output with Zod): the LLM classifies and extracts the data, while the code decides priority, enforces idempotency and rejects suspicious instructions.
- **Highlight:** the graph is tested with a **fake LLM**, so tests spend no API credits.

---

## How I work with AI
- **Test before trusting:** failure cases become automated tests (in the RAG project, hybrid search came from a failing test).
- **Security from day one:** every commit gets an automated security review; findings are fixed and documented.
- **The LLM suggests, the code decides:** business rules, permissions and database queries stay in deterministic code.

📫 Open to **applied AI and back-end** projects: reach me on [LinkedIn](https://www.linkedin.com/in/guilhermelemossilva/).
