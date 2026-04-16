---
name: dev-debug-playbook
description: Playbook para investigar bugs: reproduzir, coletar evidência, isolar causa, validar correção e prevenir regressão.
compatibility: opencode
metadata:
  output: plano-de-debug
---

## Objetivo
Reduzir tempo de troubleshooting com um processo repetível.

## Passos
1) Reproduzir (passos + dados + ambiente)
2) Definir esperado vs atual
3) Coletar evidência (logs, stacktrace, requests, queries)
4) Isolar (binary search no fluxo, feature flags, mocks)
5) Hipótese → experimento → resultado
6) Fix
7) Teste de regressão

## Saída
- Checklist com o que já foi feito + próxima hipótese.
