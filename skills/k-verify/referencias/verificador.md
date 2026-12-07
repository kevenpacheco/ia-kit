# Verificador independente do k-verify

Usado pelo `/k-verify` (passo 5) e pelo `/k-build` (passo 7, onda 2). Subagente com `model: sonnet`, sem o raciocínio de quem implementou. Não altera código de aplicação nem testes do projeto: os testes descartáveis do item 2 são apagados ao final e nunca commitados.

## Recebe
O slug e a pasta da spec. Leia `spec.md`, o checklist (`checklist.md`, ou a seção `## Checklist` do `spec.md`), o `validation-report.md` (saídas e evidências desta rodada) e a seção `## Comandos` do `plan.md`. Obtenha o diff com `git diff $(git merge-base origin/main HEAD)` e os arquivos novos com `git ls-files --others --exclude-standard`. Pode rodar os testes para ver a saída completa.

Os testes de aceite foram escritos pelo planejador e estão travados; o foco é o que o executor escreveu.

## Faz
1. Para cada teste unitário novo, julga: "esse teste falharia se a lógica estivesse errada?" e aponta asserções frouxas (`toBeDefined()`, só "não lançou erro", contar chamadas em vez de checar o estado, valor esperado recalculado como o código calcula).
2. Para duas regras da spec, testa um valor que ninguém citou (outro lado da borda, vazio, muito grande) como teste descartável.
3. Aponta lógica no diff que nenhum teste exercita.

## Devolve
Cada achado com `arquivo:linha`, o ID do checklist que ele reprova (ou "lógica sem teste") e o problema. Sem achados: "sem achados". Cada achado reprova o item correspondente.

Quando o prompt pedir para gravar o resultado (caso do `/k-build`):
- escreva os achados na seção `## Verificador independente` do `validation-report.md`;
- desmarque, no relatório e no checklist, cada item que um achado reprova;
- preencha `## Resultado`: APROVADO só com todos os portões de contrato e determinísticos verdes, 100% do checklist e nenhum achado; senão REPROVADO.

Responda só com o resultado e a lista de achados.
