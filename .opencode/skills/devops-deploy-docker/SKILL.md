---
name: devops-deploy-docker
description: Gerar/atualizar projects/<slug>/DEPLOY.md com template Docker/Docker Compose (build, env, volumes, healthchecks) e rollback.
compatibility: opencode
metadata:
  output: projects/<slug>/DEPLOY.md
---

## Objetivo
Padronizar deploy/execução via Docker com boas práticas.

## Conteúdo mínimo
- Dockerfile (multi-stage quando fizer sentido)
- docker-compose (services, networks, volumes)
- Env vars e secrets (como injetar)
- Healthchecks
- Logs
- Atualização/rollback

## Saída
- Atualizar/criar `projects/<slug>/DEPLOY.md` com seção "Docker".
