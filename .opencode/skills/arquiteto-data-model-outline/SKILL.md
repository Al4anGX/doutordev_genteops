---
name: arquiteto-data-model-outline
description: Desenhar seção de dados (modelagem, tabelas, índices, migrações, RLS) para incluir na SPEC.
compatibility: opencode
metadata:
  output: secao-de-dados
---

## Objetivo
Definir dados de forma consistente e segura, evitando esquecer RLS e migrações.

## Checklist
- Entidades/tabelas + propósito
- Campos principais + tipos (alto nível)
- Chaves e relacionamentos
- Índices (por query crítica)
- Migrações (sequência + rollback)
- RLS/permissões (quem pode ler/escrever)
- Retenção/PII (quando aplicável)

## Saída
- Seção pronta para colar no `SPEC.md`.
