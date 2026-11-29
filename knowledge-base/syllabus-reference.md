# Knowledge Base: AI Business Interview Syllabus

## 1. Foundations & Core Mechanics
- **Andrej Karpathy — Deep Dive into LLMs like ChatGPT:** Three training stages: (1) Pre-training (internet-scale next-token prediction creating a base model / lossy internet compression), (2) Supervised Fine-Tuning / Post-training (human-curated conversational Q&A turning a document completer into a helpful assistant), and (3) Reinforcement Learning / RLHF (rewarding helpful/accurate answers and reasoning paths). Tokenization turns text into sub-word integer IDs; models lack persistent memory across sessions unless injected into context.
- **Anthropic Academy — AI Capabilities and Limitations:**
  - *Strengths:* Summarization, drafting, translation, brainstorming, pattern synthesis, code generation, and working with provided context.
  - *Limitations:* Probabilistic outputs (non-deterministic), hallucinations when lacking grounded context, knowledge cutoffs, struggles with multi-step formal logic without reasoning scaffolding, sensitivity to prompt framing, and inability to take real-world actions without external tools/human oversight.
  - *Business Implication:* Match task risk to human-in-the-loop review; use LLMs as co-pilots rather than unverified autonomous decision-makers in high-stakes workflows.
- **AI, Machine Learning, Deep Learning & Generative AI:** AI (broad umbrella of intelligent tasks) > ML (algorithms learning patterns from data without explicit rules) > Deep Learning (multi-layer neural networks) > Generative AI (models creating new text, code, images, or audio).
- **How Large Language Models Work & Transformers:** Transformers process entire sequences in parallel using **self-attention** (weighing relationships between all tokens regardless of distance) rather than sequentially like older RNNs. LLMs generate output autoregressively one token at a time based on probability distributions.
- **Context Windows:** The maximum number of tokens (input prompt + retrieved documents + conversation history + output) an LLM can attend to in a single pass. Larger context windows enable processing long reports, though latency, cost, and "lost-in-the-middle" attention degradation still matter.

## 2. Reliability, Data & Architecture
- **Hallucinations:** Plausible-sounding but factually false outputs caused by probabilistic next-token prediction, gaps in training data, or ambiguous prompts. Mitigated via RAG, grounding citations, lower temperature, and abstention prompts.
- **Probabilistic vs. Deterministic Outcomes (AI Agents vs. Business Rules):** Traditional business rules (`if/else` logic, SQL queries, calculators) are **deterministic** (same input always yields exact same output). LLMs are **probabilistic** (sample from token probabilities). Business systems should combine deterministic rules for compliance/calculations with probabilistic AI for unstructured language tasks.
- **Word Embeddings & Vector Databases:** Embeddings convert text into dense numerical vectors where semantic similarity corresponds to geometric proximity (cosine similarity). Vector databases index and query high-dimensional embeddings rapidly at scale.
- **Retrieval-Augmented Generation (RAG):** Enhances LLM responses without retraining by retrieving relevant private/up-to-date documents from a knowledge base (often via embeddings + vector search) and injecting them into the prompt context before generation.
- **Context Engineering vs. Prompt Engineering:** Prompt engineering optimizes phrasing/instructions in a single prompt; context engineering designs the entire dynamic information payload (system instructions, RAG chunks, tool schemas, memory, state history) supplied to the model at runtime.

## 3. Agents, Tools & System Integration
- **Tool Calling:** Allows an LLM to output structured arguments (e.g., JSON) to invoke external functions, databases, or APIs rather than relying solely on parametric weights.
- **MCP (Model Context Protocol) vs. APIs:** Traditional APIs require custom per-integration glue code for every tool/data source. MCP standardizes how AI models and agents discover and connect to external data sources and tools through a universal client-server protocol.
- **AI Agents & Business Workflows:** Unlike single-turn chatbots, AI agents autonomously plan, reason, call tools, observe outputs, and iterate toward a goal across multi-step business workflows.
- **Agent Skills:** Modular, reusable instruction packages (`SKILL.md`) and scripts that teach a general-purpose agent domain-specific procedures on demand without bloating the permanent system prompt.
- **Four Types of Agent Memory:**
  1. *Working / Short-Term Memory:* Active context window for the current session.
  2. *Episodic Memory:* Past interactions, logs, and experiences across sessions.
  3. *Semantic Memory:* Structured facts, domain knowledge, and user preferences.
  4. *Procedural Memory:* Workflows, skills, and learned rules for *how* to execute tasks.
- **Large Reasoning Models:** Models trained (often via reinforcement learning) to generate internal chain-of-thought reasoning tokens before answering, trading higher latency/compute for stronger performance on multi-step logic, planning, and coding.
- **The AI Stack:** Infrastructure layer (GPUs/cloud) -> Model layer (foundation models, fine-tuning) -> Data & Orchestration layer (embeddings, vector DBs, RAG, agent frameworks, MCP) -> Application & Governance layer (UI, guardrails, observability, evaluation).

## 4. Security, Evaluation & Business Strategy
- **Prompt Injection Attacks:** Malicious instructions hidden inside user inputs or external retrieved documents (indirect prompt injection) that hijack the LLM's instructions to exfiltrate data or trigger unauthorized tool calls.
- **LLM Benchmarks & LLM-as-a-Judge:** Standardized benchmarks (e.g., MMLU, GSM8K) measure baseline capabilities but suffer from contamination and may not reflect domain tasks. **LLM-as-a-Judge** uses a strong evaluator model with a clear rubric to score open-ended outputs at scale alongside human spot-checks.
- **Explainable AI (XAI):** Methods and transparency practices (citations, reasoning traces, feature attribution) that help business stakeholders audit *why* an AI system produced a recommendation—critical in regulated industries.
- **Synthetic Data:** Artificially generated data used when real business data is scarce, imbalanced, or privacy-restricted (e.g., GDPR/HIPAA), though over-reliance on uncurated synthetic outputs can cause model collapse.
- **Selecting the Right AI Use Case:** Prioritize high-frequency, high-pain bottlenecks involving unstructured data where probabilistic error tolerance is manageable, ROI is measurable, and data readiness exists—avoiding GenAI when simple deterministic software solves the problem cheaper and more reliably.
