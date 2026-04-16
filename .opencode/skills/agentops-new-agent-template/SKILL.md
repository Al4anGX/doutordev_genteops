---
name: agentops-new-agent-template
description: Criar um novo agente (markdown) com padrão de governança: papel, limites, ferramentas, formato de saída e checkpoints.
compatibility: opencode
metadata:
  output: .opencode/agents/<agent>.md
---

## Objetivo
Padronizar criação de agentes para evitar sobreposição e deriva.

## Checklist
- Nome do agente + description
- mode: primary/subagent
- Tools/permissões mínimas necessárias
- Limites explícitos (o que NÃO faz)
- Entradas/saídas e formato de resposta
- Regras de governança (ask/approval, Change Proposal)
