---
name: auditor-scope-drift-check
description: Checklist de deriva de escopo e alucinação: fora de escopo, sem fonte, decisão sem ADR, mudança não aprovada.
compatibility: opencode
metadata:
  output: checklist-de-deriva
---

## Objetivo
Detectar creep/alucinação cedo e evitar retrabalho.

## Checklist
- Implementou algo fora do escopo do PRD?
- Faltou algo dentro do escopo do PRD?
- Há afirmações sem referência (PRD/SPEC/TASKS/QA)?
- Alguma decisão técnica relevante foi tomada sem ADR/sem aprovação?
- Houve mudança de SPEC/PRD sem Change Proposal aprovada?
- QA cobriu os ACs principais?
- Há risco crítico sem mitigação (security/deploy/db)?

## Saída
- Lista de achados (Alta/Média/Baixa) com referência.
