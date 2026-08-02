# Site institucional da Scar Mídia

> Criado em 2026-08-01. Site em Astro — home institucional (hero, serviços,
> sobre, contato) + blog em Markdown. Objetivo: gerar leads de clínicas
> odontológicas e servir como portfólio da agência.

## Herda da raiz

Tom de voz, identidade visual (cores, fontes, logo) e contexto do negócio
vêm de `_memoria/` e `identidade/` na raiz do MazyOS. Não duplicar aqui —
ver `../CLAUDE.md`.

## Estrutura

- `src/pages/index.astro` — home (hero, serviços, sobre, formulário de contato)
- `src/layouts/Layout.astro` — layout global (header, footer, estilos, botão WhatsApp)
- `src/content/blog/*.md` — posts do blog (frontmatter: `title`, `description`, `date`, `draft`, `cover`)
- `src/content.config.ts` — schema da collection `blog`
- `public/img/posts/<slug>/` — imagens dos posts (carrossel copiado pela skill `/aprovar-post`)

## Identidade aplicada

- Fundo `#0c1428`, texto branco, destaque dourado `#d4af37` (definido nessa conversa — refletir em `identidade/design-guide.md` quando confirmado)
- Títulos em Noto Serif, corpo em Inter
- Logo em `public/logo.png`

## Pendências conhecidas

- Número de WhatsApp em `Layout.astro` é placeholder (`5500000000000`) — trocar pelo real
- Formulário de contato usa Netlify Forms (`data-netlify="true"`) — só funciona publicado no Netlify, não no `npm run dev`
- `post de exemplo` (`src/content/blog/exemplo-post.md`) é só teste do pipeline de `/aprovar-post` — apagar quando o primeiro post real for criado

## Rodando localmente

```
npm install
npm run dev       # http://localhost:4321
npm run build     # gera dist/ (checa antes de publicar)
```

## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)
