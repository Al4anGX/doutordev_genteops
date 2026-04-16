# MEMORY

Memória estrutural do ecossistema (alto nível). Este arquivo deve registrar decisões que afetam como o sistema trabalha.

## 2026-04-02
- Decidido: usar governança baseada em arquivos locais por projeto (`projects/<slug>/PRD.md`, `SPEC.md`, `TASKS.md`, `MEMORY.md`).
- Decidido: Maestro opera em **modo consultivo** e deve **perguntar antes** quando houver ambiguidade.
- Configurado: MCP Notion (remote) e MCP Supabase (remote, project-scoped, read_only, features=database,docs).
- Criadas skills locais em `.opencode/skills/`: `internet-research` e `read-web-page`.
