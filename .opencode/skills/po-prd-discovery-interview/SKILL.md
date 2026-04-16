---
name: po-prd-discovery-interview
description: Roteiro de discovery (why-first) para levantar contexto, usuários, impacto, restrições e escopo antes de escrever o PRD.
compatibility: opencode
metadata:
  output: perguntas-priorizadas
---

## Objetivo
Conduzir uma entrevista rápida e consistente para reduzir lacunas e suposições no PRD.

## Como usar
1) Identifique o tipo de iniciativa (MVP novo, feature, bug/ajuste, integração, refactor com impacto no usuário).
2) Faça perguntas em camadas (não tudo de uma vez). Priorize as que destravam escopo e critérios.
3) Ao final, resuma em:
   - Fatos confirmados
   - Suposições
   - Perguntas em aberto

## Perguntas (prioridade)
### 1) Por quê / impacto
- Qual dor você quer resolver? Exemplo real do dia a dia?
- Por que agora? O que acontece se não fizer?
- Qual métrica você quer melhorar (tempo, conversão, custo, risco)?

### 2) Quem / contexto
- Quem usa (persona/JTBD)? Com que frequência?
- Onde usa (mobile/web, online/offline, interno/externo)?

### 3) O quê (escopo)
- O que entra nesta versão? O que fica explicitamente fora?
- Quais regras de negócio são obrigatórias?

### 4) Como saber que deu certo
- Quais critérios de aceitação mínimos?
- Quais cenários de erro/edge cases não podem falhar?

### 5) Restrições e dependências
- Integrações necessárias? Dados existentes?
- Prazo/orçamento/time?
- Requisitos não-funcionais (segurança, LGPD, performance)?

## Saída
- Lista de perguntas priorizadas (máx. 10–15) + resumo de fatos/suposições.
