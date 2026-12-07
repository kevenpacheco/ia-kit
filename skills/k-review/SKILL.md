---
name: k-review
description: "Code review por quatro subagentes especialistas em paralelo (segurança, arquitetura, aderência à spec, performance/testes) sobre o diff contra o merge-base com a main, consolidado em review.md com blockers, should-fix e nice-to-have. No fluxo, o /k-build dispara os mesmos revisores sozinho; use à mão para revisar mudanças locais antes de commitar ou para repetir o review de uma spec."
argument-hint: "[slug]"
model: sonnet
---

# k-review — Review Multi-Agente Paralelo

Fluxo: k-discover → k-plan → k-build (com **k-review** e k-verify em subagentes) → k-commit.

Quem implementou tem viés de confirmação. Revisores isolados em subagentes auditam o diff sem poluir o contexto principal.

No fluxo, o `/k-build` dispara os revisores direto, a partir de `referencias/revisores.md`, e consolida o `review.md` pelo passo 3 desta skill. Rodar `/k-review` à mão faz o mesmo e encaminha pelo passo 4.

## Procedimento

### 1. Isolar a mudança
- `git diff $(git merge-base origin/main HEAD)` (inclui o que ainda não foi commitado) e `git status --short` para arquivos novos. Não compare com a ponta da `main`: commits novos dela apareceriam como revertidos.
- Diff vazio ou ref inválida: pare e avise.
- Localize a spec pelo slug ou pela pasta mais recente em `docs/specs/`: o `spec.md` define o escopo esperado, e o mapa de arquivos do `plan.md` (ou o `## Plano` do `spec.md`, no trabalho pequeno) define o que podia mudar.

### 2. Disparar os revisores
Leia `referencias/revisores.md` e dispare os revisores como ele descreve: todos na mesma mensagem, somente leitura, `model: sonnet`. Trabalho pequeno: só o de aderência à spec.

### 3. Consolidar em `review.md`
Grave na pasta da spec, sobrescrevendo a versão anterior. Remova duplicatas entre revisores. Marque o eixo de cada achado (padrões | spec) para um não esconder o outro.

```markdown
# Review — <AAAA-MM-DD HH:MM> — rodada <n>

## 🔴 Blockers
- `arquivo:linha` — <problema> (<revisor>, eixo <padrões|spec>)

## 🟡 Should fix

## 🔵 Nice to have
```

Blocker é só o que impede o commit: vulnerabilidade, quebra de comportamento, mudança fora do escopo, requisito da spec faltando, caminho novo sem teste.

### 4. Encaminhar
- **Com blockers:** `Próximo passo: /k-build <slug>`, que corrige, revisa e verifica de novo sozinho.
- **Sem blockers:** mostre os should-fix ao usuário (aplicá-los é decisão dele) e indique `Próximo passo: /k-verify` (ou `/k-commit`, se o verify já aprovou este código).
