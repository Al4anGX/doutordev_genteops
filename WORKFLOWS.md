# WORKFLOWS

Workflows padrão para execução com múltiplos agentes.

## 1) Nova feature (end-to-end)
1. **Maestro**: confirma objetivo, define projeto/slug, cria artefatos mínimos (se necessário).
2. **PO**: produz/atualiza `PRD.md`.
3. **Maestro**: checkpoint de aprovação do PRD.
4. **Arquiteto**: produz/atualiza `SPEC.md`.
5. **Maestro**: checkpoint de aprovação do SPEC.
6. **PMO**: produz/atualiza `TASKS.md` (sequência e dependências).
7. **Dev**: implementa por tarefas.
8. **QA**: valida contra PRD + regressão.
9. **Auditor** (opcional): valida aderência PRD/SPEC.

## 2) Bug
1. **Maestro**: define reprodução e impacto.
2. **Dev**: corrige.
3. **QA**: valida + adiciona teste quando aplicável.
4. **Maestro**: registra decisão/causa em `projects/<slug>/MEMORY.md`.

## 3) Mudança de escopo
1. **Maestro**: abre Change Proposal.
2. **PO/Arquiteto/PMO** conforme a natureza da mudança.
3. **Maestro**: aplica mudanças aprovadas nos artefatos.

## 4) Banco de dados (consultivo)
Gatilhos para acionar **DBA**:
- nova modelagem
- migrações
- performance
- RLS/políticas de acesso
