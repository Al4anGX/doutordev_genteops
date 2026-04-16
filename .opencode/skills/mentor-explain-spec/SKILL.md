---
name: mentor-explain-spec
description: Explicar uma SPEC por camadas (analogia → modelo mental → fluxo → onde quebra → debug) para um CEO/aprendiz.
compatibility: opencode
metadata:
  output: explicacao-da-spec
---

## Objetivo
Fazer o usuário entender a arquitetura e as decisões da SPEC com segurança para aprovar.

## Entradas
- `projects/<slug>/SPEC.md`
- (Opcional) `projects/<slug>/PRD.md` e `projects/<slug>/UIUX.md`

## Método (camadas)
1) Resumo (5 linhas)
2) Analogia
3) Modelo mental (como pensar)
4) Fluxo ponta a ponta (passos)
5) Onde costuma dar errado
6) Como testar/debbugar
7) Perguntas para validar entendimento
8) O que precisa de aprovação
