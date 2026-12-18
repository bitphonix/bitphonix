<!-- Profile README for github.com/bitphonix. Every image is a local SVG in /assets (dark + light), so nothing depends on an outside service. -->

<a href="https://www.linkedin.com/in/tanishk-soni-a94077239">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Tanishk Soni, GenAI Engineer at Zensar Technologies. Production AI agents for the enterprise, with tests and gates between every step.">
</picture>
</a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img src="assets/stats-light.svg" width="100%" alt="50% less time for bid managers on RFPs. 96% F1 on requirement-owner classification. 10 weeks to ship an AI-native SDLC plugin and console. About a third lower cost per delivery cycle.">
</picture>

<p align="center"><sub><a href="#in-production">In production</a> · <a href="#built-on-my-own-time">Open source</a> · <a href="#toolbox">Toolbox</a> · <a href="#recognition">Recognition</a> &nbsp;|&nbsp; <a href="https://www.linkedin.com/in/tanishk-soni-a94077239">LinkedIn ↗</a></sub></p>

<a id="in-production"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-production-dark.svg">
  <img src="assets/h-production-light.svg" width="100%" alt="In production: client work at Zensar">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/rfp-dark.svg">
  <img src="assets/rfp-light.svg" align="right" width="46%" alt="Architecture of the RFP agents: Teams, a ReAct orchestrator, Compliance Matrix and Knowledge Library agents, Azure AI Search, and a completed response file with citations.">
</picture>

<h3>RFP response automation</h3>
<p><sub><i>Global air-transport IT client · Azure AI Foundry · Microsoft Teams</i></sub></p>

Two Teams agents that answer enterprise RFPs for bid and solution teams. Rolled out from pilot business units to the client's global organisation, saving bid managers **up to 50%** of their time.

- **Compliance Matrix agent** reads Excel and Word matrices of any layout, answers each requirement from the knowledge base with citations, and routes it to the owning team (**96% F1**). Validated end to end on a real 161-requirement RFP.
- **Knowledge Library agent** does RAG over product, legal and architecture docs: query rewriting, hybrid BM25 + vector search, semantic reranking.
- **Platform:** migrated from LangChain, LangGraph and FastAPI to ReAct agents on Azure AI Foundry and Microsoft Agent Framework, on Container Apps with managed identity behind private endpoints.

<br clear="right">
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sdlc-dark.svg">
  <img src="assets/sdlc-light.svg" align="left" width="46%" alt="The SDLC plugin workflow: BRD to requirements to tasks, then an agent loop of plan, tests, implement and review, with deterministic gates between stages.">
</picture>

<h3>AI-native SDLC workflow</h3>
<p><sub><i>Travel-technology client · Claude Code plugin + web console · shipped in 10 weeks</i></sub></p>

One repeatable, AI-driven path from business requirement to reviewed code. The client's Head of Engineering said it exceeded expectations, with plans to extend it to other projects.

- **Requirement to code:** gap-checks BRDs, sizes them in function points, splits them into dependency-ordered tasks, then runs plan → tests → implement → review, with a person approving each key step.
- **Reliable by design:** tests come from an agent that never sees the implementation, deterministic gates sit between AI stages, and a schema gate checks every planned table and column against the real database.
- **Measured and safe:** cut the cost of a full delivery cycle by about a third; OpenTelemetry → Prometheus/Loki → Grafana for adoption; hooks block credentials and personal data, and the tool never pushes code itself.

<br clear="left">

<p><sub>Earlier, as an ML intern at Career247: cut an AI tutor's voice latency from 31s to about 3–4s and built a multi-provider LLM platform used by 400+ students.</sub></p>

<a id="built-on-my-own-time"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-projects-dark.svg">
  <img src="assets/h-projects-light.svg" width="100%" alt="Built on my own time: open source">
</picture>

<a href="https://github.com/bitphonix/Engram">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/engram-dark.svg">
  <img src="assets/engram-light.svg" align="right" width="46%" alt="Illustration of Engram's decision graph: a chosen decision, a rejected alternative, the concern that caused it, and the session it came from.">
</picture>
</a>

<h3><a href="https://github.com/bitphonix/Engram">Engram</a></h3>
<p><sub><i>Causal memory for coding agents</i> · LangGraph · Neo4j · ChromaDB · MCP · FastAPI</sub></p>

Most memory tools store what happened. Engram stores what you decided, what you rejected, and why, so Claude Code, Cursor or VS Code can pick that reasoning back up next session.

- A LangGraph extract-and-critique loop that re-routes weak extractions
- A Neo4j decision graph with `CAUSED_BY` traversal and four-level retrieval
- One-command MCP setup, 64 tests, CI on GitHub Actions

<br clear="right">

<p>
<a href="https://github.com/bitphonix/contextbridge"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-contextbridge-dark.svg"><img src="assets/p-contextbridge-light.svg" width="49%" alt="ContextBridge: hand a stuck AI chat to another model with a LangGraph pipeline and a critic loop."></picture></a>
<a href="https://github.com/bitphonix/Company-Policy-RAG"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-policy-rag-dark.svg"><img src="assets/p-policy-rag-light.svg" width="49%" alt="Company-Policy-RAG: cited answers from policy PDFs with hybrid search, RRF and reranking."></picture></a>
</p>

<p>
<a href="https://github.com/bitphonix/company-research-tool"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-research-dark.svg"><img src="assets/p-research-light.svg" width="49%" alt="company-research-tool: a streamed sales briefing from live web search."></picture></a>
<a href="https://github.com/bitphonix/LLM-Audit"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-llm-audit-dark.svg"><img src="assets/p-llm-audit-light.svg" width="49%" alt="LLM-Audit: grades lecture videos with four speech-to-text backends and LLM scoring."></picture></a>
</p>

<p>
<a href="https://github.com/bitphonix/HealthNexus"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-healthnexus-dark.svg"><img src="assets/p-healthnexus-light.svg" width="49%" alt="HealthNexus: an agent that checks slots and books doctor appointments."></picture></a>
<a href="https://github.com/bitphonix/NeuralMotion"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-neuralmotion-dark.svg"><img src="assets/p-neuralmotion-light.svg" width="49%" alt="NeuralMotion: describe an ML idea and get a Manim animation."></picture></a>
</p>

<details>
<summary><sub>More projects (3)</sub></summary>

<p>
<b><a href="https://github.com/bitphonix/August-AI-Coach">August-AI-Coach</a></b> &nbsp;<sub><code>Python</code></sub><br>
<sub>Mistral-7B fine-tuned with LoRA in 4-bit, grounded with RAG, for gut-health questions.</sub>
</p>

<p>
<b><a href="https://github.com/bitphonix/MediQuery-AI">MediQuery-AI</a></b> &nbsp;<sub><code>Python</code></sub><br>
<sub>Multimodal RAG over chest X-rays: CheXNet and BioBERT retrieval, heatmaps, structured findings.</sub>
</p>

<p>
<b><a href="https://github.com/bitphonix/ai-agents-hub">ai-agents-hub</a></b> &nbsp;<sub><code>Python</code></sub><br>
<sub>LangGraph agents, including a self-correcting code assistant with RAG and sandboxed runs.</sub>
</p>

</details>

<a id="toolbox"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-toolbox-dark.svg">
  <img src="assets/h-toolbox-light.svg" width="100%" alt="Toolbox: what I reach for">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/toolbox-dark.svg">
  <img src="assets/toolbox-light.svg" width="100%" alt="Toolbox. Agents: Claude Code, Microsoft Agent Framework, Azure AI Foundry, LangGraph, LangChain, MCP, M365 Agents SDK. Retrieval: Azure AI Search, hybrid BM25 + vector, semantic rerank, Document Intelligence, Neo4j, ChromaDB, Qdrant, FAISS. Models: Azure OpenAI, Claude, Gemini, Mistral-7B LoRA, Whisper. Platform: Python, FastAPI, TypeScript, Node.js, Angular, Azure Functions, Container Apps, Cosmos DB, SQLite, Docker. Quality and ops: test-first agents, deterministic gates, OpenTelemetry, Prometheus, Loki, Grafana, Azure DevOps, GitHub Actions.">
</picture>

<a id="recognition"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-recognition-dark.svg">
  <img src="assets/h-recognition-light.svg" width="100%" alt="Recognition: awards">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/recognition-dark.svg">
  <img src="assets/recognition-light.svg" width="100%" alt="Won Budding Innovator of the Quarter at Zensar, Q2 FY27. Nominated for the AI Innovation AI Champion Award, individual and team. Won a Customer SPOT Award.">
</picture>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
  <img src="assets/footer-light.svg" width="100%" alt="exit 0. Thanks for reading the run log.">
</picture>

<p align="center"><a href="https://www.linkedin.com/in/tanishk-soni-a94077239">LinkedIn</a> · <a href="mailto:100nitanishk2002@gmail.com">Email</a> · <a href="https://github.com/bitphonix/Engram">Engram</a></p>
