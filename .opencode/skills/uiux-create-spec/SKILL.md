---
name: uiux-create-spec
description: Criar/atualizar projects/<slug>/UIUX.md a partir do PRD, com jornadas, mapa de telas, wireframes textuais, estados, validações, microcopy e acessibilidade.
compatibility: opencode
metadata:
  output: projects/<slug>/UIUX.md
---

## Objetivo
Gerar uma especificação de UI/UX completa e implementável em texto, alinhada ao PRD.

## Entradas
- `projects/<slug>/PRD.md`
- (Opcional) `projects/<slug>/SPEC.md` (restrições técnicas)

## Passos
1) Extrair usuários, objetivos, fluxos e critérios do PRD.
2) Definir jornadas (happy path) e edge cases.
3) Mapear telas e navegação.
4) Para cada tela: wireframe textual + estados + validações + mensagens.
5) Definir microcopy e tom.
6) Checklist mínimo de acessibilidade.
7) Finalizar com “O que precisa de aprovação”.

## Saída
- Atualizar/criar `projects/<slug>/UIUX.md`.
