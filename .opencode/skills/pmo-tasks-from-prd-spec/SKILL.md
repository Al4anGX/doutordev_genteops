---
name: pmo-tasks-from-prd-spec
description: Gerar/atualizar projects/<slug>/TASKS.md (milestones + kanban) a partir de PRD/SPEC, com estimativas em horas, dependências e Definition of Done.
compatibility: opencode
metadata:
  output: projects/<slug>/TASKS.md
---

## Objetivo
Transformar PRD/SPEC aprovados em um plano executável e rastreável.

## Entradas
- `projects/<slug>/PRD.md`
- `projects/<slug>/SPEC.md`
- (Opcional) `projects/<slug>/UIUX.md`

## Regras
- Não inventar requisitos fora do PRD.
- Quebrar em tarefas pequenas (ideal 1–6h).
- Incluir dependências e DoD por tarefa.

## Saída
- Atualizar/criar `projects/<slug>/TASKS.md` no formato híbrido (milestones + kanban).
