---
name: dev-test-add-minimum
description: Checklist para adicionar o mínimo de testes adequado por tipo de mudança (API, UI, regra de negócio, bugfix), com foco em regressão.
compatibility: opencode
metadata:
  output: checklist-de-testes
---

## Objetivo
Evitar regressões com um mínimo consistente de testes.

## Checklist por tipo
### Bugfix
- 1 teste que falha antes e passa depois
- Cobrir edge case do bug

### API/Backend
- Teste de contrato (request/response)
- Teste de permissão (authz) quando aplicável
- Teste de erro (400/401/403/404/409/500)

### Regra de negócio
- Casos: happy path + 1–2 exceções
- Validações/limites

### UI
- Smoke do fluxo
- Estados: loading/empty/error (quando relevantes)
- Validações de formulário

## Saída
- Recomendações objetivas do que testar e onde.
