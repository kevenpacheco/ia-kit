# k-plan

Plano de execução e testes de aceite. Segunda etapa do fluxo: `/k-discover` → **`/k-plan`** → `/k-build` (com `/k-review` e `/k-verify`) → `/k-commit`.

## O que faz

Transforma a spec aprovada (o **quê**) num plano que um modelo menor executa sem precisar decidir (o **como**): mapa de arquivos, padrão do repositório a copiar, interfaces, comandos exatos e passos ligados aos IDs do checklist. Cria a branch e escreve os testes de aceite falhando, com o ID do checklist no nome, e grava o hash deles: dali em diante o executor não pode alterá-los. O que o plano deixar em aberto, o `/k-build` decide sozinho e só informa no final, por isso cada lacuna conta.

No fim, um subagente frio, no modelo do executor, lê só o plano e diz o que teria que adivinhar. Lacuna técnica corrige o plano; lacuna de produto vai para `duvidas.md` e volta ao `/k-discover`.

Quando o `/k-build` para com um achado crítico (LGPD, segurança, dinheiro, fluxo fora do ar…) ou no limite de rodadas, é aqui que você decide: o `/k-plan` lê a análise no `triagem.md`, leva cada caso a você com abordagens e recomendação, grava a sua decisão em `## Plano revisado` e revisa o plano. Decisão que muda a regra da spec vai para o `/k-discover`.

Rode numa sessão nova com o modelo mais forte (Opus): o planejador só conhece o que a spec diz, e isso testa se ela está completa.

## Quando usar

- Depois do `/k-discover` (trabalho médio ou grande).
- Quando a spec mudou e o `/k-build` recusou por `spec_hash` divergente.
- Quando o `/k-build` parou com achado crítico ou no limite de rodadas.

## Uso

```
/k-plan [slug] [fatia]
```

## Lê

`spec.md`, `checklist.md`, `contexto.md`, `duvidas.md`, o código citado no contexto e, no retorno do build, `triagem.md`, `review.md` e `validation-report.md`.

## Produz

- `plan.md` na pasta da spec, com `spec_hash` e o hash de cada teste de aceite no frontmatter.
- Branch `<tipo>/<slug>`.
- Testes de aceite vermelhos pelo motivo certo (e, se a linguagem exigir, esqueletos de interface sem lógica).
- `duvidas.md`, se houver decisão de produto em aberto.
- No retorno do build: a seção `## Plano revisado` no `triagem.md`, com a sua decisão para cada crítico. Ela zera o limite de rodadas do `/k-build`.

## Não faz

Não implementa lógica de produção, não altera a spec e não faz commit.

**Próximo passo:** `/k-build <slug>` em sessão nova
