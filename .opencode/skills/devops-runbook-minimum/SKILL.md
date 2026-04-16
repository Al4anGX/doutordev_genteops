---
name: devops-runbook-minimum
description: Gerar/atualizar projects/<slug>/RUNBOOK.md com runbook mínimo: saúde, logs, incidentes comuns, rollback e contatos/checkpoints.
compatibility: opencode
metadata:
  output: projects/<slug>/RUNBOOK.md
---

## Objetivo
Criar uma base de operação previsível para incidentes e rotina.

## Conteúdo mínimo
- Sinais de saúde (health checks, uptime)
- Onde ver logs/erros
- Incidentes comuns (500, latência, timeouts)
- Procedimentos (restart, rollback)
- Backups/restore (se aplicável)

## Saída
- Atualizar/criar `projects/<slug>/RUNBOOK.md`.
