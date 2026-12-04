# Registro de decisões — 04/12/2026

## Validação v0.2.0 e v0.3.0

| Tema | v0.2.0 | Decisão final |
|---|---|---|
| Framework | Revisar; Vue ou React | Vue 3 + Nuxt + TypeScript + SSG aprovado |
| Interface | Aprovado | Minimalista claro/escuro |
| Conteúdo | Revisar; HTML | Templates Vue/HTML e TypeScript; Markdown apenas documental, aprovado |
| Arquitetura | Aprovado | Estática sem backend ou banco |
| Exportação | Revisar; PDF desnecessário | Retirar PDF obrigatório, aprovado |
| Internacionalização | Aprovado | Português inicial, inglês futuro |
| Qualidade | Revisar; Jest conhecido | Vitest, Vue Test Utils, Nuxt Test Utils quando necessário, Playwright, axe-core e Lighthouse CI, aprovado |
| Publicação | Aprovado | GitHub Actions manual; FTP/FTPS |
| MVP | Aprovado | Três casos, trajetória, liderança, formação e IA |

As quatro revisões foram aprovadas expressamente em 04/12/2026, sem observações. GitFlow aprovado anteriormente. Aceite integral Charter/PRD e detalhes de G2 permanecem pendentes.

## Governança

Bootstrap main concluído. Ruleset main ativo e direcionado à branch padrão conforme captura; regras individuais ainda não auditadas. Develop criada a partir de main; proteção confirmada pelo proprietário em 04/12/2026, sem auditoria independente.

## Revisão documental v0.3.2

Consolidação da v0.3.1 para o primeiro PR público. ADRs separados sem duplicação de seções; status de develop atualizado; AGENTS.md incluído para explicitar as regras de agentes. Nenhuma mudança de decisão aprovada. Abertura do PR documental autorizada; não autoriza merge, deploy ou início automático da implementação.
