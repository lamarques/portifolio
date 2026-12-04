# ADR-004 — Retirada do PDF obrigatório

**Estado:** aprovado em 04/12/2026.

## Contexto

O produto principal é o site; manter uma representação PDF adicional amplia custo editorial, testes e pipeline.

## Decisão

Retirar geração de PDF, rota de download e critérios do MVP; preservar RF-08 no histórico. Impressão pelo navegador ou PDF dedicado poderá ser avaliado futuramente.

## Consequências

Não instalar dependências exclusivamente para PDF. Playwright permanece para testes. Nenhum critério de release exige PDF.

Não autoriza implementação, merge ou deploy.
