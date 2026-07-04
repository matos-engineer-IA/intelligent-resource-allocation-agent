# MongoDB Indexes

## resources

```javascript
db.resources.createIndex(
    { id: 1 },
    { unique: true }
);

db.resources.createIndex(
    { status: 1, availability: 1 }
);

db.resources.createIndex(
    { domain_expertise: 1 }
);

db.resources.createIndex(
    { supported_task_complexities: 1 }
);

db.resources.createIndex(
    { "metadata.resource_type": 1 }
);
```

---

## knowledge_base

```javascript
db.knowledge_base.createIndex(
    { active: 1 }
);

db.knowledge_base.createIndex(
    { priority: -1 }
);

db.knowledge_base.createIndex(
    { tags: 1 }
);

db.knowledge_base.createIndex(
    { category: 1 }
);
```

---

## allocation_history

```javascript
db.allocation_history.createIndex(
    { allocation_id: 1 },
    { unique: true }
);

db.allocation_history.createIndex(
    { created_at: -1 }
);

db.allocation_history.createIndex(
    { "public_response.uid": 1 }
);

db.allocation_history.createIndex(
    { "public_response.resource_id": 1 }
);
```

---

## Observações

Esses índices são suficientes para:

- busca de recursos
- consulta RAG
- histórico
- auditoria
- rastreabilidade