# 🗄 Database

Esta pasta contém toda a estrutura necessária para inicializar o banco de dados utilizado pelo **Intelligent Resource Allocation Agent**.

O projeto utiliza **MongoDB** como banco principal para armazenar recursos operacionais, regras de negócio, contexto para RAG e histórico de decisões.

---

# Estrutura

```text
database/
├── README.md
├── indexes.md
├── resources.seed.json
└── knowledge_base.seed.json
```

---

# Collections

O projeto utiliza quatro collections principais.

| Collection | Finalidade |
|------------|------------|
| `resources` | Recursos disponíveis para receber demandas |
| `knowledge_base` | Base de conhecimento utilizada pelo RAG |
| `allocation_history` | Histórico completo de todas as decisões |
| `audit_logs` | Logs técnicos de execução (opcional) |

---

# resources

Armazena todos os recursos operacionais disponíveis para alocação.

Um recurso pode representar:

- 👨 Analistas
- 👩 Engenheiros
- 🤖 Agentes de IA
- ⚙ Bots
- 👥 Squads
- 🏢 Comitês
- 📦 Filas Operacionais

Todos os recursos utilizados pelo workflow encontram-se em:

```text
resources.seed.json
```

---

# knowledge_base

Armazena as regras utilizadas pelo mecanismo de **Retrieval-Augmented Generation (RAG)**.

Exemplos:

- regras de negócio
- políticas operacionais
- diretrizes de governança
- critérios de aprovação
- exemplos de alocação

Arquivo:

```text
knowledge_base.seed.json
```

---

# allocation_history

Esta collection **não possui arquivo seed**.

Ela é criada automaticamente durante a execução do workflow.

Cada documento armazena:

- payload recebido
- classificação da demanda
- recursos elegíveis
- score composto
- contexto RAG
- resposta do Allocation Agent
- resposta do Supervisor
- resposta do Critic
- decisão final
- resposta pública enviada pela API

Essa collection é utilizada para auditoria e rastreabilidade.

---

# audit_logs

Collection opcional destinada ao armazenamento de logs técnicos.

Ela também é criada automaticamente durante a execução do workflow, caso utilizada.

---

# Importando os arquivos

## MongoDB Atlas

1. Crie um banco chamado:

```text
ResourceAllocationAgent
```

2. Crie a collection:

```text
resources
```

3. Importe:

```text
resources.seed.json
```

4. Crie a collection:

```text
knowledge_base
```

5. Importe:

```text
knowledge_base.seed.json
```

As demais collections serão criadas automaticamente pelo workflow.

---

# Índices

Após importar os dados, recomenda-se criar os índices definidos em:

```text
indexes.md
```

Eles melhoram significativamente a performance das consultas realizadas pelo workflow.

---

# Estrutura esperada

Após a importação, o banco deverá possuir a seguinte estrutura:

```text
ResourceAllocationAgent
│
├── resources
├── knowledge_base
├── allocation_history
└── audit_logs
```

---

# Observações

Os arquivos disponibilizados neste repositório utilizam apenas dados fictícios.

Nenhuma informação confidencial, credencial ou dado corporativo foi utilizada.

O objetivo é disponibilizar um ambiente totalmente reproduzível para demonstração do projeto.

---

# Documentação relacionada

- `docs/ARCHITECTURE.md`
- `docs/DATABASE.md`
- `docs/DECISION_ENGINE.md`
- `docs/TECHNICAL_DOCUMENTATION.md`
- `docs/TESTING.md`