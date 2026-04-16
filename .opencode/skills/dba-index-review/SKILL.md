---
name: dba-index-review
description: Checklist de revisão de índices e sinais de lentidão, com recomendações de índices e queries para diagnóstico.
compatibility: opencode
metadata:
  output: recomendacoes-de-performance
---

## Objetivo
Manter performance previsível e reduzir custos de banco.

## Checklist
- Quais queries são críticas? (filtros, ordenações, joins)
- Índices existentes cobrem filtros/joins?
- Há índices redundantes?
- Colunas de alta cardinalidade (bons candidatos)
- Sinais de lentidão: seq scan em tabelas grandes, alto latency, locks
- Recomendações: índices compostos, partial indexes, normalização/denormalização (com cuidado)

## Saída
- Lista de recomendações + riscos (write overhead, tamanho).
