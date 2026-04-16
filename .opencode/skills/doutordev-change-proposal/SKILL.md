---
name: doutordev-change-proposal
description: Gerar uma Change Proposal para alterar PRD/SPEC/TASKS, com motivo, diffs propostos, impacto, risco e pedido de aprovação explícita.
compatibility: opencode
metadata:
  output: proposta-de-mudanca
---

## Objetivo
Controlar mudanças de escopo/especificação com clareza e aprovação humana.

## Quando usar
- Quando alguém pedir para mudar `PRD.md`, `SPEC.md` ou `TASKS.md`.
- Quando surgir ambiguidade que exija alterar critérios/requisitos/arquitetura.

## Regras
- Não aplicar mudanças diretamente. Primeiro propor, depois aguardar **"aprovado"**.
- Diferenciar o que é **fato** (artefatos/usuário) do que é **suposição**.

## Estrutura da proposta
1) **Motivo** (por que mudar agora)
2) **O que muda** (lista objetiva)
3) **Impacto** (prazo, custo, risco, compatibilidade)
4) **Risco** (alta/média/baixa) + mitigação
5) **Alternativas consideradas** (opcional)
6) **Diff proposto** (trechos a inserir/remover por arquivo)
7) **Pedido de aprovação** (sim/não)
