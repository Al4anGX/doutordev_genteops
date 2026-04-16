---
name: dba-rls-review
description: Checklist de revisão de RLS por tabela/ação (select/insert/update/delete) e papéis, com recomendações.
compatibility: opencode
metadata:
  output: checklist-rls
---

## Objetivo
Evitar vazamento/escalação de privilégio em bancos com RLS.

## Checklist por tabela
- RLS habilitado?
- Policies para: SELECT / INSERT / UPDATE / DELETE
- Quem é o owner do dado (ex.: user_id/tenant_id) e como é validado?
- Cobertura de casos: admin, suporte, usuário comum
- Proteção contra enumeração (ex.: filtrar por tenant)
- Testes/queries de validação (ex.: tentar ler/escrever como outro usuário)

## Saída
- Lista de gaps + recomendações priorizadas.
