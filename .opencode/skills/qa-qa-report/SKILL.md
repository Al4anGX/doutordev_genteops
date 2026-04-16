---
name: qa-qa-report
description: Template e checklist para criar/atualizar projects/<slug>/QA.md com escopo, checklist, bugs, riscos e recomendações de automação.
compatibility: opencode
metadata:
  output: projects/<slug>/QA.md
---

## Objetivo
Garantir que o relatório de QA seja completo, consistente e acionável.

## Estrutura (QA.md)
1) Resumo executivo
2) Escopo testado (refs PRD/SPEC/TASKS)
3) Checklist (✅/❌/⚠️)
4) Bugs encontrados (usar bug-template)
5) Riscos remanescentes
6) Recomendações de automação
7) O que o CEO/aprendiz precisa aprovar

## Checklist mínimo
- Smoke do fluxo principal
- Critérios de aceitação do PRD
- Estados (loading/empty/error) quando aplicável
- Permissões (authz) quando aplicável
- Regressão nas áreas tocadas
