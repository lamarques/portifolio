# Arquitetura inicial — v0.3.2

Estado: decisões principais aprovadas; G2 detalhado pendente. Sem autorização de implementação, merge ou deploy.

## Decisões

- ADR-001 aprovado: Vue 3 + Nuxt + TypeScript + SSG. Alternativas Vue + Vite SPA e React + Next.js static export; preferir Vue e HTML por rota. Fixar versões estáveis compatíveis e Node LTS no planejamento. Executar nuxt generate; publicar conteúdo de .output/public/. Gerar todas as rotas explicitamente; validar HTML completo, links, sitemap, metadados e acesso direto/reload sem JavaScript. Não usar fallback SPA para mascarar páginas ausentes.
- ADR-002 aprovado: templates Vue com HTML semântico e dados TypeScript tipados; Markdown apenas documentação. Validar IDs, slugs, locale, classificação, estado editorial e links. Somente projeção pública autorizada; entrevistas/evidências fora do GitHub público.
- ADR-003 destino definido, detalhes pendentes: rogerio.lamarques.digital; Locaweb; FTP em public_html/portifolio/. Preferir FTPS; FTP simples exige aceite explícito do risco. Credenciais restritas ao diretório e secrets de ambiente. Validar DNS, TLS, isolamento, 404 reais, headers, rollback e acesso. Nenhum teste FTP executado.
- ADR-004 aprovado: retirar PDF e rota de download do MVP, preservar RF-08 no histórico.
- ADR-005 diretriz aprovada, design proposto: português na raiz, inglês futuro /en/, locale e metadados próprios, sem traduções vazias, hreflang quando houver equivalentes.
- ADR-006 GitFlow e publicação manual aprovados, detalhes CI/CD propostos: lockfile, lint, typecheck, validação de conteúdo, testes unitários/componentes, geração estática, E2E, links, axe, Lighthouse e scans. workflow_dispatch para artefato versionado de commit/release autorizado; environment production com secrets e aprovação humana, sem bypass. Não executar deploy em PRs de forks. Backup isolado, upload, smoke HTTPS e rollback autorizado. FTP não é atômico; impedir alterações fora do diretório alvo.
- ADR-007 diretriz aprovada: minimalista, claro/escuro, responsivo, acessível; CSS custom properties e componentes compartilhados propostos; tokens e identidade a validar; respeitar movimento reduzido.
- ADR-008 segurança/confidencialidade: formalização pendente; cumprir PRD.
- ADR-009 aprovado: Vitest, Vue Test Utils, Nuxt Test Utils quando necessário, Playwright, axe-core, Lighthouse CI; ESLint, Prettier e TypeScript propostos como suporte. Priorizar requisitos/riscos, não percentual arbitrário de cobertura.
- ADR-010 versionamento e rollback: formalização pendente.

## Estrutura conceitual

app/pages/, app/layouts/, app/components/, app/assets/, app/content/ (narrativas e dados públicos por idioma); public/ (recursos autorizados); tests/ (unit, components, e2e); docs/ e .github/ (governança). Sem runtime Node em produção, backend ou banco.

## Referências

- https://nuxt.com/docs/4.x/getting-started/prerendering
- https://nuxt.com/docs/4.x/getting-started/testing
- https://nextjs.org/docs/app/guides/static-exports
- https://playwright.dev/docs/accessibility-testing

## Pendências

Aceite integral Charter/PRD, entrevistas, conteúdo, infraestrutura, regras efetivas de main, validação independente da proteção de develop, revisores, G2 e especificações aplicáveis. Nenhum código, dependência ou pipeline implementado.
