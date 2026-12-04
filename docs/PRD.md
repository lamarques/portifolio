# PRD — Portfólio Profissional de Engenharia e Arquitetura de Software

**ID:** PORT-PRD-001 | **Versão:** 0.3.2 | **Data:** 04/12/2026  
**Estado:** nove decisões principais aprovadas; aceite integral pendente. Vínculo: PORT-CHARTER-001.

## 1. Visão

Apresentar trajetória e estudos de caso aprofundáveis a recrutadores e profissionais técnicos, distinguindo responsabilidades individuais e coletivas, decisões, trade-offs e resultados sustentados. Posicionamento: Engenharia de Software, Arquitetura e Liderança Técnica; IA aplicada transversal, sem representar especialização não demonstrada.

## 2. Jornadas

- Recrutador: home → trajetória/competências → contato.
- Gestor: home → liderança → caso → contribuição e resultados → contato.
- Arquiteto/engenheiro: catálogo → contexto, alternativas, trade-offs, operação, evidências, aprendizados.
- Proprietário: editar conteúdo versionado → validar evidências → PR → revisão → aprovação explícita → publicação.

## 3. Arquitetura de informação proposta

| Rota | Conteúdo |
|---|---|
| / | Posicionamento, resumo e destaques |
| /sobre/ | Trajetória e abordagem profissional |
| /competencias/ | Competências contextualizadas |
| /estudos-de-caso/ | Catálogo aprovado |
| /estudos-de-caso/{slug}/ | Detalhe e evidências públicas |
| /lideranca/ | Liderança hands-on e mentoria |
| /contato/ | Canais autorizados |
| /formacao/ | Formação validada |
| /inteligencia-artificial/ | IA aplicada e laboratórios classificados |

Português inicial; inglês futuro sob /en/ como proposta de design. Nenhuma rota vazia publicada. Rotas são hipóteses, não implementação.

## 4. Requisitos funcionais e aceite

| ID | Prioridade | Requisito | Critério verificável |
|---|---|---|---|
| RF-01 | Must | Apresentação | Home exibe posicionamento, resumo e links aprovados para trajetória, casos e contato; navegação funciona |
| RF-02 | Must | Trajetória e formação | Datas, cargos, empregador/cliente e status acadêmico validados; inconsistências não publicadas |
| RF-03 | Must | Catálogo | Só casos aprovados; título, contexto e link único; rascunhos inacessíveis no build público |
| RF-04 | Must | Detalhe | Contexto, problema, papel individual, decisão, trade-offs, execução, resultado conhecido e aprendizados; lacunas omitidas ou explicitadas |
| RF-05 | Must | Competências | Contexto e classificação: profissional consolidada, profissional limitada, pessoal/laboratório, teórica; sem percentuais inventados |
| RF-06 | Must | Liderança | Exemplos autorizados de contribuição hands-on e liderança; escopo individual/coletivo separado |
| RF-07 | Must | Contato | Links aprovados válidos; sem dados pessoais não autorizados ou coleta no MVP |
| RF-08 | Retirado (aprovado) | PDF | Não integra aceite; ID reservado |
| RF-09 | Must | Governança editorial | Conteúdo versionado; build rejeita estados não publicados no conjunto público; metadados tipados e revisão de afirmações sensíveis |
| RF-10 | Should | i18n | Conteúdo e interface por locale; português correto; sem rota inglesa vazia |
| RF-11 | Should | Evidências próprias | Links autorizados para repositórios, ADRs ou exemplos; nenhum link fictício |
| RF-12 | Should | Navegação por tema | Categorias de engenharia, arquitetura, liderança e IA; links/filtros acessíveis quando necessários |
| RF-13 | Must | Tema claro/escuro | Alternância, preferência persistida e contraste em ambos |

Must obrigatório para release; Should desejável, não bloqueante salvo alteração aprovada.

## 5. Requisitos não funcionais

| ID | Dimensão | Meta/aceite proposto | Verificação |
|---|---|---|---|
| RNF-01 | Performance | Lighthouse mobile ≥90, mediana de 3 execuções por home e caso representativo; LCP laboratório ≤2,5 s e CLS ≤0,1 como metas adicionais | CI/homologação com versão, perfil e condições fixados |
| RNF-02 | Experiência real | LCP ≤2,5 s, INP ≤200 ms, CLS ≤0,1 no p75 por dispositivo quando houver amostra suficiente | Dados de campo; não bloqueia por falta de tráfego; sem alegar aprovação sem dados |
| RNF-03 | Acessibilidade | Objetivo WCAG 2.2 AA; zero violações críticas/graves automatizadas; teclado, foco, contraste, zoom, semântica, alternativas textuais e leitura manual | axe + checklist manual; automação isolada não comprova conformidade |
| RNF-04 | Responsividade | Sem sobreposição, corte ou scroll horizontal da página em 320/768/1024/1440 px, salvo componentes com rolagem própria acessível | Viewports e inspeção |
| RNF-05 | SEO | HTML indexável, títulos/descrições únicos, canonical, sitemap, robots, Open Graph e idioma corretos; staging não indexável | HTML e links; sem promessa de ranking |
| RNF-06 | Segurança | HTTPS; sem segredos/dados restritos; dependências avaliadas; headers compatíveis; zero vulnerabilidade crítica conhecida sem correção antes de release | Scan e revisão manual; smoke HTTPS |
| RNF-07 | Manutenibilidade | Build limpo reproduzível, lockfile, instruções, dados separados de layouts, componentes reutilizáveis; PRs | Checkout limpo e revisão |
| RNF-08 | Qualidade | Lint, validação conteúdo, testes regras/links, E2E, acessibilidade e build aprovados | Checks e relatórios |
| RNF-09 | Operabilidade | Deploy autorizado; versão identificável; rollback documentado e testado antes do release | Homologação e evidências |
| RNF-10 | Compatibilidade | Fluxos principais em versões estáveis atuais de Chromium, Firefox e Safari/WebKit; mobile representativo | Matriz definida no design; limitações documentadas |

Referências: https://www.w3.org/TR/WCAG22/ e https://web.dev/articles/vitals. Metas propostas, não medições.

## 6. Backlog de conteúdo

Três casos aprovados no MVP, abrangendo engenharia, arquitetura e IA quando autorizável, mais liderança resumida. Seis casos planejados. Identidades de clientes, detalhes, evidências e prioridades específicas ficam privadas até validação. Nenhum caso é aprovado por este documento.

## 7. Modelo editorial

Caso: ID, slug, locale, título, resumo, contexto público, período validado, tipo de experiência, contribuição pessoal/coletiva, restrições, decisões e alternativas, trade-offs, arquitetura conceitual, execução, validação, resultados, aprendizados, referências e estado.

Estados: rascunho → entrevista → validação factual → confidencialidade → aprovado para publicação → publicado → revisão/arquivamento. Aprovação do proprietário não substitui autorização de terceiros.

Registro privado: ID da afirmação, fonte, data, status, classificação de divulgação e responsável. Apenas projeção sanitizada aprovada no Git público. Diagramas com legenda “Representação arquitetural conceitual, elaborada para fins de portfólio; não reproduz a arquitetura interna da empresa”. Não publicar se o próprio contexto revelar informação protegida. Quantificação e resultados qualitativos exigem validação; não atribuir autoria exclusiva a entregas coletivas nem sugerir endosso de empresas.

## 8. Arquitetura aprovada

Vue 3 + Nuxt + TypeScript + SSG, templates Vue/HTML, dados estruturados TypeScript, CSS responsivo, JavaScript necessário. Sem backend, banco, autenticação, CMS, Kubernetes, Terraform ou PDF obrigatório. Alternativas e trade-offs em ARCHITECTURE-PROPOSAL.md e ADRs. Locaweb, FTP/FTPS, public_html/portifolio/, rogerio.lamarques.digital. DNS, HTTPS, isolamento, previews, rollback e controles pendentes.

## 9. SDD e pipeline

Requisito aprovado → especificação → ADR → tarefa → PR → testes/evidências → aceite → autorização de merge → autorização de deploy. Alterações exigem nova aprovação de impacto.

Rastreabilidade planejada: RF-03 → CT-003 (excluir rascunho); RF-13 → CT-THEME (alternância, persistência, contraste); RNF-03 → CT-A11Y; RNF-06 → CT-SEC. Nenhum teste executado nesta fase.

CI proposto: lint, validação de conteúdo, unitários, build, E2E, links, a11y, auditorias e revisão humana. Após merge autorizado, gerar artefato versionado e publicar apenas após autorização específica. Não disparar deploy automático por merge/push; previews também exigem autorização e não recebem conteúdo privado. Validar revisores e proteção de ambiente.

Definition of Ready/Done: ver CONTRIBUTING.md.

## 10. Critérios de release

RF Must e RNF bloqueantes atendidos; exceções somente por alteração formal, nunca confidencialidade. Três casos autorizados, incluindo IA se possível; liderança, trajetória, formação e IA validadas. Zero conteúdo privado ou rascunho editorial em build e histórico público. Testes, proteção de PR, rollback, DNS, HTTPS e smoke test verificados. Publicação explicitamente autorizada.

## 11. Questões abertas

Aceite integral Charter/PRD e critérios G0; entrevistas e evidências G1; canais públicos; hospedagem, protocolo, revisores e regras de proteção; modelo de conteúdo, ADRs restantes, design e testes G2. Main ruleset ativo com alvo padrão conforme captura anterior; opções não auditadas. Develop criada e proteção informada pelo proprietário. Nenhuma autorização de implementação, merge ou deploy.
