---
name: read-web-page
description: Leia uma URL específica (retrieval) e extraia o que importa em formato resumido e citável.
compatibility: opencode
metadata:
  tools: webfetch
  output: extracao-com-fontes
---

## Objetivo
Buscar e ler uma página específica e retornar: pontos principais, seções relevantes, e trechos curtos (quando necessário) com o link.

## Quando usar
- Quando você já tem a URL e precisa **entender/extraír** conteúdo dela.
- Para ler documentação, changelog, issue/PR, blog post técnico, spec.

## Como executar (workflow)
1) Use `webfetch` com a URL fornecida.
2) Identifique:
   - Título e propósito da página
   - Seções que respondem à pergunta do usuário
   - Requisitos/limitações/versões citadas
3) Extraia **apenas o necessário**:
   - Preferir bullets e referências por seção
   - Se citar texto, use trechos curtos e indique a seção/contexto
4) Se a página for longa:
   - Foque nas seções relevantes
   - Peça ao usuário qual parte priorizar, se houver ambiguidade

## Regras
- Sempre incluir a **URL** na resposta (em “Fonte”).
- Se o acesso falhar ou o conteúdo vier incompleto, reporte o problema e proponha alternativas (ou peça outra URL).

## Formato sugerido de saída
- **O que a página diz**: bullets
- **Pontos de atenção**: bullets (opcional)
- **Fonte**: URL
