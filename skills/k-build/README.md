# k-build

Implementação, review e verify. Terceira etapa do fluxo: `/k-discover` → `/k-plan` → **`/k-build`** (com `/k-review` e `/k-verify`) → `/k-commit`.

## O que faz

Segue os passos do `plan.md` até os testes de aceite, escritos pelo `/k-plan`, ficarem verdes. Copia os padrões indicados, usa as interfaces como escritas e não sai do contrato. Roda em `sonnet` (frontmatter `model:`), porque a tarefa é mecânica, e não conversa com você: roda do começo ao fim e só para nos casos abaixo.

**Dúvida que o plano não responde:** se cabe no contrato, o fluxo escolhe (padrão que já existe no repositório → menor mudança → mais fácil de desfazer), registra em `triagem.md` e informa no final. Se exigiria mudar teste de aceite, spec ou arquivo fora do mapa, ou se a escolha seria crítica, vira achado crítico.

**Com os testes verdes**, dispara os revisores do `/k-review` e os portões do `/k-verify` em subagentes paralelos, depois o verificador independente, e classifica cada achado em `triagem.md`. Como um subagente não dispara outro, é o build que dispara todos, em vez de chamar o review e o verify inteiros:

| Nível | Exemplos | Ação |
|---|---|---|
| Crítico | LGPD, segurança, perda monetária, fluxo importante fora do ar, perda de dados | Para tudo, grava a análise (impacto, abordagens, recomendação) e devolve ao `/k-plan`, que decide com você |
| Alto | comportamento errado, requisito faltando, reprovação do verify | Pesquisa, testa e corrige |
| Médio | convenção do projeto violada, asserção frouxa, doc desatualizada | Pesquisa, testa e corrige |
| Baixo | nome, legibilidade, nice-to-have | Só se for extremamente simples |

Depois de corrigir, roda review e verify de novo, até ficar limpo ou até o limite de duas rodadas de correção (que também devolve ao `/k-plan`).

## Quando usar

- Depois do `/k-plan` (ou do `/k-discover`, em trabalho pequeno).
- Depois de um `/k-plan` que tratou um crítico ou o limite de rodadas.

## Uso

```
/k-build [slug] [fatia]
```

Sem slug, usa a única spec pendente ou lista as candidatas. Spec com fatias: uma fatia por sessão. Precisa das skills `k-review` e `k-verify` instaladas.

## Lê

`plan.md`, `spec.md`, checklist, testes de aceite, arquivos do mapa e, se existirem, `review.md`, `validation-report.md` e `triagem.md`.

## Produz

- Código e testes unitários.
- `review.md` e `validation-report.md` da última rodada.
- `triagem.md` na pasta da spec: as decisões do fluxo, uma tabela por rodada com nível, achado, origem e ação, a análise de cada crítico e as revisões de plano feitas pelo `/k-plan`.

## Regras principais

- Recusa spec sem aprovação, falta de `plan.md`, `spec_hash` divergente, `duvidas.md` pendente e crítico ainda sem decisão.
- Nunca altera teste de aceite (o `/k-verify` confere o hash) nem toca arquivo fora do mapa do plano.
- Testes unitários novos com valor esperado literal; mock apenas em fronteira do sistema.
- Progresso e achados fora do escopo vão para `## Execução` do `plan.md`; o `spec.md` não muda.
- Máximo de duas rodadas de correção por versão do plano.
- O encerramento lista sempre as dúvidas que o fluxo decidiu e a opção escolhida.

**Próximo passo:** `/k-commit` (parado em crítico ou no limite: `/k-plan <slug>`)
