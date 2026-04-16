---
name: doutordev-project-bootstrap
description: Criar a estrutura padrão de um novo projeto em projects/<slug>/ com templates (PRD/UIUX/SPEC/TASKS/MEMORY) após confirmação do usuário.
compatibility: opencode
metadata:
  output: projects/<slug>/{PRD,UIUX,SPEC,TASKS,MEMORY}.md
---

## Objetivo
Inicializar um projeto com a estrutura padrão governada por arquivos locais.

## Regras
- **Sempre pedir aprovação** antes de criar pastas/arquivos.
- Perguntar **nome do projeto** e sugerir um **slug** (pasta-safe) e confirmar.
- Não inventar conteúdo do projeto: criar templates mínimos com seções e placeholders.

## Passos
1) Perguntar: nome do projeto (humano) e sugerir slug (kebab-case).
2) Mostrar exatamente o que será criado em `projects/<slug>/`.
3) Após aprovação, criar:
   - `projects/<slug>/PRD.md`
   - `projects/<slug>/UIUX.md`
   - `projects/<slug>/SPEC.md`
   - `projects/<slug>/TASKS.md`
   - `projects/<slug>/MEMORY.md`
4) Preencher cada arquivo com template mínimo (sem assumir requisitos).

## Templates sugeridos (mínimos)
### PRD.md
- Resumo executivo
- Contexto e problema
- Objetivos / não-objetivos
- Escopo / fora de escopo
- Requisitos
- Critérios de aceitação
- Riscos / dependências / suposições
- Perguntas em aberto

### UIUX.md
- Resumo
- Jornadas
- Mapa de telas
- Wireframes textuais
- Estados/validações/microcopy
- Acessibilidade
- O que precisa de aprovação

### SPEC.md
- Visão geral
- Arquitetura (Mermaid)
- ADRs
- Dados
- Contratos/APIs
- Observabilidade
- Segurança
- Rollout
- Checklists Dev/QA

### TASKS.md
- Resumo (refs ao PRD/SPEC)
- Milestones (M1...)
- Kanban por milestone (To do/Doing/Done)
- Checkpoints

### MEMORY.md
- Decisões
- Mudanças aprovadas
- Incidentes/aprendizados
