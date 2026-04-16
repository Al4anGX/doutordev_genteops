---
name: devops-ci-minimum
description: Definir pipeline mínimo de CI (lint/test/build) com gates e comandos de verificação para reduzir regressões.
compatibility: opencode
metadata:
  output: ci-recomendado
---

## Objetivo
Automatizar o básico para evitar regressões e falhas de build.

## Checklist
- Instalar deps
- Lint/format (se existir)
- Testes
- Build
- Cache de dependências
- Gates (falhar se lint/tests/build falhar)

## Saída
- Comandos e estrutura recomendada para CI (adaptar ao repo/stack).
