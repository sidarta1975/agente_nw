---
name: executar
description: Executa um brief do agente_nw de ponta a ponta (testes, código, gate, commit, push, relatório). Uso /executar <NNN>.
disable-model-invocation: true
argument-hint: "<NNN>"
---

# /executar $ARGUMENTS

Execute o brief `$ARGUMENTS` sozinho, nesta ordem. Não peça ao usuário para rodar comando nenhum.

1. Abra `docs/briefs/brief_$ARGUMENTS_*.md`. Se não existir no disco, pare e diga isso. Confira o campo `Modelo` do cabeçalho: só valem `fable`, `opus`, `sonnet` ou `haiku`, sem diferença entre maiúscula e minúscula (AGENTS §13). Ausente ou fora da lista (`terminal`, `local:<modelo>`), pare: a primeira linha da resposta é `PAROU:` com o motivo. Não troque de modelo nem confira qual modelo está rodando.
2. Leia `AGENTS_agente_nw.md` (é o AGENTS deste projeto; o Claude Code não o carrega sozinho, por causa do nome) — §1 inteiro — e as seções citadas em "Seções a ler" do brief. Confira a linha "Depende de"; se não estiver satisfeita, pare.
3. Escreva o teste de aceite e os testes do brief **antes** do código.
4. Implemente só nos arquivos-alvo do brief.
5. Rode os testes do brief (`pytest tests/test_x.py -q`) até passarem.
6. Grave, antes de entregar:
   - o relatório `docs/docs/doc_$ARGUMENTS_<slug>_<data>.md`, com o bloco do AGENTS §8, a saída dos comandos colada e, no fim, a seção `## Lacunas` em tabela (`# | Lacuna | Destino | Impacto`; destino: backlog, pendência, dívida, decisão ou nenhum; sem lacunas: `Sem lacunas.`). Não copie lacunas para o PLAN à mão: o `agente_entregar.sh` faz isso;
   - as linhas Resumo, Doing e Done do `docs/PLAN_agente_nw.md`;
   - o manifesto: `logs/commit_$ARGUMENTS.txt` (mensagem do commit) e `logs/arquivos_$ARGUMENTS.txt` (um caminho por linha, só o que entra no commit). Entram sempre: o relatório, o `docs/PLAN_agente_nw.md` e o próprio brief se ainda não estiver no git (todos os `.md` de `docs/` são versionados).
7. Rode `scripts/agente_entregar.sh $ARGUMENTS`. Ele roda o gate, commita só o manifesto e faz o push. Se falhar, corrija a causa e rode de novo, **no máximo 3 vezes**. Na terceira falha, pare e descreva no relatório o que falhou.
8. Termine com três linhas:
   - o caminho do relatório;
   - o que foi feito, com o hash do commit;
   - `Nada para você.` ou só o que exige Sidarta: teste com pessoa real, login em rede social, decisão de produto.
   - Se parou sem entregar (brief ausente, "Depende de" não satisfeito, terceira falha do gate, ponto que só Sidarta decide), a primeira das três linhas começa com `PAROU:` e diz o motivo em uma frase. A série lê isso.

Regras que continuam valendo (a trava `.claude/hooks/guarda_comando.py` as impõe):
- git de escrita só por `scripts/agente_entregar.sh`; nunca `git add -A`;
- nunca o banco real (`agente.db`) nem leitura de rede social (`ler-rede-social`, `listas`, `pedir`, `extensao`);
- comandos de Sidarta não entram na resposta final, exceto quando a entrega parou na terceira falha.
- Em série, não há ninguém para responder: o que exigir resposta vira "Para você" e a série para, em vez de adivinhar.
