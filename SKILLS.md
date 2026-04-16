# SKILLS

Catálogo das skills do projeto e quando usar.

## Skills disponíveis

### `internet-research`
- Quando usar: descoberta/pesquisa na web, confirmação de informações atuais.
- Ferramentas: `websearch` (pode exigir aprovação), `webfetch`.

### `read-web-page`
- Quando usar: você já tem a URL e quer extrair o essencial.
- Ferramenta: `webfetch`.

### `uiux-create-spec`
- Quando usar: gerar/atualizar `projects/<slug>/UIUX.md` a partir do PRD.

### `uiux-wireframe`
- Quando usar: detalhar 1 tela/fluxo (wireframe textual + estados + validações + microcopy).

### `uiux-heuristic-review`
- Quando usar: revisar UX (heurísticas + acessibilidade) e listar melhorias priorizadas.

### `uiux-microcopy`
- Quando usar: definir tom e microcopy consistente (erros/vazios/sucesso/labels).

### `doutordev-project-bootstrap`
- Quando usar: inicializar `projects/<slug>/` com templates padrão (PRD/UIUX/SPEC/TASKS/MEMORY) após aprovação.

### `doutordev-change-proposal`
- Quando usar: propor mudanças controladas em PRD/SPEC/TASKS (motivo, impacto, risco, diff) e pedir aprovação.

### `doutordev-project-status`
- Quando usar: gerar status do projeto a partir dos artefatos em `projects/<slug>/` (lacunas, checkpoints, próximo passo).

### `po-prd-discovery-interview`
- Quando usar: conduzir discovery (why-first) e levantar perguntas priorizadas antes do PRD.

### `po-prd-create`
- Quando usar: criar/atualizar `projects/<slug>/PRD.md` com template completo.

### `po-acceptance-criteria-generator`
- Quando usar: converter requisitos em critérios de aceitação testáveis (Given/When/Then) + checklist.

### `arquiteto-spec-create`
- Quando usar: criar/atualizar `projects/<slug>/SPEC.md` (arquitetura, decisões, trade-offs e Mermaid) a partir do PRD/UIUX.

### `arquiteto-adr-record`
- Quando usar: registrar uma ADR curta (decisão, opções, trade-offs) para rastreabilidade.

### `arquiteto-api-contract-spec`
- Quando usar: padronizar contratos de API (endpoints, payloads, erros, idempotência) para incluir na SPEC.

### `arquiteto-data-model-outline`
- Quando usar: desenhar seção de dados (tabelas, índices, migrações, RLS) para incluir na SPEC.

### `pmo-tasks-from-prd-spec`
- Quando usar: gerar/atualizar `projects/<slug>/TASKS.md` (milestones+kanban) com horas, dependências e DoD a partir de PRD/SPEC.

### `pmo-milestone-planning`
- Quando usar: quebrar projeto em marcos (milestones) com total de horas e riscos.

### `pmo-blocked-questions`
- Quando usar: levantar perguntas e marcar itens como BLOCKED quando faltar informação crítica.

### `dev-task-implementation-loop`
- Quando usar: padronizar execução do Dev (pré-plano → aprovação → execução → testes → explicação).

### `dev-test-add-minimum`
- Quando usar: definir mínimo de testes por tipo de mudança para reduzir regressão.

### `dev-debug-playbook`
- Quando usar: investigar bugs com processo repetível (evidência, hipótese, isolamento, fix, regressão).

### `dev-supabase-read-schema`
- Quando usar: consultar schema/tabelas/queries via Supabase MCP (read-only) de forma consistente.

### `qa-qa-report`
- Quando usar: padronizar criação/atualização de `projects/<slug>/QA.md` (checklist, bugs, riscos, automação).

### `qa-regression-matrix`
- Quando usar: montar matriz de regressão (mudança → áreas impactadas → testes) e registrar no QA.

### `qa-bug-template`
- Quando usar: registrar bug com template acionável (severidade, repro, esperado vs atual, evidência).

### `auditor-audit-traceability-matrix`
- Quando usar: montar matriz PRD (ACs) → evidências (TASKS/QA/implementação) para incluir no `AUDIT.md`.

### `auditor-scope-drift-check`
- Quando usar: checklist para detectar deriva (fora de escopo, sem fonte, decisão sem ADR, mudança não aprovada).

### `devops-deploy-vercel`
- Quando usar: padronizar deploy na Vercel e documentar em `projects/<slug>/DEPLOY.md`.

### `devops-deploy-docker`
- Quando usar: padronizar deploy/execução com Docker e documentar em `projects/<slug>/DEPLOY.md`.

### `devops-runbook-minimum`
- Quando usar: gerar/atualizar `projects/<slug>/RUNBOOK.md` com runbook mínimo.

### `devops-ci-minimum`
- Quando usar: definir pipeline mínimo de CI (lint/test/build) + gates.

### `dba-migration-plan`
- Quando usar: planejar migração segura (passos, validação, risco, rollback).

### `dba-rls-review`
- Quando usar: revisar RLS por tabela/ação e apontar gaps.

### `dba-index-review`
- Quando usar: revisar índices e performance e recomendar melhorias.

### `mentor-explain-spec`
- Quando usar: explicar a SPEC por camadas para facilitar entendimento e aprovação.

### `mentor-explain-code-change`
- Quando usar: explicar uma mudança de código/feature implementada e como testar/debbugar.

### `mentor-learning-path`
- Quando usar: gerar trilha de estudo baseada no projeto atual.

### `agentops-new-agent-template`
- Quando usar: padronizar criação de novos agentes (governança, limites, ferramentas).

### `agentops-new-skill-template`
- Quando usar: padronizar criação de novas skills.

### `agentops-mcp-onboarding`
- Quando usar: checklist para integrar MCP com segurança e permissões.

## Observação sobre MCPs
- Este projeto pode ter MCPs configurados em `opencode.json`.
- MCPs são úteis para execução (ex.: listar tabelas no Supabase), mas a fonte de verdade do plano/escopo deve permanecer nos artefatos locais em `projects/<slug>/`.
