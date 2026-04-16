---
name: doutordev-project-status
description: Gerar status do projeto a partir de projects/<slug>/ (artefatos existentes, lacunas, próximos checkpoints e próximo passo recomendado).
compatibility: opencode
metadata:
  output: status-do-projeto
---

## Objetivo
Dar uma visão rápida e governada do estado do projeto.

## Passos
1) Identificar o `projects/<slug>/` alvo (perguntar se houver mais de um).
2) Verificar presença e última edição dos artefatos:
   - PRD.md, UIUX.md, SPEC.md, TASKS.md, MEMORY.md
   - (se existirem) QA.md, AUDIT.md, SECURITY.md, DEPLOY.md, RUNBOOK.md
3) Resumir:
   - o que está definido (e onde)
   - o que está faltando
   - o que está bloqueado
   - próximos checkpoints (aprovação PRD/UIUX/SPEC, migração, deploy)
4) Recomendar o **próximo passo** (qual subagente chamar).

## Saída (formato sugerido)
- **Projeto**: nome/slug
- **Artefatos**: lista com ✅/⚠️/❌
- **Progresso**: milestone atual (se TASKS existir)
- **Riscos/Bloqueios**: bullets
- **Próximo checkpoint**
- **Próxima ação recomendada**
