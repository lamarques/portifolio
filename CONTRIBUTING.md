# Governança de contribuição

GitFlow e SDD aprovados. O aceite integral do Charter/PRD, detalhes arquiteturais e início da implementação continuam sujeitos aos gates.

## GitFlow

- main: versões estáveis; develop: integração.
- docs/*, feature/* e bugfix/* partem de develop e retornam por PR.
- release/* parte de develop e integra main e develop por PR.
- hotfix/* parte de main e integra ambas por PR.
- Não fazer commits diretos nas branches permanentes após bootstrap (08c703cb204680d1b2c763f1a092ef001cdad8eb).
- Conventional Commits: docs, feat, fix, test, chore, ci, refactor etc.; tags SemVer para releases autorizadas; merge commit proposto para preservar o histórico.
- Revisão humana independente obrigatória; nunca contornar proteção. Main com ruleset ativo direcionado à branch padrão; regras específicas ainda não verificadas independentemente. Proteção de develop confirmada pelo proprietário, sem auditoria independente das opções.
- Merge e deploy exigem autorizações explícitas e independentes. Nenhum deploy automático por merge, push ou tag.

## SDD e qualidade

Requisito aceito → especificação e critérios → design/ADR → plano → implementação → evidências → PR → revisão → merge autorizado → deploy autorizado.

Definition of Ready: requisito aceito, critérios testáveis, dependências e riscos identificados.
Definition of Done: critérios atendidos com evidências, checks verdes aplicáveis, documentação atualizada, revisão humana e conteúdo aprovado.

## Confidencialidade

Não versionar dados pessoais não autorizados, código corporativo, segredos, evidências privadas ou rascunhos de casos. Verificar diff e histórico antes de qualquer push, inclusive conteúdo de issues e PRs. Remover do build não remove do histórico Git. Não inventar resultados, experiências ou métricas.
