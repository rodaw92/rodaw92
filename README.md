## Hi, I'm Raed (Roy) Awill

I build and test AI systems that have to be right: LLM evaluation, verification of AI output, and AI agents for aerospace inspection, where every result has to pass audit.

**AI Research Lead at AddQual** (aerospace inspection and metrology, Derby) · **PhD in AI**, University of Derby (2026) · Sheffield, UK

### What I work on

- **LLM evaluation.** I built and own the evaluation pipeline for a Claude-powered, tool-calling assistant: 54 anonymised scenario tests scored for tool choice, facts, format and refusal of unsafe requests; a regression gate that stops a prompt or model change shipping if it breaks earlier behaviour; and a record of every run (pass rate, tokens, latency).
- **Verifying what LLMs say.** My PhD system, [ATLASky-AI](https://github.com/rodaw92/AtlaSkI-AI), checks each LLM-generated fact against physical laws and engineering standards using explicit rules, with no labelled ground truth needed at runtime. Across four datasets it cut wrong facts accepted as correct by 39-57% and beat three published verifiers, including GPT-4o as a judge.
- **AI agents in production.** I lead design and development of MIDASMind, where AI agents and vision models draft aerospace inspection documents from engineering drawings.
- **Knowledge graphs and LLMs.** Knowledge-graph retrieval that gives engineers grounded, traceable answers, and the [aerospace inspection ontology](https://github.com/rodaw92/Aerospace-Ontology) behind our move from a relational database to a graph.

Most of my industry work lives in private repositories. The public pieces are pinned below.

### Publications

- Awill, R. et al. (2026). *ATLASky-AI: An autonomous framework for physics-based trustworthy verification of LLM-generated spatiotemporal knowledge.* Expert Systems with Applications, 318, 131801. [Paper](https://www.sciencedirect.com/science/article/pii/S0957417426007141)
- Awill, R. et al. (2024). *Optimizing Aerospace Product Maintenance: A Novel Multi-Modal Knowledge Graph and LLM Approach for Enhanced Decision Support.* ESWC 2024 Satellite Events, LNCS 15344, Springer.
- Awill, R. et al. (2023). *Aerospace Qualification Services Knowledge Graph: A Leap towards Enhanced Data Management.* ISWC 2023, CEUR-WS Vol. 3632. [Paper](https://ceur-ws.org/Vol-3632/ISWC2023_paper_509.pdf)

### Tools I use

Python · PyTorch · Hugging Face · LangGraph · FastAPI · Docker · Kubernetes · Inspect · promptfoo · Pydantic Evals · lm-evaluation-harness · Langfuse · LangSmith · OpenTelemetry · Neo4j · SPARQL/OWL

### Get in touch

[LinkedIn](https://www.linkedin.com/in/raedawill/) · [ORCID](https://orcid.org/0000-0002-2762-2606) · Open to AI evaluation and applied AI roles in London (hybrid, or relocating).
