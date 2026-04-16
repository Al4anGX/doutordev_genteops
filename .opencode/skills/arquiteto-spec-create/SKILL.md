---
name: arquiteto-spec-create
description: Criar/atualizar projects/<slug>/SPEC.md a partir do PRD (e UIUX quando houver), com arquitetura, decisões, trade-offs e diagramas Mermaid.
compatibility: opencode
metadata:
  output: projects/<slug>/SPEC.md
---

## Objetivo
Gerar uma SPEC executável: um design técnico implementável que reduz ambiguidades para Dev/QA/DevOps/DBA.

## Entradas
- `projects/<slug>/PRD.md` (aprovado)
- `projects/<slug>/UIUX.md` (quando houver UI)
- `projects/<slug>/MEMORY.md` (se existir)

## Regras
- Propor decisões relevantes e pedir aprovação.
- Não inventar requisitos fora do PRD.

## Template (SPEC.md)
1) Visão geral
2) Arquitetura (Mermaid flowchart)
3) Decisões (ADRs curtas)
4) Dados (tabelas/entidades, migrações, índices, RLS)
5) Contratos/APIs (endpoints, payloads, erros, idempotência)
6) Frontend/Mobile (se aplicável)
7) Observabilidade
8) Segurança
9) Rollout/compatibilidade
10) Riscos e mitigação
11) Não-objetivos
12) Checklists (Dev/QA)

## Saída
- Atualizar/criar `projects/<slug>/SPEC.md`.
