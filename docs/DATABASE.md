# Banco de Dados

## Intelligent Resource Allocation Agent

Banco recomendado:

MongoDB
PostgreSQL

Collections:

```
resources
knowledge_base
allocation_history
audit_logs
```

## 1. resources

Armazena os recursos operacionais disponíveis.

Um recurso pode ser:

- humano;
- agente de IA;
- bot;
- squad;
- comitê;
- fila.

### Exemplo

```json
{
  "id": "res_004",
  "name": "Infrastructure Engineer",
  "tier_level": 3,
  "seniority": "senior",
  "status": "active",
  "domain_expertise": ["critical_core", "infrastructure"],
  "supported_task_complexities": ["Critical"],
  "throughput_rate": 8,
  "current_backlog": 2,
  "max_transaction_value": null,
  "availability": true,
  "skills": [
    "kubernetes",
    "cloud",
    "linux",
    "incident_response",
    "high_availability",
    "production_support",
    "monitoring"
  ],
  "tags": [
    "tier_3",
    "infra",
    "critical",
    "incident_response",
    "high_availability",
    "production"
  ],
  "metadata": {
    "timezone": "America/Sao_Paulo",
    "location": "Brazil",
    "resource_type": "human",
    "assignment_type": "hands_on_execution",
    "on_call_ready": true
  }
}
```

### Campos principais

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | string | Identificador funcional |
| `name` | string | Nome do recurso |
| `tier_level` | number | Nível operacional |
| `seniority` | string | Senioridade |
| `status` | string | Status |
| `domain_expertise` | array | Domínios atendidos |
| `supported_task_complexities` | array | Complexidades suportadas |
| `throughput_rate` | number | Capacidade média |
| `current_backlog` | number | Fila atual |
| `max_transaction_value` | number/null | Limite financeiro |
| `availability` | boolean | Disponibilidade |
| `skills` | array | Habilidades |
| `metadata.resource_type` | string | Tipo do recurso |

## 2. knowledge_base

Armazena regras, políticas, guidelines e exemplos usados pelo RAG.

```json
{
  "id": "kb_004",
  "title": "Critical core demands require low backlog",
  "category": "capacity",
  "type": "business_rule",
  "content": "Critical core demands should prioritize resources with low current_backlog, strong domain alignment and high throughput_rate.",
  "tags": ["critical_core", "critical", "high_priority", "capacity"],
  "active": true,
  "priority": 95
}
```

## 3. allocation_history

Armazena a trilha completa da decisão.

Inclui:

- payload original;
- demanda normalizada;
- classificação;
- recursos elegíveis;
- recursos rejeitados;
- score;
- contexto RAG;
- decisão da IA;
- supervisor;
- critic;
- resposta final;
- resposta pública.

## 4. audit_logs

Reservada para logs técnicos.

```json
{
  "event_id": "evt_001",
  "allocation_id": "alloc_001",
  "event_type": "workflow_execution",
  "level": "info",
  "message": "Allocation workflow executed successfully.",
  "metadata": {}
}
```

## 5. Índices Recomendados

### resources

```javascript
db.resources.createIndex({ id: 1 }, { unique: true })
db.resources.createIndex({ status: 1, availability: 1 })
db.resources.createIndex({ domain_expertise: 1 })
db.resources.createIndex({ supported_task_complexities: 1 })
db.resources.createIndex({ "metadata.resource_type": 1 })
```

### knowledge_base

```javascript
db.knowledge_base.createIndex({ active: 1 })
db.knowledge_base.createIndex({ tags: 1 })
db.knowledge_base.createIndex({ category: 1 })
db.knowledge_base.createIndex({ priority: -1 })
```

### allocation_history

```javascript
db.allocation_history.createIndex({ allocation_id: 1 }, { unique: true })
db.allocation_history.createIndex({ created_at: -1 })
db.allocation_history.createIndex({ "public_response.uid": 1 })
```

## 6. Seeds

```text
database/resources.seed.json
database/knowledge_base.seed.json
```

## 7. Segurança

Não versionar connection strings, API keys, credenciais do n8n ou dados reais de clientes.
