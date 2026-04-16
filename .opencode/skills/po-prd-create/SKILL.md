---
name: po-prd-create
description: Criar/atualizar projects/<slug>/PRD.md com template completo e critérios de aceitação testáveis, baseado na discovery e confirmações do usuário.
compatibility: opencode
metadata:
  output: projects/<slug>/PRD.md
---

## Objetivo
Gerar um PRD completo, claro e testável, com escopo fechado e suposições explícitas.

## Regras
- Se faltar informação crítica, não invente: marque SUPOSIÇÃO e pergunte.
- Não definir solução técnica detalhada (isso é SPEC).

## Template (PRD.md)
1) **Resumo executivo**
2) **Contexto e problema**
3) **Objetivos**
4) **Não-objetivos**
5) **Usuários/personas (ou JTBD)**
6) **Jornadas/fluxos** (quando aplicável)
7) **Escopo**
8) **Fora de escopo**
9) **Requisitos funcionais** (numerados)
10) **Requisitos não-funcionais**
11) **Critérios de aceitação** (testáveis)
12) **Métricas de sucesso** (opcional)
13) **Riscos / dependências / suposições**
14) **Perguntas em aberto**
15) **Aprovações necessárias**

## Saída
- Atualizar/criar `projects/<slug>/PRD.md`.
