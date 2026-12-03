# Brief 103 — Recertificar o script da série no relatório 079 e zerar o verificador

**Repositório:** `/Users/sidarta48/github/agente_nw`
**Conjunto:** nenhum (brief isolado, direto na `main`)
**Arquivos-alvo:**
- `docs/docs/doc_079_auditoria_texto_por_inteiro_2026-11-08.md` (só a seção 6 e o apêndice A, nas linhas destes dois arquivos)
- o relatório, o manifesto e o PLAN
**Seções a ler:** AGENTS §4 (texto por inteiro) e §13; relatório 079, seção 6 (linhas de `scripts/executar_serie.sh` e `tests/test_executar_serie.py`) e seção 8 (apêndice A); relatório 102, lacuna 1
**Modelo:** sonnet
**Esforço:** baixo
**Teste de aceite:** `python3 scripts/verificar_auditoria_texto.py` termina com 0 inconsistências
**Depende de:** brief 102 entregue (commit `a1803fb`)
**Ordem em série:** livre
**Data:** 2026-12-03

---

## 1. Objetivo em uma frase

O verificador da auditoria de texto por inteiro volta a zero, com o relatório 079 refletindo as mudanças do brief 102 no script da série e no teste dele.

## 2. Decisões

1. **Autorização de Sidarta (2026-12-03):** este brief pode atualizar a seção 6 (contagem de linhas) e o apêndice A (destino das ocorrências novas) do relatório 079, **só** para `scripts/executar_serie.sh` e `tests/test_executar_serie.py`, sem criar ponto novo nem aprovar exceção. Razão: é a mesma autorização dada aos briefs 080, 086 e 100; o brief 102 não a tinha.
2. **As cinco inconsistências a resolver** (saída do verificador em 2026-12-03, depois do commit `a1803fb`):
   - `scripts/executar_serie.sh`: tabela diz 290/290 linhas, o arquivo tem 331;
   - `tests/test_executar_serie.py`: tabela diz 441/441, o arquivo tem 557;
   - ocorrências sem destino em `scripts/executar_serie.sh:112` (`sys.argv[1:]`, os números de brief da linha de comando), `:126` (`.split()[0]` no rótulo `Modelo` do cabeçalho) e `:128` (`.split()[0]` no rótulo `Esforço`).
   O executor confere, lendo as linhas, que as três ocorrências são cortes não analíticos (lista de argumentos e primeira palavra de um rótulo do cabeçalho do brief; nenhum texto de conteúdo chega a modelo, embedding ou filtro) e as cita no apêndice A com esse destino. Se alguma não for, **para** e descreve no relatório: só Sidarta aprova exceção.
3. **O estado de certificação dos dois arquivos não muda** (`CERTIFICADO`), salvo se a leitura inteira do arquivo mostrar corte de texto de conteúdo; nesse caso, para e descreve.

## 3. Escopo (arquivos)

| Arquivo | Criar / alterar | O que muda |
|---|---|---|
| `docs/docs/doc_079_auditoria_texto_por_inteiro_2026-11-08.md` | alterar | seção 6: contagem de linhas dos dois arquivos, e a justificativa do script citando a lista fechada do campo `Modelo` (brief 102); apêndice A: destino das três ocorrências |

Nenhum código de produção, script ou teste muda.

## 4. Testes

Não há teste novo. O critério é o verificador: antes, 5 inconsistências; depois, 0. Este brief não lê, monta nem envia texto a modelo, embedding ou filtro; a pergunta do AGENTS §4 é respondida "não se aplica", com essa razão.

## 5. Fora de escopo

- Tornar permanente a autorização da decisão 1 para qualquer brief (mudança do AGENTS §4): sem número, decisão de Sidarta.
- Lacuna 2 do relatório 102 (mensagem real de Fable suspenso): sem número; só se resolve observando a mensagem real.

## 6. Passos de execução

1. Conferir a seção "Depende de" (`git log --oneline | grep a1803fb`).
2. Rodar `python3 scripts/verificar_auditoria_texto.py` e colar a saída (as 5 inconsistências).
3. Ler inteiros `scripts/executar_serie.sh` e `tests/test_executar_serie.py`; atualizar a seção 6 e o apêndice A do relatório 079 (decisões 2 e 3).
4. Rodar o verificador de novo e colar a saída (0 inconsistências).
5. Escrever o relatório em `docs/docs/doc_103_recertificar_executar_serie_no_079_2026-12-03.md` e o manifesto; entregar por `scripts/agente_entregar.sh 103` (AGENTS §5 e §8).

## 7. Critérios de aceite

- Verificador com 0 inconsistências e os mesmos 5 pontos aguardando decisão de antes; saída colada.
- `git diff --stat` do commit mostra só o relatório 079, o relatório 103, o PLAN e o próprio brief; saída colada.
- Gate verde dentro do `scripts/agente_entregar.sh`; saída colada.
