# Fintech Ops Assistant

> A 12-week learning project: an AI operations assistant for a fictional fintech.

## The problem

This project builds an AI assistant that answers customers' questions about fintech operations, backed by a predictive model that flags fraudulent transactions. The assistant serves two audiences: customers and internal operations staff. Both use the same data, but customers can only see their own information, while sensitive data stays restricted to internal users. It checks transaction status, opens support tickets and requests a fraud score for suspicious transactions. The score comes from a machine learning model that learns customers' normal behavior and flags unusual activity. Fintechs need it because they handle a high volume of support requests, many of them caused by false fraud alerts.

## Architecture

    [Customer] → [Java / Spring Boot gateway] → [Python agent service / LangGraph]
                      │ cost, cache, rate limit      ├─ RAG (pgvector)
                      │ fallback between models      ├─ MCP tools (data, actions)
                      ▼                              └─ Risk model (scikit-learn / XGBoost)
               [Observability: Langfuse + OpenTelemetry + Grafana]
    [Airflow] → document ingestion + model retraining
    [Infra]   → Docker → Kubernetes → Terraform → AWS (Bedrock) or Azure (AI Foundry)

## Roadmap

| Week | Dates | Topic | Status |
|---|---|---|---|
| 0 | Dec 9–12 | Environment and warm-up | In progress |
| 1 | Dec 14–19 | Classical ML (fraud model) | Planned |
| 2 | Dec 21–26 | Airflow, SQL and model serving | Planned |
| 3 | Dec 28–Jan 2 | RAG and vector databases | Planned |
| 4 | Jan 4–9 | Advanced RAG | Planned |
| 5 | Jan 11–16 | Function calling and MCP | Planned |
| 6 | Jan 18–23 | Agents with LangGraph | Planned |
| 7 | Jan 25–30 | Evaluation and observability | Planned |
| 8 | Feb 1–6 | Security, governance and LGPD | Planned |
| 9 | Feb 8–13 | LLM gateway in Java | Planned |
| 10 | Feb 15–20 | AI cloud, Terraform and Kubernetes | Planned |
| 11 | Feb 22–27 | LLMOps and deep learning | Planned |
| 12 | Mar 1–6 | Architecture and portfolio | Planned |

## Getting started

    uv sync
    uv run pytest

## Learning log

<!-- One line per week: what I learned and what was hard. -->
