# Project Charter — Portfólio Profissional

**ID:** PORT-CHARTER-001 | **Versão:** 0.3.2 | **Data:** 04/12/2026  
**Estado:** revisão pública proposta; nove decisões principais aprovadas; aceite integral pendente. Não autoriza implementação, merge ou deploy.

## 1. Propósito e justificativa

Criar um ativo digital profissional permanente, independente de processos seletivos específicos, demonstrando engenharia e arquitetura de software, liderança técnica hands-on e inteligência artificial aplicada por narrativas verificáveis e representações conceituais seguras. O posicionamento proposto é Engenharia de Software, Arquitetura de Software e Liderança Técnica, com evolução para IA e gestão sem atribuir cargos ou especialidades não exercidos.

## 2. Objetivos e indicadores

| ID | Objetivo | Evidência de sucesso proposta |
|---|---|---|
| OBJ-01 | Comunicar posicionamento | Home e trajetória aprovadas; teste com 3 leitores convidados, se disponíveis, identificando área e um diferencial em até 60 s |
| OBJ-02 | Demonstrar profundidade | 3 casos aprovados no MVP; 6 planejados para v1.0 |
| OBJ-03 | Liderança hands-on | Narrativas de contribuição individual, decisões coletivas e desenvolvimento de equipes |
| OBJ-04 | IA aplicada | Caso profissional de automação de QA, se autorizado, distinto de laboratórios |
| OBJ-05 | Ativo permanente | Conteúdo versionado, documentação, testes, pipeline e manutenção |
| OBJ-06 | Confiança | 100% de afirmações públicas validadas; zero informações confidenciais conhecidas no site e repositório |

Metas propostas, não resultados alcançados. Entrevistas obtidas não são critério de aceite.

## 3. Público

Primário: recrutadores técnicos, gestores de engenharia, arquitetos e líderes técnicos. Secundário: pares, potenciais clientes e parceiros, comunidade técnica. Hipótese: leitura rápida e aprofundamento sob demanda.

## 4. Escopo

MVP aprovado em linhas gerais: home, trajetória, competências contextualizadas, formação, liderança, IA, três estudos de caso autorizados, contato por canais aprovados, SEO, acessibilidade, testes e CI/CD com gates humanos. Seis casos no backlog. IA prioritária, condicionada a autorização e revisão.

Fora do MVP: CMS, autenticação, banco, formulários com coleta, chatbot, analytics invasivo, inglês completo, integrações dinâmicas, blog, loja, PDF obrigatório. Inglês futuro sem refatoração estrutural.

## 5. Premissas e restrições

- Domínio rogerio.lamarques.digital; Locaweb; destino FTP public_html/portifolio/; preferir FTPS se disponível. DNS, HTTPS, isolamento e acesso a validar.
- Repositório público lamarques/portifolio; português inicial, inglês futuro.
- Vue 3 + Nuxt + TypeScript + SSG; sem runtime backend ou banco.
- SDD e GitFlow; PR com revisão humana; merge e deploy somente por autorização explícita e independente.
- Não divulgar código proprietário, topologias internas, dados de clientes, credenciais, nomes de recursos privados, incidentes identificáveis ou métricas não autorizadas.
- Evidências privadas fora dos artefatos e histórico Git público.

## 6. Papéis

| Papel | Responsabilidade |
|---|---|
| Proprietário / Product Owner | Prioridades, validação factual, autorização de divulgação, aprovação de requisitos, arquitetura, PR, merge e deploy |
| Parceiro de produto, engenharia, arquitetura e QA | Especificações, entrevistas, propostas, ADRs, critérios, revisão técnica, evidências; não substitui aprovação humana |
| Revisor humano adicional (a definir) | Revisão independente quando exigida; não presumir disponibilidade |

## 7. Gates

| Gate | Entrega | Saída exigida |
|---|---|---|
| G0 | Charter e PRD | Aprovação de escopo, público, posicionamento e MVP |
| G1 | Discovery | Inventário de fatos, restrições, casos priorizados e critérios editoriais aprovados |
| G2 | Arquitetura e design | Alternativas, ADRs, modelo de conteúdo, sitemap, testes e hospedagem aprovados |
| G3 | Implementação | PRs rastreáveis, testes verdes e revisão humana; merge autorizado |
| G4 | Homologação | Aceite funcional, técnico, editorial e de confidencialidade; aprovação de publicação |
| G5 | Release | Deploy autorizado, smoke test e rollback |
| G6 | Evolução | Revisões periódicas e novas evidências aprovadas |

G1 e G2 podem avançar em paralelo após G0. Nenhuma implementação antes dos requisitos e arquitetura aprovados e autorização específica. Cronograma depende de capacidade, entrevistas e infraestrutura.

## 8. Riscos

| Risco | Impacto | Mitigação |
|---|---|---|
| Informação protegida | Alto | Revisão, anonimização e autorização; não publicar em dúvida |
| Métricas/autoria não comprovadas | Alto | Evidências; não estimar números como fatos |
| Overengineering | Médio/alto | Arquitetura estática, justificativa de dependências |
| Escopo excessivo | Médio | MVP reduzido |
| Histórico profissional divergente | Alto | Conciliação em entrevista |
| Único mantenedor/revisão independente | Alto | Confirmar revisores e proteção; sem bypass |
| Hospedagem | Médio | Build reproduzível e artefato portável |

## 9. Mudanças e estado

Nove decisões principais aprovadas em 04/12/2026. Aceite integral pendente; alterações terão análise de impacto e critérios de aceite. GitFlow aprovado; main inicializada e develop criada a partir dela. Ruleset main ativo e direcionado à branch padrão conforme evidência anterior; opções específicas ainda não auditadas. Proteção de develop informada pelo proprietário. Revisores independentes a validar.

Inventário de evidências, entrevistas e estratégia profissional permanecem privados. DNS, HTTPS, protocolo seguro, arquitetura detalhada e G2 pendentes. Este documento não autoriza publicação de estudos de caso, implementação, merge ou deploy.
