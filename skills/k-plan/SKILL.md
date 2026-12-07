---
name: k-plan
description: "Plano de execução a partir de uma spec aprovada. Lê spec.md, checklist.md e contexto.md, grava plan.md (o como: mapa de arquivos, padrão a copiar, interfaces, comandos exatos, passos ligados aos IDs do checklist), cria a branch e escreve os testes de aceite falhando, travados por hash, e valida o plano com uma simulação fria. Use depois de /k-discover, quando a spec mudou e o plan.md ficou inválido, ou quando o /k-build parou com achado crítico ou no limite de rodadas: aí leva cada caso ao usuário, registra a decisão em triagem.md e revisa o plano. A etapa seguinte é /k-build."
argument-hint: "[slug] [fatia]"
---

# k-plan — Plano de Execução & Testes de Aceite

Fluxo: k-discover → **k-plan** → k-build (com k-review e k-verify em subagentes) → k-commit.

Rode com o modelo mais forte, em sessão nova: você só conhece o que está escrito, e é isso que o executor vai conhecer. O executor roda num modelo menor e não para para perguntar: o que o plano não responde ele decide sozinho, pelo critério mais conservador, e só informa no final. Se você precisou adivinhar, ele também vai precisar, e pode escolher diferente do que você escolheria. Seu produto é um plano que dispensa julgamento e testes que provam a spec.

## Procedimento

### 1. Localizar a spec
Slug por argumento → `docs/specs/*-<slug>/`. Sem argumento: a única spec aprovada sem `plan.md` válido, ou com crítico do `/k-build` sem decisão; senão liste as candidatas e pergunte.

- Sem `aprovado_em` no `spec.md`: recuse e mande rodar `/k-discover`.
- `duvidas.md` pendente com dúvida de produto: recuse e mande rodar `/k-discover <slug>`.
- `triagem.md` com crítico de ação `→ /k-plan` sem uma seção `## Plano revisado` depois dele, ou o `/k-build` parou no limite de rodadas: comece pelo passo 2.
- `plan.md` existente com `spec_hash` igual ao atual (`git hash-object <spec.md>`): o plano vale; só refaça se o argumento pedir, se houver dúvida técnica em `duvidas.md` a resolver ou se o passo 2 pedir.
- Trabalho grande: planeje uma fatia por vez (`<slug> <fatia>`), respeitando `bloqueado por`; cada fatia ganha sua seção no `plan.md`.

### 2. Retorno do `/k-build` (crítico ou limite de rodadas)
Só quando o passo 1 mandar. O build não decidiu nada sobre esses casos: a decisão é do usuário, com você.

1. Leia o `triagem.md` (a rodada, a análise de cada crítico e as `## Decisões do fluxo`), o `review.md`, o `validation-report.md` e o código citado.
2. Leve ao usuário cada crítico, ou o que ficou aberto no limite, no formato de rodada do `/k-discover` (pergunta numerada com a sua resposta recomendada): o que é e onde, quem é afetado e o impacto, como reproduzir, as abordagens com trade-offs. A sua recomendação pode diferir da do build. Converse até ele decidir; não presuma consentimento. Aproveite para mostrar as decisões do fluxo e perguntar se alguma deve mudar.
3. Encaixe cada decisão:
   - **muda regra, escopo ou comportamento da spec:** passo 8 (`duvidas.md` e `/k-discover <slug>`);
   - **muda o como** (abordagem, arquivo, padrão, teste de aceite): siga do passo 3 em diante revisando o plano — mapa, passos, armadilhas e, se preciso, testes de aceite novos com novo hash;
   - **aceitar sem corrigir:** só vale para achado do review (o `/k-commit` aceita blocker registrado aqui). Reprovação do verify não se aceita, porque o commit exige APROVADO: resolve-se mudando o plano ou a spec.
4. Grave no `triagem.md`, no mesmo turno em que o usuário decidir:
   ```markdown
   ## Plano revisado — <AAAA-MM-DD HH:MM>
   - <achado ou D<n>> — decisão do usuário: "<palavras dele>" — <o que mudou no plan.md | aceito sem correção>
   ```
   Essa seção zera o limite de rodadas do `/k-build`: plano novo é contrato novo.

Trabalho pequeno: o crítico promove a spec a médio. Grave um `plan.md` completo; os testes com ID que o build já escreveu viram os testes de aceite — confira-os pelo passo 5 e trave o hash; os que já passam não precisam ficar vermelhos.

### 3. Carregar
`spec.md`, `checklist.md`, `contexto.md`, `duvidas.md` (se houver dúvida técnica) e só os arquivos de código que o `contexto.md` cita. Fato que falta: confirme no código e acrescente ao `contexto.md`. Decisão que falta (produto, contrato, regra): não decida — grave em `duvidas.md` e pare (passo 8).

### 4. Garantir a branch
Crie ou confirme `<tipo>/<slug>` (`tipo` do `spec.md`: `feat/`, `fix/`, `refactor/`, `chore/`, `docs/`), partindo de `origin/main` atualizado. Árvore suja na `main`: não faça `git pull`; crie a branch com as alterações e siga.

### 5. Escrever os testes de aceite
Para cada ID do checklist, pelo menos um teste num **Ponto de teste** da spec, seguindo como o projeto já escreve testes (`contexto.md`):
- O nome do teste começa pelo ID: `"C3: exibe 'E-mail inválido' sem @"`. É assim que o `/k-verify` encontra a evidência.
- Asserção no valor literal que a regra fixa, nos casos que ela nomeia, com os exemplos da spec. Nunca `toBeDefined()`, "não lançou erro" ou contagem de chamadas no lugar do estado resultante.
- Mock só em fronteira do sistema.
- Rode e confirme **vermelho pelo motivo certo**: asserção falhando ou símbolo de produção ausente. Erro de sintaxe, import errado do próprio teste ou fixture quebrada é defeito seu: corrija.
- Se a linguagem exige que o símbolo exista para o teste carregar, crie só o esqueleto da interface (assinatura que lança "não implementado") e marque-o como esqueleto no mapa de arquivos. Nenhuma lógica.

Grave o hash de cada arquivo de teste de aceite (`git hash-object <arquivo>`) no frontmatter do `plan.md`. Dali em diante esses arquivos só mudam por um novo `/k-plan`. Na revisão do passo 2, só escreva ou altere os testes que a decisão mudou; os outros continuam travados com o mesmo hash.

### 6. Gravar `plan.md`
Na pasta da spec. Teto de ~150 linhas por fatia. Não repita regra da spec: cite o ID. Sem código além de assinaturas.

```markdown
---
spec_hash: <git hash-object spec.md>
gerado_em: <AAAA-MM-DD HH:MM>
testes_aceite:
  - caminho: <arquivo de teste>
    hash: <git hash-object>
---

## Mapa de arquivos
| Arquivo | Símbolo | Mudança |
|---|---|---|
| src/x/service.ts | `criarPedido` | nova função; valida C1–C3 |

Fora do mapa, nada muda. Arquivos de teste novos de unidade podem ser criados ao lado dos que o mapa cita.

### Proibido tocar
Arquivos de teste de aceite (frontmatter), e <arquivos ou módulos sensíveis próximos que o executor poderia tentar mudar>.

## Padrões a copiar
- Rota nova: siga `src/routes/pedidos.ts` (`listarPedidos`).
- Teste unitário: siga `src/x/service.test.ts`.

## Interfaces novas
Assinaturas, tipos e contratos exatos que os testes de aceite já usam.

## Comandos
- Testes de aceite: `<comando exato>`
- Um arquivo: `<comando exato>`
- Suíte, lint, tipos: `<comandos exatos>`

## Passos
1. <ação concreta em um arquivo do mapa> → deixa verde C1, C2.
2. ...

## Armadilhas
Só o que o executor erraria sem aviso (ordem de migração, efeito colateral conhecido, padrão parecido que NÃO deve ser copiado).

## Execução
Preenchido pelo /k-build: progresso, decisões do usuário durante a execução e achados fora do escopo. Decisões do fluxo, rodadas de review e verify e revisões de plano ficam em triagem.md. O spec.md não muda depois de aprovado.
```

### 7. Simulação fria
Dispare um subagente somente de leitura com `model: sonnet` (o modelo do executor), sem o seu raciocínio. Ele recebe só os caminhos de `plan.md`, `spec.md`, `checklist.md` e dos testes de aceite, e responde: "para implementar seguindo este plano, o que você teria que adivinhar ou decidir?". Lista objetiva, até 300 palavras.

- Lacuna técnica (arquivo, padrão, comando, ordem): corrija o `plan.md` e repita a simulação, no máximo duas vezes.
- Lacuna de produto (regra, valor, comportamento não especificado): passo 8.

### 8. Dúvidas de produto
Grave em `duvidas.md` na pasta da spec, uma por item: pergunta, onde surgiu (ID, trecho do plano ou crítico do `triagem.md`), opções. Pare: `Próximo passo: /k-discover <slug>`. Não escreva o plano em cima de uma escolha sua.

### 9. Encerrar
Mostre o resumo:
```
Plano: docs/specs/<ts>-<slug>/plan.md (<n> passos, <n> arquivos)
Testes de aceite: <n> testes, vermelhos pelo motivo certo (revisão: <n> novos ou alterados)
Plano revisado: <n> críticos decididos com o usuário (só no retorno do /k-build)
Simulação fria: sem lacunas
Próximo passo: /k-build <slug> em sessão nova
```

## Restrições
- Não implemente código de produção além de esqueletos de interface, e não faça commit.
- Não altere `spec.md` nem `checklist.md`: mudança de quê é do `/k-discover`.
- Nunca tome decisão de produto; registre em `duvidas.md`.
- Nunca registre em `## Plano revisado` uma decisão que o usuário não deu.
