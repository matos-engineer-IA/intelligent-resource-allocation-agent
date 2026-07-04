# Arquitetura

## Intelligent Resource Allocation Agent

Este documento descreve a arquitetura do workflow n8n responsável por alocar recursos operacionais usando regras determinísticas, score composto, RAG, agentes de IA, revisão crítica e auditoria.

## 1. Visão Geral

O sistema recebe uma demanda via webhook, normaliza os dados, classifica a criticidade, busca recursos disponíveis, filtra elegibilidade, calcula score, consulta uma base de conhecimento e utiliza agentes de IA para apoiar a decisão final.

Princípio central:

> A IA não decide sobre dados crus. Ela decide apenas após validação, elegibilidade, score e contexto.

## 2. Fluxo Geral

```text
Webhook
  ↓
Validate & Normalize Input
  ↓
Classify Task Complexity
  ↓
Find Resources
  ↓
Load Resources
  ↓
Filter Eligible Resources
  ↓
Has Eligible Resources?
  ├── false → Build No Eligible Resource Response
  └── true
        ↓
    Calculate Compound Score
        ↓
    Build RAG Query
        ↓
    Search Knowledge Base
        ↓
    Merge RAG Context
        ↓
    Prepare Agent Input
        ↓
    Operational Resource Allocation Agent
        ↓
    Validate AI Output
        ↓
    Supervisor Deterministic Review / Supervisor Agent
        ↓
    Prepare Critic Input
        ↓
    Critic Agent
        ↓
    Validate Critic Output
        ↓
    Build Final Response
        ↓
    Prepare Allocation History
        ↓
    Save Allocation History
        ↓
    Return Final Response
```

## 3. Camadas

### Entrada e Normalização

Transforma o payload externo no contrato interno `demand`.

```json
{
  "demand": {
    "uid": "req_0001",
    "model_identifier": "production-kubernetes-cluster",
    "domain_context": "infrastructure",
    "cost_basis": 1200,
    "transaction_value": 6500,
    "scope_details": [],
    "indicators": [],
    "task_complexity": null
  }
}
```

### Classificação

Classifica a demanda em:

- Standard
- Medium
- Critical

A precedência é:

```text
Critical > Medium > Standard
```

### Elegibilidade

A elegibilidade é determinística. A IA não decide quem é elegível.

Critérios:

- domínio compatível;
- complexidade suportada;
- status ativo;
- disponibilidade;
- limite financeiro.

### Score Composto

```text
score_final =
  capacity_score * 0.40 +
  risk_score * 0.35 +
  alignment_score * 0.25
```

### RAG

Consulta a collection `knowledge_base` para recuperar regras de negócio, políticas, exemplos e diretrizes.

### Agente Principal

Seleciona exatamente um recurso da lista de elegíveis.

### Supervisor

Valida se a decisão é segura e coerente.

### Critic

Procura riscos, alternativas melhores e excesso de confiança.

### Auditoria

Toda decisão é salva em `allocation_history`.

## 4. Contrato de Entrada

```json
{
  "uid": "req_0001",
  "model_identifier": "production-kubernetes-cluster",
  "domain_context": "infrastructure",
  "cost_basis": 1200,
  "transaction_value": 6500,
  "task_scope": "KUBERNETES|HIGH AVAILABILITY|NODE FAILURE|PRODUCTION",
  "operational_indicators": "LATENCY|SERVICE UNAVAILABLE|CPU SATURATION",
  "data_hora": "2026-07-01T20:30:00Z"
}
```

## 5. Contrato de Saída

```json
{
  "status": "success",
  "allocation_id": "alloc_...",
  "decision_source": "ai+rag+supervisor+critic",
  "uid": "req_0001",
  "domain_context": "infrastructure",
  "task_complexity": "Critical",
  "allocation": {
    "resource_id": "res_004",
    "resource_name": "Infrastructure Engineer",
    "resource_type": "human",
    "score_base": 87,
    "rating": 85,
    "auto_approved": true,
    "requires_manual_review": false
  }
}
```

## 6. Decisões Arquiteturais

### Determinístico antes da IA

Reduz alucinação, melhora governança e facilita auditoria.

### Multiagente

- Allocation Agent: decide.
- Supervisor: valida.
- Critic: questiona.

### Modelo genérico de recursos

Um recurso pode ser humano, bot, agente de IA, squad, comitê ou fila.

### Auditoria completa

Permite explicar por que a decisão foi tomada, quais alternativas existiam e quais regras foram aplicadas.

## 7. Evoluções Futuras

- MongoDB Vector Search real;
- feedback humano;
- dashboard operacional;
- histórico de performance;
- SLA prediction;
- integração ITSM;
- versionamento de prompts.
