# Brief 102 — Campo `Modelo` com lista fechada e Opus de reserva do Fable

**Repositório:** `/Users/sidarta48/github/agente_nw`
**Conjunto:** nenhum (brief isolado, direto na `main`)
**Arquivos-alvo:**
- `scripts/executar_serie.sh`
- `tests/test_executar_serie.py`
- `.claude/skills/executar/SKILL.md`
- já alterados pelo Cowork em 2026-12-02, **só entram no manifesto, sem edição**: `AGENTS_agente_nw.md` (§8, §10 e §13 novo), `docs/briefs/_modelo_agente_nw.md` (linha `Modelo`), `docs/coordenacao/resposta_proposta_ias_por_tarefa_agente_nw_2026-12-02.md` (novo), `docs/PLAN_agente_nw.md`
- se ainda estiver fora do git quando este brief rodar: `docs/briefs/brief_101_embedding_sem_corte_e_regravacao_dos_vetores_2026-12-02.md`, sem edição (só para a árvore ficar limpa)
- o relatório, o manifesto e o PLAN
**Seções a ler:** AGENTS §8, §10 e §13; `docs/coordenacao/resposta_proposta_ias_por_tarefa_agente_nw_2026-12-02.md`
**Modelo:** sonnet
**Esforço:** médio
**Teste de aceite:** `tests/test_executar_serie.py` com os casos da seção 4
**Depende de:** nada
**Ordem em série:** livre. Este brief roda com `/executar 102`, **fora de série**: ele leva ao git uma mudança do `AGENTS_agente_nw.md`, que a série nunca faz sozinha (AGENTS §10). Roda antes de qualquer outro brief, porque os documentos alterados pelo Cowork deixam a árvore suja e o `agente_entregar.sh` de outro brief pararia.
**Data:** 2026-12-02

---

## 1. Objetivo em uma frase

A série e o `/executar` passam a aceitar no campo `Modelo` só `fable`, `opus`, `sonnet` ou `haiku`, rodam o Opus quando o Fable não estiver disponível e registram o modelo que de fato executou cada brief.

## 2. Decisões

Sidarta acolheu em 2026-12-02 estes pontos da proposta da central (resposta em `docs/coordenacao/`). O executor não os reabre.

1. **Lista fechada.** Valores aceitos: `fable`, `opus`, `sonnet`, `haiku`, sem diferença entre maiúscula e minúscula (os briefs antigos escrevem `Opus` e `Sonnet`). Qualquer outro valor, incluindo `terminal` e `local:<modelo>`, recusa a série inteira no pré-voo, como já acontece com o campo ausente. Razão: nunca há modelo padrão silencioso.
2. **`local:<modelo>` recusado com motivo próprio:** "modelo local ainda não liberado neste projeto (AGENTS §13, linha L2)". Razão: a linha só vale depois do teste no `pandora_96` e de uma comparação aqui.
3. **Reserva do Fable.** Brief com `fable` roda com o nome de modelo do Fable que o Claude Code aceita. Se a sessão terminar com erro de modelo indisponível (sem acesso, não encontrado, suspenso) e **sem** prova de entrega (nenhum `logs/entregue_<NNN>_*`, nenhum commit novo), a série roda o mesmo brief uma vez com `opus`. Qualquer outra falha segue a regra de hoje: a série para. Razão: o acesso ao Fable já ficou suspenso de 12/06 a 01/07/2026, e uma série noturna não deve parar por isso.
4. **Modelo que de fato rodou.** A linha do brief no `STATUS.txt` passa a citar o modelo: `NNN entregue <hash> (modelo: sonnet)` ou `(modelo: opus, reserva do fable)`. A linha de parada também. O relatório do brief traz modelo, gate e tentativas pelo AGENTS §8, escrito pelo executor.
5. **Um lugar só para o nome do modelo.** O mapa valor do cabeçalho → nome passado a `claude --model` fica num único dicionário do pré-voo. O executor confere, por `claude --help` ou pela documentação do Claude Code instalada, o nome aceito para o Fable (apelido `fable` ou o identificador completo `claude-fable-5-2`) e escreve no relatório de onde tirou.
6. **`/executar` interativo.** O passo 1 da skill passa a conferir o campo `Modelo` contra a mesma lista; fora dela ou ausente, a primeira linha da resposta é `PAROU:` com o motivo. A skill não troca de modelo nem confere qual modelo está rodando.

## 3. Escopo (arquivos)

| Arquivo | Criar / alterar | O que muda |
|---|---|---|
| `scripts/executar_serie.sh` | alterar | lista fechada no pré-voo (decisões 1, 2 e 5); reserva do Fable (3); modelo no `STATUS.txt` (4) |
| `tests/test_executar_serie.py` | alterar | casos da seção 4; nenhuma asserção antiga editada |
| `.claude/skills/executar/SKILL.md` | alterar | conferência do campo `Modelo` no passo 1 (decisão 6) |
| documentos já alterados pelo Cowork | só manifesto | entram no commit como estão |

## 4. Testes

Com o `claude` falso que o `tests/test_executar_serie.py` já usa:

1. Cabeçalho com `Modelo: terminal` → série recusada antes de chamar o Claude Code, motivo cita o valor.
2. `Modelo: local:qwen3-coder:30b` → recusada com o motivo da decisão 2.
3. `Modelo: Opus` (maiúscula) → aceito; a chamada leva `--model opus`.
4. `Modelo: fable` e o falso devolvendo erro de modelo indisponível sem entregar → segunda chamada com `--model opus` para o mesmo brief; entregue; `STATUS.txt` com `(modelo: opus, reserva do fable)`.
5. `Modelo: fable` e o falso falhando por outro motivo (por exemplo `PAROU:`) → a série para sem tentar o Opus.
6. `Modelo: fable` e o falso entregando → uma chamada só, com o nome do Fable do mapa; `STATUS.txt` com `(modelo: fable)`.
7. `STATUS.txt` de um brief `sonnet` entregue traz `(modelo: sonnet)`.

Este brief não lê, monta nem envia texto a modelo, embedding ou filtro do produto; a pergunta do AGENTS §4 é respondida "não se aplica", com essa razão.

## 5. Fora de escopo

- Execução por modelo local (`local:<modelo>`): sem número, depois da linha L2 liberada (AGENTS §13).
- Ferramentas das linhas L3, L4 e L6: ficam fora deste repositório (AGENTS §13).
- Contagem automática de tentativas pelo `agente_entregar.sh`: sem número; por ora, o executor escreve no relatório.

## 6. Passos de execução

1. Conferir a seção "Depende de" e que os documentos listados nos arquivos-alvo como "só manifesto" estão alterados e não são editados.
2. Escrever os testes da seção 4.
3. Implementar a seção 3.
4. Escrever o relatório em `docs/docs/doc_102_campo_modelo_com_lista_fechada_2026-12-02.md` e o manifesto em `logs/commit_102.txt` e `logs/arquivos_102.txt`, com todos os arquivos-alvo.
5. Entregar por `scripts/agente_entregar.sh 102` (AGENTS §5 e §8).

## 7. Critérios de aceite

- `pytest tests/test_executar_serie.py -q` verde, com os 7 casos novos e os antigos sem asserção editada; saída colada.
- Gate verde dentro do `scripts/agente_entregar.sh`; saída colada.
- `grep -n "fable\|opus\|sonnet\|haiku" scripts/executar_serie.sh` mostra o mapa num lugar só; saída colada.
- Relatório com a linha "Modelo que executou, gate e tentativas" do AGENTS §8.
