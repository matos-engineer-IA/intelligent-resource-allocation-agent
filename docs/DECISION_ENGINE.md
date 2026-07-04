# Motor de Decisão

## Intelligent Resource Allocation Agent

Este documento explica como a decisão de alocação é tomada.

## 1. Visão Geral

O motor combina:

```text
Regras determinísticas
+
Score composto
+
RAG
+
Agentes de IA
+
Governança
```

A IA atua apenas depois da validação, elegibilidade e score.

## 2. Classificação

Níveis:

```text
Standard
Medium
Critical
```

Fontes analisadas:

- `demand.scope_details`
- `demand.indicators`

Precedência:

```text
Critical > Medium > Standard
```

## 3. Elegibilidade

Um recurso é elegível se:

- está ativo;
- está disponível;
- possui domínio compatível;
- suporta a complexidade;
- não viola limite financeiro.

## 4. Score Composto

```text
score_final =
  capacity_score * 0.40 +
  risk_score * 0.35 +
  alignment_score * 0.25
```

### Capacity Score

Considera:

- throughput;
- backlog;
- ociosidade;
- sobrecarga.

### Risk Score

Considera:

- valor da demanda;
- tier do recurso;
- exposição operacional ou financeira.

### Alignment Score

Considera:

- domínio;
- complexidade;
- habilidades;
- aderência ao escopo.

## 5. RAG

Gera tags com base em:

- domínio;
- criticidade;
- valor financeiro;
- risco;
- score;
- regras de negócio.

Exemplo:

```json
[
  "critical_core",
  "critical",
  "high_value",
  "tier_3",
  "financial_risk",
  "resource_allocation"
]
```

## 6. Allocation Agent

Escolhe exatamente um recurso.

Saída esperada:

```json
{
  "resource_id": "res_004",
  "resource_name": "Infrastructure Engineer",
  "justification": "string",
  "rating": 85,
  "identified_risks": [],
  "alternatives": []
}
```

Regras:

- não inventar recursos;
- escolher apenas entre elegíveis;
- retornar JSON válido;
- justificar a decisão.

## 7. Validação da IA

Valida:

- JSON;
- campos obrigatórios;
- rating entre 0 e 100;
- recurso existe;
- nome corresponde ao ID.

## 8. Supervisor

Bloqueia casos inseguros:

- IA inválida;
- recurso fora dos elegíveis;
- rating baixo;
- bot/AI agent em demanda crítica de alto valor.

## 9. Critic

Procura:

- melhor alternativa;
- risco oculto;
- excesso de confiança;
- uso indevido de senioridade;
- necessidade de revisão manual.

## 10. Aprovação Final

Aprovação automática ocorre quando:

```text
rating >= 75
AND ai_valid = true
AND selected_resource exists
AND supervisor != manual_review
AND critic != manual_review
```

Caso contrário:

```text
auto_approved = false
requires_manual_review = true
```

## 11. Exemplo

```json
{
  "resource_id": "res_004",
  "resource_name": "Infrastructure Engineer",
  "resource_type": "human",
  "score_base": 87,
  "rating": 85,
  "auto_approved": true,
  "requires_manual_review": false
}
```
