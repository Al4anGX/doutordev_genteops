---
name: internet-research
description: Pesquise na internet (discovery) e produza uma síntese com fontes e links verificados.
compatibility: opencode
metadata:
  tools: websearch, webfetch
  output: resumo-com-fontes
---

## Objetivo
Encontrar informações atuais e confiáveis na internet, comparar fontes, e entregar uma síntese curta com links e trechos relevantes.

## Quando usar
- Quando você precisa descobrir *quais* páginas/fontes são relevantes para um tema.
- Quando precisa de informações pós-cutoff ou confirmar detalhes (versões, APIs, datas, políticas, preços).

## Como executar (workflow)
1) **Clarifique o objetivo** (se necessário): o que precisa ser respondido, escopo, idioma, região, período, nível de detalhe.
2) **Descoberta com `websearch`**:
   - Gere 5–10 resultados e priorize: docs oficiais, repositórios oficiais, RFCs, changelogs, posts técnicos com referências.
   - Evite fontes duplicadas/SEO e desconfie de conteúdo sem data/autor.
3) **Leitura com `webfetch`** (top 2–5 links):
   - Extraia pontos-chave, números, passos e limitações.
   - Capture **URL** e **contexto** (título, seção, data quando houver).
4) **Validação cruzada**:
   - Se a afirmação for crítica, confirme em pelo menos 2 fontes (ou 1 fonte oficial).
5) **Entrega**:
   - Responda em bullets curtos.
   - Inclua uma seção **Fontes** com links.
   - Se houver conflito entre fontes, explique a divergência e qual fonte é mais confiável.

## Regras
- Não invente: se não encontrou, diga “não localizei” e peça um caminho alternativo.
- Não cite “memória” como fonte; sempre ancore em URLs.
- Prefira conteúdo oficial/primário.

## Formato sugerido de saída
- **Resumo**: 3–7 bullets
- **Detalhes** (opcional): passos/exemplos
- **Fontes**: lista de URLs
