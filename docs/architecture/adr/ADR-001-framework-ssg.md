# ADR-001 — Framework e SSG

**Estado:** aprovado em 04/12/2026; detalhes operacionais pendentes.

## Contexto

Portfólio orientado a conteúdo, indexável, rápido, com rotas compartilháveis e hospedagem por FTP sem runtime Node. Preferência por Vue ou React.

## Alternativas

- Vue + Vite SPA: menor complexidade inicial, sem HTML pré-renderizado por rota por padrão.
- React + Next.js static export: atende ao cenário, alternativa válida.
- Vue 3 + Nuxt: geração estática, roteamento por arquivos e integração de testes.

## Decisão

Vue 3 + Nuxt + TypeScript + SSG. Gerar com nuxt generate; publicar apenas .output/public/. Sem backend ou banco. Fixar versões estáveis compatíveis e Node LTS no planejamento.

## Consequências e validação

Gerar todas as rotas explicitamente; validar HTML completo, links, sitemap, metadados, acesso direto e reload, inclusive sem JS. Não mascarar páginas ausentes com fallback SPA. Controlar hidratação e scripts para atender performance. Build depende de Node, servidor não.

Referência: https://nuxt.com/docs/4.x/getting-started/prerendering. Não autoriza implementação, merge ou deploy.
