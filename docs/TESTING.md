# Testes

## Intelligent Resource Allocation Agent

## 1. Objetivo

Validar:

- normalização;
- classificação;
- elegibilidade;
- score;
- RAG;
- decisão da IA;
- supervisor;
- critic;
- resposta final;
- auditoria.

## 2. Critical Infrastructure

### Request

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

### Esperado

```text
task_complexity = Critical
resource_type = human ou squad
tier_level = 3
auto_approved = true
```

## 3. Database Migration

```json
{
  "uid": "req_0002",
  "model_identifier": "customer-database",
  "domain_context": "database",
  "cost_basis": 800,
  "transaction_value": 4800,
  "task_scope": "DATABASE|POSTGRESQL|MIGRATION|PERFORMANCE",
  "operational_indicators": "SLOW QUERY|HIGH IO",
  "data_hora": "2026-07-01T20:30:00Z"
}
```

Esperado:

```text
Database Specialist
tier_level = 3
```

## 4. Standard Operations

```json
{
  "uid": "req_0003",
  "model_identifier": "customer-portal",
  "domain_context": "operations",
  "cost_basis": 100,
  "transaction_value": 600,
  "task_scope": "DOCUMENTATION|TICKET|STANDARD",
  "operational_indicators": "USER REQUEST",
  "data_hora": "2026-07-01T20:30:00Z"
}
```

Esperado:

```text
Standard
tier baixo ou bot
não usar senior sem necessidade
```

## 5. AI/RAG Demand

```json
{
  "uid": "req_0004",
  "model_identifier": "rag-platform",
  "domain_context": "ai_ml",
  "cost_basis": 700,
  "transaction_value": 2800,
  "task_scope": "RAG|LLM|EMBEDDING|VECTOR SEARCH",
  "operational_indicators": "LOW RETRIEVAL QUALITY",
  "data_hora": "2026-07-01T20:30:00Z"
}
```

Esperado:

```text
AI/ML Engineer
ou RAG Optimization Agent
```

## 6. No Eligible Resource

```json
{
  "uid": "req_0005",
  "model_identifier": "unsupported-system",
  "domain_context": "legal",
  "cost_basis": 500,
  "transaction_value": 9000,
  "task_scope": "LEGAL CONTRACT REVIEW|REGULATORY APPROVAL",
  "operational_indicators": "COMPLIANCE RISK",
  "data_hora": "2026-07-01T20:30:00Z"
}
```

Esperado:

```json
{
  "status": "no_eligible_resource",
  "allocation": {
    "resource_id": null,
    "resource_name": null,
    "auto_approved": false
  }
}
```

## 7. Invalid Payload

```json
{
  "uid": "req_invalid",
  "domain_context": "infrastructure"
}
```

Esperado:

```text
valid = false
errors preenchido
não chamar IA
```

## 8. Checklist

- task_complexity correto?
- eligible_count coerente?
- recurso selecionado está nos elegíveis?
- score faz sentido?
- RAG retornou regras relevantes?
- IA retornou JSON válido?
- Supervisor aprovou?
- Critic aprovou?
- allocation_history foi salvo?
- resposta pública não expõe dados internos?

## 9. Melhor caso para README

Use o cenário `Critical Infrastructure`, porque demonstra todo o fluxo:

```text
classificação crítica
score composto
RAG
allocation agent
supervisor
critic
auto approval
governança
alternativas
```
