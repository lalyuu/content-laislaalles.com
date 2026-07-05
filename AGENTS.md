# AGENTS.md — Instruções para Agentes

## Sobre o Repositório

Repositório de conteúdo headless para o site pessoal laislaalles.com. Os arquivos são consumidos por um frontend externo (Next.js ou similar) que importa os MDXs como dados.

## Estrutura de Conteúdo

- `projects/` — fichas de portfólio. Cada arquivo MDX contém frontmatter YAML com:
  - `title` — nome do projeto
  - `description` — resumo curto
  - `tags` — categorias (ex: `#Motion Design #UX Motion`)
  - `date` — data de publicação no formato `YYYY-MM-DD`
  - `image` (opcional) — raw URL do GitHub para imagem em `images/`
- `images/` — imagens usadas nos projetos. Referenciadas via `https://raw.githubusercontent.com/lalyuu/content-laislaalles.com/main/images/<arquivo>`.

## Regras para Agentes

1. **Commits** — nunca commit sem permissão explícita da usuária. Sempre perguntar antes.
2. **Novos conteúdos** — seguir o padrão de frontmatter dos arquivos existentes.
3. **MDX** — usar extensão `.mdx`. O corpo do arquivo pode conter JSX se necessário.
4. **Idioma** — conteúdos em português (pt-BR).
