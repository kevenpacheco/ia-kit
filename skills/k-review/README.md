# k-review

Code review multi-agente em paralelo. Roda dentro do `/k-build`: `/k-discover` → `/k-plan` → `/k-build` (com **`/k-review`** e `/k-verify`) → `/k-commit`.

## O que faz

Quem implementou tem viés de confirmação. Quatro subagentes somente de leitura (`sonnet`) auditam o diff contra o merge-base com `origin/main` e o resultado é consolidado em `review.md`.

| Revisor | Foco |
|---|---|
| Segurança | OWASP Top 10, segredos, sanitização, autenticação e autorização |
| Arquitetura (eixo padrões) | convenções do projeto, `CODING_STANDARDS.md`, camadas, smells |
| Aderência à spec (eixo spec) | o que falta, o que ninguém pediu, arquivo fora do mapa do `plan.md`, o que está errado |
| Performance & testes | N+1, perda de desempenho, caminho novo sem teste |

Trabalho pequeno: roda só o revisor de aderência à spec. Os prompts dos revisores ficam em `referencias/revisores.md`, compartilhado com o `/k-build`.

## Quando usar

No fluxo, você não chama: o `/k-build` dispara os mesmos revisores ao terminar a implementação, consolida o `review.md` e classifica e corrige os achados. À mão: para revisar mudanças locais antes de commitar ou repetir o review de uma spec.

## Uso

```
/k-review [slug]
```

## Produz

`review.md` na pasta da spec (sobrescreve a rodada anterior), com:

- 🔴 **Blockers**: impedem o commit
- 🟡 **Should fix**: decisão sua à mão; no fluxo, o `/k-build` classifica e corrige
- 🔵 **Nice to have**

Cada achado traz `arquivo:linha`, o revisor e o eixo.

## Encaminhamento

- Com blockers: `/k-build`, que corrige, revisa e verifica de novo sozinho.
- Sem blockers: `/k-verify` (ou `/k-commit`, se o verify já aprovou este código).
