---
name: po-acceptance-criteria-generator
description: Transformar requisitos em critérios de aceitação testáveis (Given/When/Then) e checklist de validação.
compatibility: opencode
metadata:
  output: criterios-de-aceitacao
---

## Objetivo
Reduzir ambiguidade e facilitar QA/Dev, convertendo requisitos em critérios verificáveis.

## Entrada
- Requisitos (bullets numerados) e regras de negócio.

## Como gerar
Para cada requisito:
1) Identifique condições iniciais (Given)
2) A ação do usuário/sistema (When)
3) Resultado observável (Then)
4) Inclua edge cases relevantes (erros, permissões, limites)

## Saída
- Lista de ACs em Given/When/Then
- Checklist curto de validação (smoke + regressão provável)
