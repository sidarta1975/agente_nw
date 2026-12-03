# Resposta à proposta "IA adequada para cada tipo de tarefa de programação" (02/12/2026, segunda versão) — agente_nw, 02/12/2026

Decidida por Sidarta em 02/12/2026. Critério: só entra o que não prejudica os objetivos e a qualidade deste projeto. O que foi acolhido está no `AGENTS_agente_nw.md` §13 (e §8, §10), no modelo de brief e no brief 102, que leva a mudança à série. Conferido por leitura do repositório no MacBook Pro; nada foi alterado em código, configuração ou banco.

## 1. Campo `Modelo` com os valores da seção 1

**Adapta.** O campo `Modelo` já existe e foi ampliado; nenhum campo novo. Valores aceitos aqui: `fable` (reserva `opus`), `opus`, `sonnet`, `haiku`. Valor fora da lista ou ausente para a execução; o relatório registra modelo, gate e tentativas; a série registra o modelo que de fato rodou.

- `terminal` **não** é adotado: o dono decidiu em 25/10/2026 que comando automatizável é rodado pelo executor, e ele só recebe o que não dá para automatizar. Tarefa previsível vai num brief `haiku` ou dentro do brief que precisa dela. Aplicar migração no banco real segue exigindo autorização do dono.
- `haiku` executa brief só de leitura, medição e relatório, sem alterar código de produção.
- `local:<modelo>` fica recusado até a linha L2 ser liberada.

## 2. Linhas L1 a L6

Regras comuns acolhidas: só no Mac Pro de 48 GB; L1 a L3 nunca das 02:30 às 08:30 nem durante lote de classificação, **e também nunca na semana de medição de uso do agente_nw** (acréscimo deste projeto: um modelo de 22 GB no mesmo Ollama distorce os tempos medidos). Nenhuma linha vale antes de um teste aprovado pelo dono e registrado no PLAN.

| Linha | Decisão | Motivo |
|---|---|---|
| L1 | Aceita com condição | O dado de contato é de terceiros e fica na máquina. Só leitura, autorização a cada sessão, e só o `qwen3-coder:30b` já instalado: baixar 22 GB não se justifica para uso raro. |
| L2 | Aceita com condição | Depois do teste no `pandora_96` e de uma comparação aqui; duas falhas no gate devolvem o brief ao Sonnet. Até lá, a qualidade do código não corre risco. |
| L3 | Aceita com condição | A recusa em voz alta do arquivo que não cabe protege o princípio do texto por inteiro. A concordância é medida contra a certificação já conferida do relatório 079. |
| L4 | Aceita com condição | Experimento que nunca bloqueia o commit e sai se não acertar em 10 briefs. |
| L5 | Aceita | Opcional e fora da sessão. |
| L6 | Aceita com condição | Briefs e relatórios deste projeto podem citar contatos reais: no índice único, esses trechos só entram anonimizados. |

## 3. Sugestões da seção 5 dirigidas ao projeto

| Sugestão | Decisão | Motivo |
|---|---|---|
| `scripts/executar_serie.sh` recusar `Modelo` fora da lista | Aceita | Brief 102, que também faz a reserva do Fable e o registro do modelo no `STATUS.txt`. |
| Registrar no PLAN se a medição de uma semana começou | Aceita, sem mudança | Conferido: a medição (brief 042) não começou, e o PLAN já diz "não iniciado". |
| Enxugar regras acima de 30 KB | Não se aplica | O `AGENTS_agente_nw.md` tem 24 KB depois desta mudança. |
| Indicar o modelo em todo brief | Já cumprido | Nenhum brief do período sem indicação. |

## 4. Correção de dados da seção 4

- **Briefs de 02/11 a 02/12:** 18 Opus / 15 Sonnet / 0 sem indicação, contando o brief 101 de 02/12 (a proposta conta 17 Opus, sem ele).
- **"O desenvolvimento usa cópia do banco":** correto, mas a cópia feita pelo `copiar-banco` tem contatos reais. As condições de dado real (só leitura, autorização a cada sessão) valem também para ela.
- **Tamanho das regras:** 19 KB antes desta resposta, 24 KB depois.
