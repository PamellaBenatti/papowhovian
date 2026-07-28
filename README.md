# Papo Whovian

Site estático gerado com [Hugo](https://gohugo.io), hospedado no GitHub Pages.

**URL:** https://pamellabenaatti.github.io/papowhovian/

## Rodando localmente

```bash
hugo server
```

Acesse em `http://localhost:1313`.

## Estrutura

```
content/
  posts/       → artigos do blog (.md)
  pages/       → páginas estáticas (contato, quem somos, etc.)
layouts/       → templates HTML
static/
  css/         → estilos (main.css)
  images/      → imagens dos posts e páginas
config/_default/
  hugo.toml    → configurações do site
```

## Publicar um post

1. Crie um arquivo `.md` em `content/posts/` — o nome vira o slug da URL
2. Copie o frontmatter de um post existente e ajuste os campos
3. Escreva o conteúdo em Markdown abaixo do `---`
4. Commit e push na `main` — o GitHub Actions publica automaticamente

### Frontmatter

```yaml
---
title: "Título do post"
date: 2024-01-01T00:00:00
author: "Pamella Benatti"
authorSlug: "pamella-benatti"
categories: ["DW News"]
tags: ["doctor-who"]
slug: "titulo-do-post"
thumbnail: "/images/posts/imagem.jpg"
thumbnailAlt: "Descrição da imagem"
excerpt: "Resumo que aparece na listagem."
draft: false
---
```

### Incorporar vídeo do YouTube

```
{{< youtube ID_DO_VIDEO >}}
```

O ID é a parte após `?v=` na URL do YouTube. Ex: `youtube.com/watch?v=abc123` → ID é `abc123`.

## Deploy

Todo push na branch `main` dispara o GitHub Actions (`.github/workflows/hugo.yml`) que builda e publica no GitHub Pages automaticamente.

## Formulário de contato

Gerenciado pelo [Formspree](https://formspree.io). Respostas chegam por e-mail.

## Remigrar conteúdo do WordPress

Caso precise buscar o conteúdo atualizado do WordPress:

```powershell
powershell -File scripts/extract-wp-content.ps1
```

Isso sobrescreve os arquivos em `content/` com o conteúdo atual de `papowhovian.com.br`.
