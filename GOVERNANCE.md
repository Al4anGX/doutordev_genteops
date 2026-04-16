# GOVERNANCE

Este documento define a governança do ecossistema (agentes, artefatos e mudanças) para reduzir alucinação, evitar deriva de escopo e manter rastreabilidade.

## Princípios
- **Humano no controle**: mudanças relevantes exigem aprovação explícita.
- **Artefatos como fonte de verdade**: PRD/SPEC/TASKS/MEMORY são a referência. Se não está documentado, é suposição.
- **Mudança controlada**: qualquer alteração em escopo ou especificação passa por proposta.

## Estrutura de projeto (padrão)
- Todo projeto vive em `projects/<slug>/`.
- Artefatos mínimos por projeto:
  - `PRD.md` — o quê/por quê, critérios de aceitação.
  - `SPEC.md` — como (design técnico), decisões, trade-offs.
  - `TASKS.md` — plano executável e status.
  - `MEMORY.md` — decisões e histórico do projeto.

## Política anti-alucinação
- Agentes devem **citar** o artefato base (ex.: “conforme PRD seção X”).
- Quando houver ambiguidade, **pergunte** antes.
- Se precisar assumir algo, marque como **SUPOSIÇÃO** e peça confirmação.

## Change Proposal (obrigatório)
Qualquer mudança em PRD/SPEC/TASKS requer:
1) Motivo
2) O que muda
3) Impacto e risco
4) Aprovação explícita do usuário

## Checkpoints obrigatórios
- Aprovação de PRD (critérios de aceitação)
- Congelamento de arquitetura (SPEC)
- Migrações/alterações de dados e permissões
- Deploy fora de ambiente dev

## Integrações externas
- MCPs (ex.: Notion/Supabase) são ferramentas, não “fonte de verdade”.
- Por padrão, o ecossistema opera com **arquivos locais**. Usar Notion só quando solicitado.
