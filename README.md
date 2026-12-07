# ia-kit

Skills do Claude Code para um fluxo de desenvolvimento **Spec-Lean**: gastar onde importa — entender e decidir o que fazer, com o modelo mais forte — e transformar isso num contrato (plano + testes de aceite travados) que modelos menores executam e validam com pouco erro.

```
/k-discover → /k-plan → /k-build (com /k-review e /k-verify) → /k-commit
```

| Skill | O que faz | Modelo |
|---|---|---|
| `k-discover` | Investiga o código, entrevista você em rodadas até não restar decisão aberta e grava o **quê**: `contexto.md`, `spec.md` e `checklist.md` com IDs, com a sua aprovação | sessão em Opus |
| `k-plan` | Grava o **como** em `plan.md` (mapa de arquivos, padrões a copiar, comandos, passos), cria a branch, escreve os testes de aceite falhando e trava o hash deles; uma simulação fria aponta o que ainda exigiria adivinhar. Também é onde você decide os críticos que o build encontrar | sessão em Opus |
| `k-build` | Segue o plano até os testes de aceite ficarem verdes, sem alterá-los e sem sair do mapa; depois dispara review e verify em subagentes, classifica os achados por criticidade e corrige até ficar limpo, tudo sem você chamar nada. Dúvida que cabe no contrato ele decide e informa no final; crítico volta ao `/k-plan` | `sonnet` |
| `k-review` | Code review por quatro subagentes em paralelo (padrões e aderência à spec e ao plano), consolidado em `review.md`. Roda dentro do build; à mão, para revisar mudanças locais | `sonnet` |
| `k-verify` | Confere o contrato (hashes, escopo, um teste por ID), roda lint, tipos, testes e E2E, passa por um verificador independente e grava `validation-report.md`. Roda dentro do build; à mão, quando o código mudou depois da verificação | `haiku` + verificador `sonnet` |
| `k-commit` | Confere os portões, garante a branch e commita em Conventional Commits (pt-BR) | sessão |
| `k-retro` | Fora do fluxo: transforma os achados de uma feature em guardrails e padrões de código | sessão |
| `k-prune` | Fora do fluxo: audita `CLAUDE.md` e skills e propõe poda | sessão |

O `/k-build` roda sozinho até o fim. Com os testes verdes, revisa e verifica em subagentes, classifica cada achado em `triagem.md` (crítico, alto, médio, baixo), corrige altos e médios e repete, no máximo duas rodadas de correção. Dúvida que o plano não responde e que cabe no contrato, ele decide (padrão do repositório → menor mudança → mais fácil de desfazer) e informa no final. Ele para em três casos:

- **achado crítico** (LGPD, segurança, dinheiro, fluxo fora do ar, perda de dados…), ou dúvida que exigiria mudar o contrato: volta ao `/k-plan`, que decide com você e revisa o plano; regra da spec que muda segue para o `/k-discover`;
- **limite de rodadas:** volta ao `/k-plan`;
- **falha de ambiente:** você arruma o ambiente e roda o `/k-build` de novo.

O processo se ajusta ao tamanho: pequeno (até ~3 arquivos) leva checklist e plano dentro do `spec.md` e pula o `/k-plan`; grande (mais de ~8 itens no checklist) é dividido em fatias, uma por sessão.

### Modelos e sessões

`k-build`, `k-review` e `k-verify` fixam o modelo no frontmatter (`model:`). O Claude Code aplica esse override só no turno que invoca a skill, o que basta para etapas autônomas como o build, que não conversa com você. Dentro do build, cada subagente recebe o modelo no próprio disparo: revisores e verificador em `sonnet`, portões do verify em `haiku`. `k-discover` e `k-plan` são conversas de vários turnos, então não fixam modelo: abra a sessão já no modelo mais forte (`/model`).

Abra **uma sessão nova por etapa**. Cada etapa lê só os artefatos da anterior, e trocar de modelo no meio de uma sessão longa descarta o cache do contexto acumulado.

### Subagentes

**Um subagente não dispara outro.** Só a sessão principal cria subagentes, por isso o `/k-build` dispara todos ele mesmo, em duas ondas:

1. os quatro revisores (`k-review/referencias/revisores.md`) e os portões do verify (`k-verify` em modo subagente), em paralelo;
2. o verificador independente (`k-verify/referencias/verificador.md`), que julga a saída dos testes e fecha o `Resultado`.

O build consolida o `review.md` e não dá o próprio APROVADO. Rodados à mão, `/k-review` e `/k-verify` estão na sessão principal e disparam os próprios subagentes.

## Instalar

Na raiz do projeto que vai usar as skills (requer Node.js):

```sh
npx skills add kevenpacheco/ia-kit -a claude-code -s '*' -y
```

As skills são copiadas para `.claude/skills/` e a versão instalada fica registrada em `skills-lock.json`. Commite os dois.

| Quero... | Comando |
|---|---|
| ver as skills disponíveis | `npx skills add kevenpacheco/ia-kit --list` |
| instalar só algumas | `npx skills add kevenpacheco/ia-kit -a claude-code -s k-discover k-plan` (o `k-build` precisa de `k-review` e `k-verify`) |
| instalar para todos os meus projetos | acrescente `-g` (vai para `~/.claude/skills/`) |
| fixar uma versão | `npx skills add kevenpacheco/ia-kit@v4.0.0 -a claude-code -s '*' -y` |

Sem `-a`, o CLI pergunta para quais ferramentas instalar.

## Atualizar

```sh
npx skills check    # mostra atualizações disponíveis e skills editadas localmente
npx skills update   # atualiza as skills instaladas
```

## CLAUDE.md do projeto

O instalador **não** cria nem altera o `CLAUDE.md`. As skills leem dele a seção **Comandos do Projeto & Sensores** (testes, lint, build, E2E). Para tê-la, copie [`modelo-CLAUDE.md`](modelo-CLAUDE.md) para a raiz do projeto como `CLAUDE.md` (ou `AGENTS.md`) e preencha os campos `<...>`. Sem essa seção, o `/k-verify` pergunta cada comando uma vez.

Opcionais, lidos quando existem: [`modelo-CODING_STANDARDS.md`](modelo-CODING_STANDARDS.md) (copie como `CODING_STANDARDS.md`; o `/k-review` o usa e o `/k-retro` o alimenta), `GLOSSARY.md` e `docs/adr/` (mantidos pelo `/k-discover`).

## Migrar da v3

| v3 | v4 |
|---|---|
| `/k-spec` | `/k-discover` (agora grava também `contexto.md` e numera o checklist) |
| — | `/k-plan` (novo: `plan.md`, branch e testes de aceite travados por hash) |
| `/k-execute` | `/k-build` (segue o plano; não altera testes de aceite nem sai do mapa) |

Depois de `npx skills update`, apague `.claude/skills/k-spec` e `.claude/skills/k-execute` se continuarem lá, e atualize a seção de fluxo do seu `CLAUDE.md` a partir do [`modelo-CLAUDE.md`](modelo-CLAUDE.md). Spec da v3 em andamento: rode `/k-discover <slug>` para numerar o checklist e completar os exemplos, depois `/k-plan <slug>` antes do `/k-build`.

## Versões anteriores

O fluxo v3 (`k-spec`, `k-execute`, `k-review`, `k-verify`, `k-commit`, `k-retro`, `k-prune`) está na tag `v3.0.0`:

```sh
npx skills add kevenpacheco/ia-kit@v3.0.0 -a claude-code -s '*' -y
```

O fluxo v1 (`k-spec`, `k-plan`, `k-task`, `k-execute`, `k-scan`, `k-commit`) está na branch `v1` e na tag `v1.0.0`:

```sh
npx skills add kevenpacheco/ia-kit@v1.0.0 -a claude-code -s '*' -y
```

## Desenvolver no kit

As skills ficam em `skills/<nome>/SKILL.md`, com `name` e `description` no frontmatter. **Sempre coloque o `description:` entre aspas duplas** — como é texto em pt-BR, costuma ter `: ` (dois-pontos + espaço), que num valor YAML sem aspas quebra o parse e faz o `npx skills add` pular a skill em silêncio (sem erro visível).

**Nunca peça a um subagente que dispare outro subagente**: ele não consegue. Instrução que um subagente vai seguir (modo subagente, arquivos em `referencias/`) não pode mandar disparar subagente. Se uma etapa precisa de subagentes em vários níveis, quem dispara todos é a skill que roda na sessão principal, como o `/k-build` faz com o review e o verify. Para referenciar outra skill, use o caminho relativo à pasta da skill (`../k-review/...`), nunca `.claude/skills/`, que não vale na instalação com `-g`.

Para testar uma mudança antes de publicar, instale a partir do clone local num projeto de teste:

```sh
npx skills add <caminho-do-clone> -a claude-code -s '*' -y
```

### Versionamento

A versão é automática: não crie tag na mão. A cada push no `main`, o workflow [`release.yml`](.github/workflows/release.yml) lê os commits desde a última tag, calcula a próxima versão, atualiza o `CHANGELOG.md`, cria a tag `vX.Y.Z` e publica a GitHub Release.

O **tipo do commit** decide a versão ([Conventional Commits](https://www.conventionalcommits.org/pt-br/)):

| Commit | Versão |
|---|---|
| `fix: ...` | patch (4.0.1 → 4.0.2) |
| `feat: ...` | minor (4.0.1 → 4.1.0) |
| `feat!: ...` ou rodapé `BREAKING CHANGE:` | major (4.0.1 → 5.0.0) |
| `docs`, `chore`, `ci`, `refactor`, ... | sem release |

Commit fora do padrão (ex.: `Update README`) é ignorado na conta. Vários `feat`/`fix` no mesmo PR geram uma versão só. Para rodar sem push, use **Actions → Release → Run workflow**.
