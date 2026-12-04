# ADR-009 — Qualidade

**Estado:** aprovado em 04/12/2026; execução detalhada pendente.

## Contexto

Validar requisitos funcionais e não funcionais sem duplicar frameworks de teste. Jest é alternativa conhecida pelo proprietário.

## Decisão

- Vitest: unidades; Vue Test Utils: componentes; Nuxt Test Utils quando depender do ambiente Nuxt. Não manter Jest simultaneamente.
- Playwright: E2E sobre artefato estático, navegação, rotas diretas, mobile, tema e links.
- axe-core: acessibilidade automatizada, complementada por avaliação manual.
- Lighthouse CI: performance e SEO.
- ESLint, Prettier, TypeScript: ferramentas de apoio propostas.

## Consequências

Priorizar riscos e critérios do PRD, não cobertura arbitrária. Fixar versões, matriz e critérios por teste na especificação técnica; checks obrigatórios após disponibilidade de CI. Automação isolada não comprova WCAG. Nenhum teste de aplicação executado nesta fase.

Referências: https://nuxt.com/docs/4.x/getting-started/testing e https://playwright.dev/docs/accessibility-testing. Não autoriza implementação, merge ou deploy.
