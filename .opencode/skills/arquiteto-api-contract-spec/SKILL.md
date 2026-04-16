---
name: arquiteto-api-contract-spec
description: Padronizar contratos de API (endpoints, payloads, erros, idempotência) e inserir na SPEC.
compatibility: opencode
metadata:
  output: secao-de-contratos
---

## Objetivo
Evitar inconsistência entre endpoints e facilitar implementação/testes.

## Checklist por endpoint
- Método e rota
- Auth (quem pode)
- Request: schema + exemplos
- Response: schema + exemplos
- Erros (códigos e mensagens)
- Idempotência (quando aplicável)
- Rate limiting (quando relevante)
- Observabilidade (eventos/logs)

## Saída
- Seção pronta para colar no `SPEC.md`.
