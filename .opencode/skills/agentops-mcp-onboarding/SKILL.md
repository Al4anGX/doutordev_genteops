---
name: agentops-mcp-onboarding
description: Checklist para integrar um MCP com segurança: escopo, permissões, múltiplas contas, testes e rollback.
compatibility: opencode
metadata:
  output: checklist-mcp
---

## Objetivo
Evitar configurações inseguras e garantir que MCPs sejam previsíveis e auditáveis.

## Checklist
- Qual problema o MCP resolve? (evitar adicionar por "curiosidade")
- Fonte de verdade continua em arquivos locais?
- Escopo (project_ref / read_only / features) quando aplicável
- Permissões em `opencode.json` (allow/ask/deny) e padrões por skill/tool
- Multi-conta (nomes distintos por servidor) quando aplicável
- Testes: `opencode mcp list`, `opencode mcp auth`, teste de tool mínima
- Riscos: dados sensíveis, produção, prompt injection
