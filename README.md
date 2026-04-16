# DoutorDev AgentOps

Ecossistema multiagente para **planejar, implementar e governar** projetos com base em artefatos locais:

- `projects/<slug>/PRD.md`
- `projects/<slug>/SPEC.md`
- `projects/<slug>/TASKS.md`
- `projects/<slug>/MEMORY.md`

O foco é manter o desenvolvimento rastreável, com checkpoints de aprovação e humano no controle.

## Como o projeto funciona

O fluxo padrão segue este encadeamento:

1. **DoutorDev (maestro)** entende a demanda e orquestra os subagentes.
2. **PO** define/atualiza PRD.
3. **UI/UX** (quando necessário) define experiência e telas.
4. **Arquiteto** transforma PRD em SPEC técnica.
5. **PMO** converte SPEC em TASKS executáveis.
6. **Dev** implementa incrementalmente.
7. **QA** valida critérios e regressão.
8. **Auditor/Security/DevOps/DBA/Mentor** entram conforme necessidade.

## Quantos agentes existem hoje

Atualmente existem **13 agentes** em `.opencode/agents/`:

### Agentes primários

1. **doutordev** — orquestrador principal do ciclo de desenvolvimento (PRD → SPEC → TASKS → execução).
2. **agentops** — fundador/governança do ecossistema de agentes, prompts, skills, MCPs e estrutura.

### Subagentes especializados

3. **po** — discovery e criação de PRD com critérios de aceitação.
4. **arquiteto** — criação de SPEC técnica com decisões e trade-offs.
5. **pmo** — planejamento em milestones/kanban no `TASKS.md`.
6. **dev** — implementação incremental com validação e explicação didática.
7. **qa** — validação contra PRD e regressão, relatório em `QA.md`.
8. **auditor** — aderência entre PRD/SPEC/TASKS/QA, relatório em `AUDIT.md`.
9. **dba** — suporte consultivo em modelagem, migração, RLS e performance.
10. **uiux** — jornadas, wireframes textuais, microcopy e acessibilidade.
11. **devops** — deploy/infra/CI/CD/runbook (`DEPLOY.md` e `RUNBOOK.md`).
12. **security** — threat modeling leve e relatório de riscos em `SECURITY.md`.
13. **mentor** — explicação didática de PRD/SPEC/código para aprendizado.

## Estrutura principal do repositório

```text
.opencode/agents/   # definição dos agentes
.opencode/skills/   # skills reutilizáveis
prompts/            # prompts auxiliares
projects/           # projetos e artefatos por slug
AGENTS.md           # regras operacionais gerais
GOVERNANCE.md       # governança e anti-alucinação
WORKFLOWS.md        # fluxos padrão de execução
SKILLS.md           # catálogo de skills
MEMORY.md           # memória estrutural do ecossistema
opencode.json       # configuração principal
```

## Princípios de governança

- Reuso antes de criação
- Clareza antes de capacidade
- Mudanças com proposta + aprovação
- Artefatos locais como fonte de verdade

---

Se quiser, no próximo passo eu já deixo este diretório versionado no Git e preparo os comandos para push no seu repositório `Al4anGX/doutordev_genteops`.
