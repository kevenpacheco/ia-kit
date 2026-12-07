---
name: k-build
description: "Implementação a partir do plan.md, com review e verify automáticos. Segue os passos do plano até os testes de aceite (já escritos e travados por hash) ficarem verdes, sem alterá-los e sem tocar arquivo fora do mapa; dúvida que cabe no contrato é decidida pelo fluxo e informada no final. Depois dispara os revisores do /k-review e os portões do /k-verify em subagentes, classifica os achados por criticidade (baixo, médio, alto, crítico), corrige médio e alto e repete até ficar limpo; achado crítico para tudo e volta ao /k-plan. Use depois de /k-plan (ou de /k-discover em trabalho pequeno), inclusive depois de um /k-plan que tratou um crítico."
argument-hint: "[slug] [fatia]"
model: sonnet
---

# k-build — Implementação, Review & Verify

Fluxo: k-discover → k-plan → **k-build** (com k-review e k-verify em subagentes) → k-commit.

As decisões já foram tomadas: o quê no `spec.md`, o como no `plan.md`, a prova nos testes de aceite. Seu trabalho é deixar esses testes verdes seguindo o plano e entregar o código revisado e verificado. Você roda sozinho do começo ao fim: dúvida que cabe no contrato você decide pelo critério do passo 5 e informa no final; achado crítico você não decide — para e devolve ao `/k-plan`.

## Procedimento

### 1. Localizar e validar
Slug por argumento → `docs/specs/*-<slug>/`. Sem argumento: se houver uma única spec sem `validation-report.md` aprovado, use-a; senão liste as candidatas e pergunte. Não chute.

Recuse, indicando a skill certa, quando:
- falta `aprovado_em` no `spec.md` → `/k-discover`;
- trabalho médio ou grande sem `plan.md` (ou sem a seção da fatia pedida) → `/k-plan`;
- `spec_hash` do `plan.md` difere de `git hash-object <spec.md>` → a spec mudou: `/k-plan <slug>`;
- há `duvidas.md` pendente → `/k-discover` (produto) ou `/k-plan` (técnica);
- o `triagem.md` tem crítico com ação `→ /k-plan` sem uma seção `## Plano revisado` depois dele → `/k-plan <slug>`.

Confira as skills irmãs, relativas à pasta desta skill (informada quando ela é carregada): `../k-review/SKILL.md`, `../k-review/referencias/revisores.md`, `../k-verify/SKILL.md` e `../k-verify/referencias/verificador.md`. Faltando alguma: pare e peça para instalar `k-review` e `k-verify`.

Trabalho pequeno: o plano é a seção `## Plano` do `spec.md`; não há hash nem testes de aceite prévios — escreva o teste de cada item do checklist primeiro, com o ID no nome, e veja-o falhar antes de implementar. Se existir `plan.md` (o `/k-plan` o cria ao tratar um crítico), ele prevalece e o trabalho segue como médio.

### 2. Carregar só o necessário
`plan.md`, `spec.md`, o checklist, os testes de aceite e os arquivos do mapa. `review.md`, `validation-report.md` e `triagem.md`, se existirem: são os achados, as decisões e as revisões de plano das rodadas anteriores. Não leia `contexto.md` nem explore o repositório além disso; se precisou, o plano tem lacuna (passo 5). A exceção é corrigir um achado da triagem (passo 9), que pede pesquisa.

### 3. Branch
O `/k-plan` já criou `<tipo>/<slug>`: faça checkout. Se não existir (trabalho pequeno), crie a partir de `origin/main` atualizado; árvore suja na `main`: não faça `git pull`, crie a branch com as alterações e siga.

### 4. Implementar
- Siga os **Passos** do plano em ordem. Copie os **Padrões** indicados; use as **Interfaces** exatamente como escritas; rode os **Comandos** do plano.
- A cada passo, rode os testes de aceite do passo e veja os IDs dele passarem antes de seguir.
- Pode criar testes unitários para lógica interna ao lado dos arquivos do mapa. O valor esperado vem da spec ou de um literal, nunca recalculado como o código calcula. Ruim: `expect(total(items)).toBe(items.reduce(...))`. Bom: `expect(total([{price:10},{price:5}])).toBe(15)`. Mock só em fronteira do sistema.
- **Testes de aceite são intocáveis:** não edite, não apague, não use skip. O `/k-verify` confere o hash e reprova qualquer alteração. Se um deles parece errado, passo 5.
- **Só arquivos do mapa** (mais testes unitários novos). Precisa tocar outro arquivo: passo 5.
- Nunca enfraqueça asserção nem desative teste para ficar verde.
- Achado fora do escopo: registre em `## Execução` do `plan.md` e siga, sem corrigir.

### 5. Quando o plano não responde
Não pare para perguntar. Veja se a dúvida cabe no contrato:

- **Cabe** (regra ambígua, caso que a spec não previu, padrão que serve pela metade, ordem entre passos): escolha e siga. Critério, nesta ordem: (1) a opção que segue um padrão que já existe no repositório; (2) a menor mudança; (3) a mais fácil de desfazer. Grave no mesmo turno na seção `## Decisões do fluxo` do `triagem.md` (crie o arquivo ou a seção se faltarem), com ID sequencial que nunca se repete:
  ```markdown
  ## Decisões do fluxo
  - **D1** — <dúvida> (surgiu em: passo <n> do plano | <ID do checklist> | achado da rodada <n>). Opções: <a>; <b>. Escolhida: <a>, porque <critério e motivo>.
  ```
- **Não cabe** — exige editar teste de aceite ou a spec, ou tocar arquivo fora do mapa — **ou a escolha em si seria crítica** (passo 8): não escolha. Trate como achado crítico (passo 9), com a dúvida e as opções na análise.

### 6. Durante a sessão
- **Decisão do usuário durante a execução** (se ele intervier): grave no mesmo turno em `## Execução` do `plan.md`, com as palavras dele (uma compactação apaga o chat). O `spec.md` não muda.
- **Sessão inchada** por tentativa e erro: registre o feito em `## Execução` do `plan.md` e recomende sessão nova. Ao retomar, o estado do git vale mais que as anotações.

### 7. Revisar e verificar em subagentes
Com todos os testes de aceite e a suíte verdes, não encerre ainda. A rodada `n` é a última `## Rodada` do `triagem.md` mais 1 (ou 1, se não houver). Os subagentes recebem só o slug, a pasta da spec, a rodada e o caminho absoluto do arquivo de instruções; nunca o seu raciocínio. Você dispara todos eles, porque um subagente não consegue disparar outro.

**Onda 1** — todos na mesma mensagem, `general-purpose`:
- **Revisores** (`model: sonnet`): um subagente por revisor de `../k-review/referencias/revisores.md`, cada um com o prompt montado como o arquivo descreve. Trabalho pequeno: só o de aderência à spec.
- **Verify** (`model: haiku`): "Leia e siga `<caminho absoluto de ../k-verify/SKILL.md>` para a spec `<slug>`, rodada `<n>`, em modo subagente."

Quando todos voltarem, consolide o `review.md` da rodada pelo passo 3 de `../k-review/SKILL.md`.

**Onda 2** — **verificador independente** (`general-purpose`, `model: sonnet`): "Leia e siga `<caminho absoluto de ../k-verify/referencias/verificador.md>` para a spec `<slug>` e grave o resultado no `validation-report.md`." Ele vem depois do verify porque julga a saída dos testes, e é ele quem fecha o `Resultado`: quem escreveu o código não dá o próprio APROVADO.

Quando voltar, leia o `review.md` e o `validation-report.md`.

### 8. Classificar os achados
Todo achado do `review.md` (de qualquer seção) e toda falha do `validation-report.md` (contrato, portão, item do checklist, achado do verificador) recebe um nível:

| Nível | Quando | Ação (passo 9) |
|---|---|---|
| **Crítico** | Pode causar grande impacto: dado pessoal exposto ou tratado sem base legal (LGPD: CPF, e-mail ou telefone em log, URL, analytics ou terceiro; rastreamento sem consentimento); vulnerabilidade explorável, segredo no diff, autenticação ou autorização contornável; perda monetária (preço, desconto, parcela, cobrança ou comissão errados); fluxo importante quebrado ou fora do ar (compra, matrícula, cadastro, login, busca); perda de dados; dano de SEO em massa (`noindex`, 404 ou sitemap errados); qualquer efeito difícil de reverter | Nunca decida: volta ao `/k-plan` |
| **Alto** | Comportamento errado ou requisito da spec faltando, sem chegar a crítico; regressão; reprovação de contrato ou de portão do verify; lógica de negócio nova sem teste; perda de desempenho perceptível | O fluxo resolve |
| **Médio** | Violação de convenção do arquivo de instruções ou do `CODING_STANDARDS.md`; asserção frouxa; documentação desatualizada; smell com custo real de manutenção | O fluxo resolve |
| **Baixo** | Nome, legibilidade, simplificação opcional, nice-to-have sem efeito no comportamento | Só se for extremamente simples |

- Em dúvida entre dois níveis, use o mais alto. Havendo chance real de ser crítico, é crítico.
- Blocker do review e reprovação do verify são no mínimo médios: impedem o `/k-commit`.
- Achado que já tem decisão do usuário numa seção `## Plano revisado` do `triagem.md` segue essa decisão, sem voltar ao `/k-plan`.
- Falha de ambiente (ferramenta indisponível, comando que não sobe) não é achado de código e não gasta rodada: pare e encerre como `Parado: ambiente` (passo 11).

Acrescente a rodada a `triagem.md` na pasta da spec, sem apagar as anteriores:

```markdown
## Rodada <n> — <AAAA-MM-DD HH:MM>
| Nível | Achado | Origem | Ação |
|---|---|---|---|
| Crítico | `arquivo:linha` — <problema> | review (segurança) | → /k-plan |
| Alto | `arquivo:linha` — <problema> | verify (C3) | corrigido: <como> |
| Médio | `arquivo:linha` — <problema> | review (arquitetura) | não feito: fora do mapa |
| Baixo | `arquivo:linha` — <problema> | review (arquitetura) | não feito: não é trivial |
```

### 9. Agir por nível
- **Crítico: pare tudo e volte ao `/k-plan`.** Não corrija nada nesta rodada, nem os outros níveis, porque a decisão pode mudar a abordagem. Não aplique a opção que parece óbvia. Abaixo da tabela da rodada, grave para cada crítico a análise que o planejador vai levar ao usuário: o que é e onde; quem é afetado e o impacto concreto; como reproduzir; duas ou três abordagens com seus trade-offs (esforço, risco, o que muda para quem usa); a sua recomendação e por quê. Encerre como `Parado: crítico` (passo 11).
- **Alto e médio: resolva.** Pesquise antes (código vizinho, arquivo de instruções, docs do projeto, documentação da biblioteca). Quando o achado é de comportamento, escreva o teste que o reproduz e veja-o falhar; corrija seguindo o padrão do projeto e rode a suíte. Valem as regras do passo 4: testes de aceite intocáveis e só arquivos do mapa. Se a correção exige mudar o contrato, passo 5 (vira crítico). Exceção: médio que não é blocker e cuja correção só sai do mapa (documentação fora do mapa, por exemplo) não volta ao plano; registre `não feito: fora do mapa` e informe no encerramento.
- **Baixo: só se for extremamente simples**, ou seja, poucas linhas num arquivo, sem mudar comportamento e sem dúvida sobre o que fazer. Fora disso, registre como não feito. Na última checagem permitida (passo 10), não corrija baixo: qualquer mudança depois do verify exigiria outra rodada.

### 10. Repetir até ficar limpo
Corrigiu algo: volte ao passo 7 com a rodada `n+1`. Limite: duas rodadas de correção, ou seja, três checagens, contadas desde o início do `triagem.md` ou desde a última seção `## Plano revisado` (plano novo é contrato novo). Se na terceira checagem ainda houver alto ou médio aberto, pare e encerre como `Parado: limite de rodadas`: o `/k-plan` decide com o usuário como seguir.

Limpo significa: nenhum crítico sem decisão em `## Plano revisado`; nenhum alto ou médio aberto, fora os `não feito: fora do mapa`; `review.md` sem blockers (ou só com blockers que o usuário aceitou em `## Plano revisado`); e `validation-report.md` APROVADO.

### 11. Encerrar
Sempre com as dúvidas que o fluxo decidiu, inclusive quando parar:
```
<Implementação concluída | Parado: crítico | Parado: limite de rodadas | Parado: ambiente> — <resumo em uma linha>
Testes de aceite: <comando> — <n>/<n> verdes
Suíte: <comando> — <verde | o que falha>
Review e verify: rodada <n> — <limpo | o que ficou aberto> (<x> corrigidos, <y> baixos não feitos, <z> médios fora do mapa)
Dúvidas decididas pelo fluxo:
- D1 <dúvida> → <opção escolhida> (<motivo>)
Próximo passo: </k-commit | /k-plan <slug> em sessão nova | corrigir o ambiente e /k-build <slug>>
```
Sem dúvidas decididas, escreva `Dúvidas decididas pelo fluxo: nenhuma`. Parado em crítico, liste cada um em uma linha (`arquivo:linha` — problema) e aponte a análise no `triagem.md`.
