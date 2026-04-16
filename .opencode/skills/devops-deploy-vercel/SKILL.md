---
name: devops-deploy-vercel
description: Gerar/atualizar projects/<slug>/DEPLOY.md com template Vercel-first (env vars, build, domains, preview/prod) e rollback.
compatibility: opencode
metadata:
  output: projects/<slug>/DEPLOY.md
---

## Objetivo
Padronizar deploy na Vercel com clareza e segurança.

## Conteúdo mínimo
- Projeto/ambientes (Preview vs Production)
- Variáveis de ambiente (nome, descrição, origem)
- Build settings (framework, build command, output)
- Domains/redirects (quando aplicável)
- Migrations/seed (se aplicável)
- Rollback (como reverter)

## Saída
- Atualizar/criar `projects/<slug>/DEPLOY.md` com seção "Vercel".
