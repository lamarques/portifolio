# Instruções para agentes de engenharia

Leia README.md, CONTRIBUTING.md, docs/PROJECT-CHARTER.md, docs/PRD.md e os ADRs aplicáveis antes de propor mudanças.

- Trabalhe por SDD. Não inicie implementação sem aprovação dos requisitos e arquitetura aplicáveis e autorização explícita para implementação.
- Respeite GitFlow: parta de develop para docs/*, feature/* e bugfix/*; siga CONTRIBUTING.md para release e hotfix. Nunca faça commit direto em main/develop ou force push.
- Use Conventional Commits e PRs rastreáveis; não execute merge ou deploy sem autorização específica do proprietário. Não contorne checks, revisão independente ou rulesets.
- Stack aprovada: Vue 3 + Nuxt + TypeScript + SSG; sem backend, banco, CMS ou geração obrigatória de PDF. Conteúdo em templates Vue/HTML e dados TypeScript; Markdown somente para documentação.
- Utilize testes conforme ADR-009; não declare testes aprovados sem execução. Registre evidências, limitações, pendências e decisões.
- Não publique código proprietário, topologias internas, dados de clientes, credenciais ou informações pessoais não autorizadas. Entrevistas e evidências privadas ficam fora do Git público, inclusive branches e histórico.
- Distinga experiência profissional consolidada, limitada, pessoal/laboratório e teórica. Não invente resultados. Diagramas corporativos só conceituais, sanitizados e autorizados.
- Publicação apenas de artefato estático aprovado no destino definido, após validação de isolamento e transporte. Não exponha segredos nem altere outros sites.
- Diante de requisito ambíguo, proponha alternativas e registre pendência; não trate proposta como aprovação.
