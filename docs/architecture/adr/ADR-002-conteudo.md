# ADR-002 — Conteúdo

**Estado:** aprovado em 04/12/2026.

## Contexto

Conteúdo editorial versionado, estruturado, acessível e de baixo custo operacional. O proprietário prefere HTML, sem necessidade de processamento Markdown no produto.

## Decisão

Narrativas em templates Vue com HTML semântico; dados repetíveis e metadados em TypeScript tipado. Layouts e componentes compartilhados. Markdown apenas documentação; sem processador Markdown ou CMS no MVP.

## Consequências e validação

Validar IDs, slugs, locale, classificação, estado editorial e links. Gerar rotas exclusivamente do inventário público autorizado. Entrevistas, rascunhos privados e evidências fora de qualquer branch, issue ou PR público. Diagramas conceituais identificados. Edição exige mudança versionada e revisão; modelo detalhado e critérios em PRD.

Não autoriza publicação de casos, implementação, merge ou deploy.
