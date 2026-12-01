# Resposta à proposta de embeddings (01/12/2026, versão 4) — agente_nw, 01/12/2026

O agente_nw recebeu a proposta só para informação. Tudo abaixo foi conferido por leitura do código, da configuração e do banco `dados/agente.db` deste repositório, no MacBook Pro. Nada foi alterado em código, configuração ou banco.

## 1. Situação real do embedding neste projeto

| Item | Situação real | Origem |
|---|---|---|
| Modelo e versão | `bge-m3` nos dois perfis de máquina (`air16` e `pro48`). A configuração recusa perfis com modelos de embedding diferentes. A versão fixada do modelo (digest no Ollama) **não é gravada** nem foi conferida (seção 7) | `config/llm_routing.yaml` (`embeddings.modelo`); `agente_nw/nucleo/modelos/configuracao.py`, linhas 118 a 121 |
| Onde roda | Ollama, por `POST /api/embed`. No Pro, servidor compartilhado da porta 11435. Mesmo com provedor de API cadastrado para a geração, o embedding continua no Ollama local | `config/local.yaml` (`ollama_url`); `agente_nw/nucleo/llm.py`, `ClienteOllama.embeddar` e `_ClienteApiBase.embeddar` |
| Janela por trecho | 8.192 tokens (`LIMITE_TOKENS_EMBEDDING`, tirado de `bert.context_length` do `/api/show`) | `agente_nw/nucleo/llm.py`, linha 50 |
| Tamanho do vetor | 1.024 posições, conferidas a cada resposta. As tabelas são `vec0` com `float[1024]` | `agente_nw/nucleo/llm.py` (`embeddar`); `scripts/migracoes/001_inicial.sql`, linhas 155 a 158 |
| Unidade | Não há parágrafo nem documento jurídico. Quatro tabelas, uma por unidade: `vetor_item` (notícia: título e texto), `vetor_tema` (tema: nome, descrição e sinônimos), `vetor_assunto` (centróide do assunto, agrupamento de notícias) e `vetor_perfil` (centróide do contato). A unidade é a tabela, sem campo próprio | `scripts/migracoes/001_inicial.sql` e `019_proveniencia.sql` |
| Divisão do texto longo | Partes consecutivas que, juntas, reconstroem o texto original (a divisão confere isso e falha se não reproduzir). **Com sobreposição de 500 caracteres** entre partes. Orçamento conferido antes pelo estimador (2,0 tokens por palavra) e depois pela contagem do servidor (`prompt_eval_count`) em cada parte. Se o servidor recusar, o orçamento cai à metade, até 4 vezes | `agente_nw/nucleo/texto_integral.py` (`SOBREPOSICAO = 500`, `MAX_DIVISOES = 4`, `dividir`, `processar_dividindo`); `agente_nw/nucleo/llm.py` (`embeddar_em_partes`) |
| Consolidação | Texto dividido: média dos vetores das partes, ponderada pelo número de caracteres de cada parte e normalizada. Centróide do assunto: média simples, sem normalizar, dos vetores dos itens do grupo. Centróide do contato: não é média; é o vetor do texto dos 20 fatos mais recentes juntos (ou da ficha, sem fatos). Perfil do usuário: média ponderada dos vetores dos temas, por peso e nível | `agente_nw/nucleo/texto_integral.py` (`consolidar_vetores`); `agente_nw/nucleo/vetores.py` (`centroide`); `agente_nw/nucleo/database/queries/perfis.py` (`calcular_centroide_do_contato`, `_MAXIMO_FATOS_NO_CENTROIDE = 20`) |
| Modelo e método gravados | Em `vetor_tema`, `vetor_assunto` e `vetor_perfil`: o campo `modelo_embedding` guarda modelo e versão do método (`bge-m3#criterio-2026-11-16-1`), e a leitura só aceita a marca atual. Em `vetor_item`: **nenhuma marca** | `agente_nw/nucleo/llm.py` (`VERSAO_CRITERIO_VETOR`, `identificador_do_vetor`, `modelo_embedding`); `scripts/migracoes/019_proveniencia.sql`, linha 14 |
| Modelo de reserva | Nenhum. Falha no embedding sobe como exceção e nenhum vetor parcial é gravado | `agente_nw/nucleo/llm.py` (`embeddar_em_partes`); `config/llm_routing.yaml` |
| Volume | 511 vetores de item (de 712 itens), 413 de assunto (de 413), 5 de contato (de 2.202 perfis importados), 0 de tema (de 159). Todos os 418 centróides marcados estão com a marca antiga `bge-m3`, anterior ao critério atual. Por isso o código os trata como ausentes até a regravação autorizada (pendências [089-2] e [095-1] do PLAN) | Contagem só de leitura em `dados/agente.db` (alterado pela última vez em 16/11/2026), tabelas `*_rowids` e `*_auxiliary` |

## 2. Correções aos dados da proposta

1. **E1, referência ao agente_nw.** A proposta diz que o projeto "grava o modelo em cada vetor e filtra por ele na leitura", citando `perfil/configurador.py` e `perfil/inferencia.py`. Há três correções:
   - A marca leva o modelo **e a versão do método** (`bge-m3#criterio-2026-11-16-1`). Ela cobre a lacuna que a proposta aponta no lex_hub e no pandora_96 (`agente_nw/nucleo/llm.py`, `identificador_do_vetor`).
   - Não vale para **todo** vetor: `vetor_item`, a maior tabela (511 vetores), não tem marca (`scripts/migracoes/019_proveniencia.sql`, linha 14).
   - Os dois arquivos citados tratam só do vetor de tema. O mecanismo está em `agente_nw/nucleo/llm.py` e nas consultas `nucleo/database/queries/assuntos.py`, `perfis.py` e `temas.py`.
2. **Situação atual, linha "cervello, agente_nw".** A janela de "cerca de 8 mil tokens" está certa (8.192). Falta dizer que o agente_nw divide com sobreposição de 500 caracteres e consolida pela média ponderada pelo tamanho e normalizada (`agente_nw/nucleo/texto_integral.py`). A unidade não é "acervo pessoal" em geral: são quatro tabelas distintas (seção 1).

## 3. Decisões

| Padrão | Decisão | Fundamento |
|---|---|---|
| E1 | Adapta | Os centróides já gravam modelo e versão do método, e a leitura filtra pela marca atual. Faltam a marca em `vetor_item` e a versão fixada do modelo (digest). A unidade continua dada pela tabela, que já separa as quatro unidades sem ambiguidade. |
| E2 | Adapta | O texto inteiro já é coberto, com divisão que se confere ao reconstruir o original. A sobreposição (500 caracteres) é fixada no código e entra na versão do critério. Cada parte é conferida pela contagem do servidor depois do envio. Lacuna: o pedido ao `/api/embed` ainda não envia `truncate: false`; se o servidor usar janela menor que 8.192, a contagem refletiria o texto já cortado e passaria (pendência [094-1], P-046). |
| E3 | Não se aplica | O acervo é de notícias, perfis de rede social e conversas, sem ementas, acórdãos ou lei transcritos. Não há média dominada por transcrição a separar. |
| E4 | Não se aplica | Já usa `bge-m3` nos dois perfis. Nada a trocar. |
| E5 | Não se aplica | Não busca no acervo de outros projetos e nenhum projeto busca no dele. |
| E6 | Não se aplica | Nenhuma troca de modelo ou de consolidação está em avaliação. |
| E7 | Aceita | Já cumprido: sem modelo de reserva, a configuração recusa modelos de embedding diferentes entre perfis, e a falha sobe sem gravar vetor. |
| E8 | Não se aplica | O projeto usa embedding. |

## 4. Separação entre caso e transcrição (E3), se aceita ou adaptada

Não se aplica. O E3 não foi aceito nem adaptado (seção 3).

## 5. Soluções deste projeto que servem aos outros

- solução reaproveitável: modelo e versão do método num só campo gravado com o vetor; vetor de outra versão é tratado como ausente na leitura e fica no banco, sem regravação automática — `agente_nw/nucleo/llm.py` (`identificador_do_vetor`, `VERSAO_CRITERIO_VETOR`)
- solução reaproveitável: divisão do texto inteiro com sobreposição registrada, conferência de que as partes reconstroem o original, e conferência de cada parte pela contagem do servidor, com nova divisão pela metade quando recusada — `agente_nw/nucleo/texto_integral.py` e `agente_nw/nucleo/llm.py` (`embeddar_em_partes`)
- solução reaproveitável: medir o dano de vetores gravados por critério antigo e refazê-los numa cópia do banco antes de tocar no real — `agente_nw/manutencao/reprocessamento.py` (`medir-dano`, `reprocessar`)

## 6. Execução proposta

Briefs que este projeto escreveria, nesta ordem, só depois da aprovação desta resposta:

1. **Marca em `vetor_item` e versão fixada do modelo (E1).** Migração para a coluna `modelo_embedding` em `vetor_item`, leitura filtrando por ela e digest do `bge-m3` na marca. Ocupa o Ollama só numa consulta ao `/api/show`.
2. **Embedding com `truncate: false` e janela explícita (E2, P-046).** Primeiro mede o comportamento do servidor com um texto acima da janela; corrige só se houver corte. A medição carrega o `bge-m3` (cerca de 1,2 GB) na 11435 e passa pelo porteiro.
3. **Regravação dos vetores no banco real.** Já está pendente ([095-1]) e depende de autorização escrita no PLAN. Ocupa o Ollama compartilhado por um lote curto: cerca de 930 vetores com `bge-m3`, consultando o porteiro em modo lote. Convém rodar depois dos dois anteriores, para regravar uma vez só com a marca completa.

## 7. Pendências e limites desta resposta

- **Versão fixada do `bge-m3`.** Não conferida: o Ollama do Mac não é alcançável desta sessão de leitura, e o projeto não grava o digest.
- **Banco do MacBook Air.** Não conferido: está em outra máquina. As contagens da seção 1 são só do `dados/agente.db` do Pro, alterado pela última vez em 16/11/2026.
- **Corte silencioso no servidor (P-046).** Não medido: a medição anterior não respondeu em 300 s. Por isso a cobertura do texto inteiro no E2 fica condicionada.
- **Execução.** Nenhum código ou teste foi executado; tudo veio de leitura.
- **Correção da tabela anterior no PLAN.** A tabela registrada mais cedo em `docs/PLAN_agente_nw.md` ("Respostas a propostas da central") tem três afirmações que esta conferência corrige:
  - as partes têm sobreposição de 500 caracteres, e não "sem sobreposição";
  - cada parte é conferida pela contagem do servidor, e não só pelo estimador;
  - a marca não está em `vetor_item`.
  
  Esta resposta substitui aquela tabela.
