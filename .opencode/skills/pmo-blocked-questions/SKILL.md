---
name: pmo-blocked-questions
description: Identificar informações faltantes (blocked), gerar perguntas priorizadas e orientar como marcar tarefas como BLOCKED sem inventar requisitos.
compatibility: opencode
metadata:
  output: perguntas-e-bloqueios
---

## Objetivo
Evitar que o plano avance baseado em suposições não confirmadas.

## Checklist de bloqueios comuns
- Critérios de aceitação não definidos
- Fluxo de UI indefinido (telas/estados)
- Dependência externa sem contrato
- Dados/modelagem indefinidos
- Regras de permissão/roles indefinidas

## Saída
- Perguntas priorizadas (curtas)
- Lista de tarefas marcadas como `BLOCKED` com motivo e dependência de resposta
