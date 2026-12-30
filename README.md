# Local-LLM Agent Runtime - Governed AI Agent Execution Platform

> **Architecture Showcase:** This repository documents the system architecture, execution guardrails, local model routing (Ollama and direct Qwen inference), and human-in-the-loop approval controls behind my private agent runtime repositories (`engine_agent`, `engine_gi`, and `gicode`). Source code and agent definitions remain private and are available for live walkthroughs during technical interviews.

---

## System Architecture

```mermaid
flowchart TD
    subgraph Control["1. Orchestration and Governance Layer"]
        Task["Task / Workflow Request"] --> Planner["Agent Orchestrator (engine_agent)"]
        Planner --> Policy["Policy and Permission Guardrails"]
        Policy --> Gate{"High-Impact Action?"}
        Gate -->|Yes| Approval["Human-in-the-Loop Approval Gate"]
        Gate -->|No| Sandbox["Sandboxed Tool Execution"]
        Approval -->|Approved| Sandbox
        Approval -->|Rejected| Audit["Audit Log and Rejection Handler"]
    end

    subgraph Inference["2. Local Model Inference Layer (engine_gi)"]
        Planner <--> Router["Model Router and Context Manager"]
        Router <--> Ollama["Ollama Model Backend"]
        Router <--> Qwen["Direct Qwen Model Runtime"]
    end

    subgraph Observability["3. Telemetry and State"]
        Sandbox --> State["Execution State and Memory Store"]
        Sandbox --> Telemetry["Latency, Token and Action Telemetry"]
        Audit --> Telemetry
    end
```

---

## Key Architectural Principles

* **Flexible Local Model Routing:** Routes agent workloads across **Ollama** and direct **Qwen** inference backends based on task complexity, context length, and latency requirements—with zero external API calls.
* **Human-in-the-Loop Approval Gates:** Classifies tool calls by risk level; read-only analysis executes autonomously while state-changing or external actions pause until explicit human approval is recorded.
* **Deterministic Reliability Controls:** Enforces structured schema validation, bounded retry budgets, execution timeouts, and fallback routing to prevent runaway agent loops.
* **End-to-End Auditability:** Logs every prompt, model response, tool invocation, approval decision, and latency metric for full replay and post-run evaluation.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Agent Orchestration** | Python 3.11+, Custom State Machine & Tool Registry (`engine_agent`) |
| **Local LLM Backends** | Qwen Models, Ollama, PyTorch / Hugging Face, NVIDIA CUDA (`engine_gi`) |
| **Governance & Security** | Policy Engine, Human-in-the-Loop Approval Checkpoints, Sandboxed Execution |
| **Observability & Storage** | Structured Audit Logging, Telemetry Metrics, Local State Persistence |

---

## Primary Validation Workload

This runtime serves as the execution backbone for my **Systematic Trading Research Platform**, enabling multi-step hypothesis generation, backtest orchestration, and risk-bounded research workflows under strict human oversight.
