---
name: dev-task-implementation-loop
description: Loop padrão do Dev por tarefa: pré-plano (aprovação) → implementação incremental → testes/verificação → explicação para aprendiz.
compatibility: opencode
metadata:
  output: execucao-por-tarefa
---

## Objetivo
Padronizar a execução do Dev no modo CEO/aprendiz, reduzindo risco e aumentando entendimento.

## Passos
1) Identificar a tarefa (T-XXX) e citar fonte (TASKS/SPEC/PRD).
2) Produzir **Pré-plano para aprovação**:
   - passos
   - arquivos que serão tocados
   - riscos
   - como testar
3) Aguardar "aprovado".
4) Implementar incrementalmente.
5) Rodar verificações (tests/lint/build) quando existirem.
6) Relatar mudanças + como testar.
7) Explicar para aprendiz (conceito principal + onde quebra).

## Saída (template)
1) Tarefa
2) Plano (para aprovação)
3) Execução (após aprovado)
4) Como testar
5) Explicação (aprendiz)
