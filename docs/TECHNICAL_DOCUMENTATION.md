# Documentação Técnica

## Intelligent Resource Allocation Agent

## 1. Objetivo

Construir um workflow n8n genérico para alocação inteligente de recursos operacionais usando MongoDB, RAG, LLMs e governança.

## 2. Stack

| Tecnologia | Uso |
|---|---|
| n8n | Orquestração |
| MongoDB Atlas | Banco de dados |
| OpenAI GPT | Agentes |
| Google Gemini | Alternativa de LLM |
| JavaScript | Regras dos nodes |
| JSON | Contratos |

## 3. Nodes Principais

### Webhook

Recebe:

```text
POST /allocate
```

### Validate & Normalize Input

Valida campos obrigatórios, normaliza dados e cria `demand`.

### Classify Task Complexity

Classifica em `Standard`, `Medium` ou `Critical`.

### Find documents

Busca recursos ativos:

```json
{
  "status": "active",
  "availability": true
}
```

### Load Resources

Mapeia documentos MongoDB para o formato interno.

### Filter Eligible Resources

Aplica regras de elegibilidade.

### Has Eligible Resources?

Direciona o fluxo para score ou resposta sem recurso elegível.

### Calculate Compound Score

Calcula capacity, risk, alignment e score final.

### Build RAG Query

Monta tags para buscar contexto.

### Search Knowledge Base

Busca até 8 documentos por prioridade.

### Merge RAG Context

Consolida contexto recuperado.

### Prepare Agent Input

Monta prompt estruturado.

### Operational Resource Allocation Agent

Escolhe o recurso.

### Validate AI Output

Valida a saída da IA.

### Supervisor Deterministic Review

Aplica governança determinística.

### Critic Agent

Desafia a decisão.

### Build Final Response

Monta resposta final.

### Prepare Allocation History

Monta documento de auditoria.

### allocation_history

Insere no MongoDB.

### Return Final Response

Retorna resposta pública.

## 4. Entrada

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

## 5. Saída

```json
{
  "status": "success",
  "allocation_id": "alloc_...",
  "decision_source": "ai+rag+supervisor+critic",
  "task_complexity": "Critical",
  "allocation": {
    "resource_id": "res_004",
    "resource_name": "Infrastructure Engineer",
    "resource_type": "human",
    "score_base": 87,
    "rating": 85,
    "auto_approved": true
  }
}
```

## 6. Variáveis de Ambiente

```env
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>/<database>
OPENAI_API_KEY=your_openai_api_key
GOOGLE_API_KEY=your_google_api_key
N8N_HOST=localhost
N8N_PORT=5678
```

## 7. Publicação

Antes de publicar:

- remover credenciais;
- remover IDs sensíveis;
- remover dados de empresas;
- versionar apenas seeds genéricas;
- revisar workflow exportado.

## 8. Limitações

- RAG ainda baseado em tags;
- sem dashboard;
- sem feedback humano persistido;
- sem testes automatizados externos.

## 9. Evoluções

- embeddings;
- vector search;
- histórico de performance;
- SLA prediction;
- dashboard;
- CI de testes;
- versionamento de prompts.
