---
name: dba-migration-plan
description: Template de migração segura (passos, risco, validação e rollback) para mudanças de schema/dados.
compatibility: opencode
metadata:
  output: plano-de-migracao
---

## Objetivo
Planejar mudanças de banco com controle de risco e rollback.

## Checklist (migração segura)
- Objetivo da migração
- Pré-requisitos (backup, feature flag, janela)
- Passos (ordem exata)
- Migração forward (DDL/DML)
- Validação (queries para checar consistência)
- Rollback (como reverter)
- Impacto (locks, tempo, compatibilidade)
- Observabilidade (logs/alertas durante execução)

## Saída
- Plano pronto para colar no SPEC/MEMORY/TASKS.
