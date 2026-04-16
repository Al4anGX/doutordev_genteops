---
name: dev-supabase-read-schema
description: Padrão para consultar schema/tabelas/queries via Supabase MCP (read-only), garantindo segurança e rastreabilidade.
compatibility: opencode
metadata:
  tools: supabase_mcp
  output: resumo-de-schema
---

## Objetivo
Usar o Supabase MCP de forma consistente para entender o banco (sem executar ações destrutivas).

## Regras
- Preferir ferramentas de listagem (`list_tables`) antes de SQL.
- Se usar SQL, limitar a SELECT e explicar o porquê.
- Nunca acessar produção com dados sensíveis.

## Passos
1) Listar tabelas por schema.
2) Identificar tabelas relevantes e colunas (quando possível).
3) Se necessário, executar SELECTs mínimas para entender cardinalidade/valores.
4) Resumir achados e implicações para a feature.

## Saída
- Tabelas relevantes
- Campos principais
- Relacionamentos (inferidos)
- Riscos (RLS/PII/performance)
