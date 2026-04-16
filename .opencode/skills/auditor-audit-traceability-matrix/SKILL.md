---
name: auditor-audit-traceability-matrix
description: Gerar matriz de rastreabilidade PRD (ACs) → evidências (TASKS/QA/implementação) para auditoria objetiva e registro no AUDIT.md.
compatibility: opencode
metadata:
  output: matriz-de-rastreabilidade
---

## Objetivo
Tornar a auditoria objetiva: cada critério de aceitação deve ter evidência.

## Como montar
1) Liste os ACs do `projects/<slug>/PRD.md`.
2) Para cada AC, aponte evidência (um ou mais):
   - tarefa em `TASKS.md` (T-XXX)
   - item verificado em `QA.md`
   - evidência de implementação (arquivo/módulo/endpoint)
3) Marque status:
   - ✅ Evidenciado
   - ⚠️ Parcial
   - ❌ Sem evidência

## Saída
- Tabela/lista pronta para colar no `projects/<slug>/AUDIT.md`.
