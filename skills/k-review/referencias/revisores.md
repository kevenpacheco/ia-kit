# Revisores do k-review

Usado pelo `/k-review` (passo 2) e pelo `/k-build` (passo 7, onda 1). Cada revisor é um subagente **somente de leitura** com `model: sonnet`, disparado na mesma mensagem que os outros, sem o raciocínio de quem implementou.

## Prompt de cada revisor

Monte assim, trocando o foco pelo da tabela:

> Você é o revisor de **<revisor>** da spec `<slug>`, rodada `<n>`. Somente leitura: não altere nenhum arquivo.
> Obtenha a mudança com `git diff $(git merge-base origin/main HEAD)` e os arquivos novos com `git status --short`. Leia `<pasta da spec>/spec.md`, `<pasta da spec>/plan.md` (ou a seção `## Plano` do `spec.md`, no trabalho pequeno), o `CODING_STANDARDS.md` (se existir) e o arquivo de instruções do projeto (`CLAUDE.md` ou `AGENTS.md`).
> Foco: <foco da tabela>.
> Responda em até 400 palavras. Cada achado com `arquivo:linha`, problema, severidade (blocker | should fix | nice to have) e eixo (padrões | spec). Blocker é só o que impede o commit: vulnerabilidade, quebra de comportamento, mudança fora do escopo, requisito da spec faltando, caminho novo sem teste. Sem achados: "sem achados".

## Revisores

| Revisor | Foco |
|---|---|
| Segurança | OWASP Top 10, segredos/credenciais no diff, sanitização de entrada, autenticação e autorização |
| Arquitetura (eixo padrões) | aderência às convenções do arquivo de instruções e do `CODING_STANDARDS.md`, separação entre domínio, casos de uso e infraestrutura, injeção de dependência; smells como julgamento (abaixo) |
| Aderência à spec (eixo spec) | (a) o que o `spec.md` pede e está faltando ou pela metade; (b) comportamento que ninguém pediu, alteração fora do escopo ou arquivo fora do mapa do `plan.md`; (c) o que parece implementado mas está errado. Cada achado cita a linha da spec |
| Performance & testes | consultas N+1, perda de desempenho, caminho novo sem teste unitário ou de integração |

**Smells** (questão de julgamento, nunca violação dura; inclua no foco do revisor de arquitetura): Mysterious Name, Duplicated Code, Feature Envy, Data Clumps, Primitive Obsession, Repeated Switches, Shotgun Surgery, Divergent Change, Speculative Generality, Message Chains, Middle Man, Refused Bequest. A regra documentada do repositório tem precedência; o que lint ou formatador já força fica de fora.

Trabalho pequeno (spec de uma linha): só o revisor de aderência à spec.
