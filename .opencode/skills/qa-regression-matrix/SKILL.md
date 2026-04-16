---
name: qa-regression-matrix
description: Criar matriz de regressão (mudança → áreas impactadas → testes) para execução e registro no QA.md.
compatibility: opencode
metadata:
  output: matriz-de-regressao
---

## Objetivo
Tornar regressão sistemática e rastreável.

## Como montar
1) Liste mudanças recentes (tarefas concluídas / arquivos alterados / endpoints afetados).
2) Para cada mudança, identifique áreas impactadas (UI, API, DB, auth).
3) Para cada área, liste testes necessários (manual e automatizado).
4) Marque status (✅/❌/⚠️ não testado).

## Saída
- Tabela/lista estruturada pronta para colar em `QA.md`.
