---
name: arquiteto-adr-record
description: Registrar uma decisão técnica como ADR curta (decisão, contexto, opções, trade-offs) para ser incluída na SPEC/MEMORY.
compatibility: opencode
metadata:
  output: adr-curta
---

## Objetivo
Manter rastreabilidade de decisões técnicas importantes.

## Formato (ADR curta)
- **Título**: <decisão>
- **Contexto**: por que essa decisão existe
- **Decisão**: o que foi escolhido
- **Opções consideradas**: 2–3 bullets
- **Trade-offs**: prós/contras
- **Consequências**: impacto em dev/ops/risco
- **Status**: Proposed | Accepted | Superseded

## Regras
- Se estiver em "Proposed", pedir aprovação antes de marcar como "Accepted".
