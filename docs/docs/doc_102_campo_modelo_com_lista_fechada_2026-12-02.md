# Relatório 102 — campo `Modelo` com lista fechada e Opus de reserva do Fable

## O que mudou

- Pré-voo da série aceita só `fable`, `opus`, `sonnet`, `haiku` (sem diferença de caixa); `local:<modelo>` é recusado com o motivo da decisão 2.
- Mapa cabeçalho → `claude --model` em `MODELOS`, com a reserva em `RESERVAS`, no pré-voo. O nome do Fable é o apelido `fable`, tirado do `claude --help` (2.1.335): "Use an alias for the latest model (e.g. 'fable', 'opus', or 'sonnet')".
- Reserva: roda o Opus uma vez quando a sessão devolve `is_error` com mensagem de modelo indisponível, sem commit novo e sem `logs/entregue_<NNN>_*`. A saída da segunda sessão fica em `<NNN>.reserva.json`.
- Forma do erro conferida com um modelo inexistente: `is_error: true`, `subtype: "success"`, `api_error_status: 404`, `result: "There's an issue with the selected model (...)"`. A forma de um Fable **suspenso** não foi observada.
- `STATUS.txt` cita o modelo na linha de entrega e na de parada.
- `/executar` confere o campo `Modelo` no passo 1.
- Defeito antigo corrigido no mesmo arquivo: em máquina com vírgula decimal, `awk` lia o total `0,5000` como dois argumentos e o custo somado zerava a partir da segunda sessão. A soma passou a usar `LC_ALL=C` (o custo sai com ponto). Prova: `awk 'BEGIN{printf "%.4f\n", 0,5000 + 0.5}'` imprime `0,0000`.

Algum texto é analisado só em parte? Não se aplica: o brief não lê, monta nem envia texto a modelo, embedding ou filtro do produto.

**Brief 101:** o item "se ainda estiver fora do git" não foi cumprido. Sidarta pediu o descarte do arquivo e o moveu para fora do repositório (`~/Desktop/`); ele não entra no commit.

## Saídas

Testes antes do código: 6 dos novos falhavam.

`.venv/bin/pytest tests/test_executar_serie.py -q`

```
................................                                         [100%]
32 passed in 55.29s
```

`grep -n "fable\|opus\|sonnet\|haiku" scripts/executar_serie.sh`

```
94:MODELOS = {"fable": "fable", "opus": "opus", "sonnet": "sonnet", "haiku": "haiku"}
95:RESERVAS = {"fable": "opus"}
```

Além dos 7 casos da seção 4 há um oitavo (modelo indisponível depois de commitar não repete). Nenhuma asserção antiga foi editada; o `claude` falso ganhou dois modos e a leitura de `--model`.

## RELATÓRIO FINAL
- Brief executado: 102
- Arquivos criados: `docs/docs/doc_102_campo_modelo_com_lista_fechada_2026-12-02.md`; já no disco e levados ao git: o brief 102 e a resposta de coordenação.
- Arquivos alterados (com resumo da mudança em uma linha cada):
  - `scripts/executar_serie.sh`: lista fechada, reserva, modelo no `STATUS.txt`, soma do custo.
  - `tests/test_executar_serie.py`: 8 testes novos.
  - `.claude/skills/executar/SKILL.md`: conferência do campo `Modelo`.
  - `docs/PLAN_agente_nw.md`: Resumo, Backlog e Done.
  - `AGENTS_agente_nw.md`, `docs/briefs/_modelo_agente_nw.md`: alterados pelo Cowork, sem edição.
- Arquivos preservados literalmente na área afetada: `scripts/agente_entregar.sh`, `scripts/commitar.sh`, `.claude/serie.settings.json`.
- Script de verificação (o gate; saída colada, rodado antes da entrega e de novo dentro dela):

```
ruff check: ok
ruff format: ok
mypy: ok
pytest: ok (1359 passed, 5 deselected in 105.33s (0:01:45))
```

- Comandos executados: `pytest tests/test_executar_serie.py -q`, `scripts/verificar.sh` (a primeira vez falhou em linha longa do teste, corrigida), `scripts/verificar_auditoria_texto.py`, `claude --help`, `claude -p` com modelo inexistente (custo 0), `scripts/agente_entregar.sh 102`.
- Manifesto do commit:

`logs/arquivos_102.txt`

```
scripts/executar_serie.sh
tests/test_executar_serie.py
.claude/skills/executar/SKILL.md
AGENTS_agente_nw.md
docs/briefs/_modelo_agente_nw.md
docs/coordenacao/resposta_proposta_ias_por_tarefa_agente_nw_2026-12-02.md
docs/PLAN_agente_nw.md
docs/briefs/brief_102_campo_modelo_com_lista_fechada_e_reserva_do_fable_2026-12-02.md
docs/docs/doc_102_campo_modelo_com_lista_fechada_2026-12-02.md
```

`logs/commit_102.txt`

```
feat(serie): campo Modelo com lista fechada e Opus de reserva do Fable (brief 102)

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
```

- Pendências e decisões que ficaram abertas: ver Lacunas.
- Modelo que executou, gate e tentativas (§13): `sonnet` · verde · 1 entrega pelo `scripts/agente_entregar.sh`
- Resumo, Doing, Backlog e Done do `docs/PLAN_agente_nw.md` atualizados: sim

## Lacunas

| # | Lacuna | Destino | Impacto |
|---|---|---|---|
| 1 | `scripts/verificar_auditoria_texto.py` devolve 5 inconsistências (contagem de linhas de `executar_serie.sh` e do teste, 3 ocorrências sem destino); o brief não autoriza atualizar o relatório 079 | dívida | nice |
| 2 | A mensagem do Claude Code para um Fable suspenso não foi observada; o reconhecimento se baseia na de modelo inexistente e em termos prováveis. Outra frase faz a série parar, sem tentar o Opus | dívida | degrada |
