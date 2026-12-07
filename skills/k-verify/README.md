# k-verify

Portões determinísticos de qualidade. Roda dentro do `/k-build`: `/k-discover` → `/k-plan` → `/k-build` (com `/k-review` e **`/k-verify`**) → `/k-commit`.

## O que faz

O agente não declara pronto: prova. Cada item do checklist precisa de evidência de execução real nesta sessão. Roda em `haiku` (frontmatter `model:`), porque quase tudo é mecânico; o julgamento fica com o verificador independente em `sonnet`.

1. **Portões de contrato:** `spec.md` e testes de aceite com o hash gravado no `plan.md`, diff só em arquivos do mapa do plano, e cada ID do checklist com um teste que o leva no nome.
2. Roda lint, tipos/build, testes (verbose) e mutação (se o projeto tiver).
3. Valida telas via Playwright MCP quando a mudança toca interface.
4. Passa por um verificador independente (`referencias/verificador.md`), que julga os testes unitários escritos pelo executor e tenta valores que ninguém citou.
5. Grava `validation-report.md` amarrado ao código (`HEAD`, hash do diff e dos não rastreados).

## Quando usar

No fluxo, você não chama: o `/k-build` dispara esta skill em subagente ao terminar a implementação (os passos 1 a 3 acima e o relatório) e depois o verificador independente, e ele mesmo classifica e corrige as falhas. À mão: antes de declarar qualquer trabalho concluído, ou quando o `/k-commit` pedir nova verificação porque o código mudou.

## Uso

```
/k-verify [slug]
```

Os comandos vêm do `## Comandos` do `plan.md` e, na falta, da seção **Comandos do Projeto & Sensores** do `CLAUDE.md`. Se faltar algum, a skill pergunta uma vez.

## Produz

- `validation-report.md` com portões, evidência por item (a linha real impressa pelo teste) e `Resultado: APROVADO | REPROVADO`.
- Itens `[x]` no checklist, só para os que têm evidência.

APROVADO exige todos os portões de contrato e determinísticos verdes, 100% do checklist e nenhum achado do verificador. Sem Playwright MCP, itens de tela ficam `não verificado`.

## Encaminhamento

- REPROVADO por contrato: `/k-build` desfaz a alteração, ou `/k-plan` se ela foi combinada (novo hash e mapa).
- REPROVADO por portão ou checklist: `/k-build`, que corrige, revisa e verifica de novo sozinho.
- APROVADO: `/k-commit`.

Não altera código de aplicação.
