# AGENTS_agente_nw.md — agente_nw

> Coloque este arquivo na raiz do repositório. Claude Code lê antes de qualquer tarefa.
> Padrão herdado dos repositórios lex_hub, pandora_96 e claw_planalto (ferramenta externa, não clonada nesta máquina).

---

## 1. Papel do executor

Você implementa briefs. Não tem latitude criativa. Se o brief não cobre algo, pare e registre no relatório final como pendência — não invente.

O Claude Code carrega este arquivo sozinho no início da sessão (versão 2.1.277 ou posterior; sem `CLAUDE.md` na pasta). Antes de alterar qualquer coisa, leia: `docs/PLAN_agente_nw.md` até o fim de `## Dívidas conhecidas`; as seções do PLANO, da ARQUITETURA e das armadilhas citadas em "Seções a ler" no cabeçalho do brief; o brief; o código existente da área afetada. O histórico (`docs/historico/`) é consultado por busca, nunca lido inteiro. Não criar `CLAUDE.md` nem `CLAUDE.local.md` neste repositório: com eles, o Claude Code deixa de ler este arquivo.

## 2. Estrutura do repositório

Estrutura do repositório: `docs/ARQUITETURA_agente_nw.md` §2. Nome do pacote e da pasta é sempre `agente_nw`; desvio de nomenclatura é corrigido imediatamente.

## 3. Stack

Descrição (perfis `air16`/`pro48`, tarefas de LLM, embeddings): `docs/ARQUITETURA_agente_nw.md` §8. Aqui só o que é regra.

- Python 3.12 do Homebrew; Bash para utilitários.
- SQLite em modo WAL, arquivo único em `dados/agente.db`, nunca compartilhado entre processos.
- Ollama para inferência local, subido pelo próprio usuário fora do aplicativo (nunca o Ollama.app, nunca `brew services`), acessado pela `ollama_url` de `config/local.yaml`. Rodar `ollama list` antes de sugerir download.
- No Pro, **não subir servidor próprio**: `ollama_url` aponta para a instância compartilhada já existente (`http://127.0.0.1:11435`, mantida pelo `cervello`); nunca parar ou reiniciar essa instância a partir deste projeto.
- `think: false` obrigatório em toda tarefa; o perfil pode omitir a chave do payload com `enviar_think: false`, para modelos sem modo de raciocínio.
- Geração de texto por API (Anthropic, Gemini ou OpenAI) é opcional e só liga com uma chave cadastrada em `ia_api` (`config/local.yaml`) — sem chave, Ollama, como sempre. Embeddings continuam **sempre** no Ollama local, qualquer que seja o provedor de geração (a Anthropic não tem endpoint de embedding, e trocar de modelo invalidaria os centróides já gravados, brief 066). Quem decide o provedor é só `selecionar_cliente_llm` (`config/container.py`); nenhum outro lugar constrói cliente de LLM. Com chave cadastrada, o texto dos prompts — fatos do contato, trechos de WhatsApp, posts de rede social — sai da máquina e vai para o servidor do provedor escolhido.
- Antes de carregar um modelo no Ollama local (geração ou embeddings), o projeto consulta o `porteiro` (`~/github/porteiro_local`, uma vez por modelo por processo) — se não couber, espera até 15 min e roda assim mesmo; se o `porteiro` falhar ou não existir, roda como sempre. Nunca usado para trocar modelo, porta, ou para subir/parar o Ollama.
- Saída estruturada do LLM sempre em modo JSON com esquema (`format: json`); `num_ctx` explícito em toda chamada.
- Contratos: Pydantic v2 com `frozen=True`. Arquitetura hexagonal; dependências via `config/container.py`.
- Console web (`http://localhost:8765`) e ponte da extensão (`127.0.0.1:8766`) só em `127.0.0.1`.
- Coleta em rede social: extensão do Chrome do usuário (`extensao/`), comandada pelo programa por uma ponte local (`ponte/`, token por execução); nunca navegador separado. Uma rede por vez, com pausa entre páginas, na hora da consulta, com a sessão do próprio usuário. Ações fixas: `ola`, `abrir`, `estado`, `rolar`, `links`, `imagens`, `fechar`. As imagens publicadas são baixadas só para serem descritas por um modelo de visão (tarefa `descrever_imagem`); a imagem nunca é gravada, só a descrição.
- Agendamento: não existe. Nenhuma tarefa periódica. Toda execução é disparada explicitamente por Sidarta pelo console ou pela CLI.
- Testes: pytest. Tipagem: mypy strict. Lint: ruff. Suíte roda via `scripts/verificar.sh`, pelo executor, dentro do `scripts/agente_entregar.sh` (§6).

## 4. Regras de alteração

- Mudança cirúrgica: só o que o brief pede.
- Código funcionando não se altera sem evidência de defeito.
- Sem variantes de depuração, sem arquivos paralelos de módulos existentes.
- Sem hardcode de caminhos: resolução dinâmica.
- Texto de fonte externa (notícia, perfil) nunca é alterado ao ser armazenado; limpeza roda antes do hash de deduplicação, não sobre o texto guardado.
- Restrições são estruturais, não procedurais: o que não deve ser visto a jusante é bloqueado na origem, não filtrado depois.
- Antes de diagnosticar erro: "isso funcionava antes?" Responder essa pergunta antes de tocar em código.
- Toda alteração de tabela é uma migração numerada em `scripts/migracoes/`. Nenhum brief cria ou altera tabela fora de migração.
- Quem decide que tema cabe numa mensagem é o usuário (brief 046): o programa não descarta conteúdo por tema (política, saúde, religião…). Em troca, a redação nunca afirma sobre a pessoa o que ela não disse (opinião, posição, adesão), trata fato `[antigo]` ou `[de imagem]` como não atual, e o motor só entrega assunto com relação com o objetivo do pedido (`conector.consulta.minima` é piso necessário).
- **Texto por inteiro (brief 079).** Quando o projeto analisa um texto (notícia, página, mensagem, comentário, histórico, fato, pedido), analisa o texto inteiro. O princípio é do dono do projeto: só Sidarta aprova exceção, e só ele (ou um brief escrito por ele) escreve em `docs/EXCECOES_TEXTO_INTEGRAL.md`. O executor não aprova exceção nem marca ponto como aprovado. Sem linha no registro, o corte é violação. O verificador é `scripts/verificar_auditoria_texto.py`. Todo brief que lê, monta ou envia texto a modelo, embedding ou filtro responde, no relatório: **"algum texto é analisado só em parte?"** (sim, onde e com que aprovação; ou não, e a prova).
- Cada brief pode atualizar as listas de `tests/test_sem_corte_de_texto.py` e a tabela de cortes não analíticos do registro para os trechos que ele mesmo criar ou alterar, sem aprovar exceção nova — aprovar exceção continua sendo só de Sidarta.

## 5. Git

- **Proibido `git add -A`.** Adição arquivo por arquivo, com lista explícita.
- `git status` obrigatório antes de qualquer `add`; arquivo inesperado interrompe a operação.
- Trunk-based em `main`. Sem branches de longa duração, sem recursos avançados de git.
- O executor commita e faz push ao fim de cada brief, exclusivamente por `scripts/agente_entregar.sh`, que só commita com o gate verde e só os arquivos do manifesto. Git de escrita digitado direto continua bloqueado pela trava `.claude/hooks/guarda_comando.py`.
- Remoção de arquivo rastreado: `git rm`, com critérios explícitos e exclusão de `__init__.py`, `.gitkeep` e afins.
- O manifesto do commit é `logs/commit_<NNN>.txt` (mensagem) e `logs/arquivos_<NNN>.txt` (um caminho por linha), gravados pelo executor antes de entregar. `scripts/commitar.sh` é chamado pelo `agente_entregar.sh`; digitado direto pelo modelo, é bloqueado.

## 6. Tarefas não assistidas

Não existem. Nenhuma etapa do sistema — coleta RSS, extração, agrupamento, qualificação, cruzamento, cartão, leitura de rede social, geração do menu — roda sem que Sidarta a dispare explicitamente pelo console ou pela CLI. Cada disparo é isolado, corresponde a uma consulta com contexto e escreve no banco quando termina.

Requisitos que continuam valendo em toda execução, mesmo sob demanda: idempotência e retomada, log em arquivo, SQLite nunca compartilhado entre processos, desenvolvimento sempre em cópia (`agente_nw copiar-banco`) — o banco real só é tocado por operação autorizada por Sidarta.

A coleta de notícias é resiliente a bloqueio (brief 045): host que responde 429/503 fica em cooldown no banco (`coleta.cooldown_bloqueio_minutos`) e não recebe pedido nem em outro pedido nem depois de reiniciar; cada pedido faz poucas buscas (`coleta.max_consultas_por_pedido`), reaproveita termo buscado há pouco (`coleta.horas_reuso_termo`) e, com o Google bloqueado, cai no Bing News RSS (`coleta/rss/fonte_alternativa.py`, sem chave). Sem notícia nenhuma o pedido conclui com ganchos das publicações e dos temas, e a tela diz de onde vieram as notícias.

A leitura das listas do usuário nas redes (conexões, seguidos, amigos) é sob demanda e com cache local; nunca periódica. A extensão nunca abre mais de uma aba de rede social por vez, respeita `extensao.pausa_entre_paginas_s` entre páginas da mesma rede e só lê (abrir, rolar, ler texto e links): nenhuma ação na rede além disso.

**Nunca rodam sozinhos:** leitura de rede social, alteração de ficha de contato, operação no banco real.

O gate roda dentro do `scripts/agente_entregar.sh`, pelo executor. Teste direcionado (`pytest tests/test_x.py`) também é do executor. Testes que chamam o Ollama real levam o marcador `llm_real` e ficam fora do gate.

## 7. Comportamento do software

O usuário escreve um pedido em texto livre sobre uma pessoa ou um grupo e um objetivo. O sistema extrai quem, o quê, como e em que registro; reconhece ou cria o contato; decide sozinho o que buscar na notícia; localiza a pessoa nas redes do usuário com confirmação quando há dúvida; lê o que estiver disponível; seleciona assuntos e **redige o conteúdo**: sempre uma mensagem base nascida do objetivo e da pessoa (com uma peculiaridade dela) e, havendo notícia ligada ao pedido, ganchos de notícia adicionais (brief 047), tudo no registro da relação. Nenhum cadastro é pré-requisito: contato, perfil do usuário, temas, tags e fatos são criados e mantidos pelo sistema; o usuário corrige em texto e pode comentar cada mensagem e anotar o contato; a nota vira contexto da próxima redação (brief 050). Não existe envio de mensagem. A interface principal é a tela única do console (brief 039): o usuário escreve a frase, confirma a pessoa quando perguntado, recebe os ganchos, marca "usei" ou "não serve" e corrige em texto livre; as telas antigas (contatos, menu, temas, eu) ficam em "bastidores". O pedido roda em segundo plano, uma tarefa por vez, com `pedido.status` e `pedido.etapa`. Nunca rodam sozinhos: leitura de rede social, alteração de ficha de contato.

## 8. Relatório final obrigatório

Todo brief termina com este bloco preenchido, escrito no relatório do brief, `docs/docs/doc_<NNN>_<slug>_<data>.md`, e não na resposta da conversa. Sem ele, a sessão é considerada incompleta. A resposta final da sessão tem três linhas: o caminho do relatório, uma linha do que foi feito e `Nada para você.` ou só o que exige Sidarta (teste com pessoa real, login em rede social, decisão de produto). Comando para Sidarta digitar só aparece se a entrega parou na terceira falha do gate. Sem saída de comando colada no relatório, não se escreve que algo passou. O relatório termina com a seção `## Lacunas`, uma tabela `# | Lacuna | Destino | Impacto` (destino: `backlog`, `pendência`, `dívida`, `decisão` ou `nenhum`; sem lacunas: `Sem lacunas.`). O executor não copia lacunas para o `docs/PLAN_agente_nw.md` à mão: o `scripts/agente_entregar.sh` roda `scripts/agente_lacunas.py` e as leva ao Backlog, às Pendências, às Dívidas ou às Decisões em aberto.

Pendência só pode ser (a) decisão de produto, que cabe a Sidarta, ou (b) algo que exige a máquina ou a presença dele — login em rede social, teste com pessoa real, aprovação de limiar. Defeito, inconsistência, limpeza ou verificação que o executor consiga resolver ou rodar sozinho é resolvido antes do relatório, não listado. Quando um critério de aceite depende de rede social ou do modelo real, o executor roda o que está ao seu alcance (por exemplo `agente_nw listas ver --rede instagram --filtro a`) e cola a saída no relatório; o que fica para Sidarta é só o que exige Sidarta.

O executor roda o gate dentro do `scripts/agente_entregar.sh`, que só commita com ruff, mypy e pytest verdes, e cola no relatório a saída dos comandos. Se o gate falhar, corrige a causa e entrega de novo, no máximo 3 vezes; na terceira falha, para e descreve no relatório o que falhou.

```
## RELATÓRIO FINAL
- Brief executado:
- Arquivos criados:
- Arquivos alterados (com resumo da mudança em uma linha cada):
- Arquivos preservados literalmente na área afetada:
- Script de verificação (o gate, rodado pelo `scripts/agente_entregar.sh`; saída colada):
- Comandos executados:
- Manifesto do commit (`logs/arquivos_<NNN>.txt` e `logs/commit_<NNN>.txt`, conteúdo colado):
- Pendências e decisões que ficaram abertas:
- Modelo que executou, gate e tentativas (§13): `<modelo>` · verde/vermelho · N entrega(s) pelo `scripts/agente_entregar.sh`
- Resumo, Doing, Backlog e Done do `docs/PLAN_agente_nw.md` atualizados: sim/não
```

## 9. Certificação

Uma tarefa só está certificada quando: o gate fica verde dentro do `scripts/agente_entregar.sh` (commit e push feitos), escopo respeitado (nada além do brief), relatório final completo e Resumo, Doing, Backlog e Done do `docs/PLAN_agente_nw.md` atualizados. Auditoria independente em doze passes é aplicada ao fim de cada fase de implementação, com validação cruzada em outro modelo.

## 10. Briefs e numeração

- Briefs e DOCs seguem uma única sequência numérica. O próximo número é o maior encontrado em `docs/briefs/` e `docs/docs/`, mais um.
- Todo brief escrito no Projeto é gravado em `docs/briefs/` antes de ser executado. O executor não executa brief que não esteja no disco.
- O cabeçalho do brief segue `docs/briefs/_modelo_agente_nw.md`: Conjunto, Arquivos-alvo, Seções a ler, Modelo, Teste de aceite, Depende de, Ordem em série. O campo `Modelo` diz quem executa o brief e segue o §13.
- Havendo teste de aceite, o executor cria o teste antes do código.
- Não editar este arquivo, regra ou skill numa sessão de execução, salvo quando o brief tiver esse arquivo como alvo.
- Todo brief é executado com `/executar <NNN>`.
- **Execução em série.** Vários briefs, um depois do outro, sem acompanhamento: `scripts/executar_serie.sh <NNN> <NNN> ...`, disparado por Sidarta com a árvore limpa (brief 086; o script faz o pré-voo, mantém o Mac acordado, guarda um log por brief em `logs/serie/<data>/` e só deixa passar comando `agente_nw` de leitura que aponte para uma cópia do banco com `--banco`). Cada brief roda em contexto novo (`claude -p "/executar NNN"`), com o modelo e o esforço do próprio cabeçalho. A série confere a cada brief, e não pelo código de saída do Claude Code (uma parada do `/executar` sai com 0): o manifesto `logs/entregue_<NNN>_commit.txt`, o commit com `(brief NNN)`, `origin/main..HEAD` igual a zero e a árvore limpa. **Qualquer falha para a série**, sem tentar o brief seguinte, grava `logs/serie/<data>/STATUS.txt` e avisa por notificação do macOS. Nunca automático na série: aprovar exceção ao texto por inteiro, banco real, leitura de rede social, decisão de produto, mudança de `AGENTS_agente_nw.md`, `settings` ou trava. A ordem dos briefs vem do campo `Ordem em série` do cabeçalho.

## 11. Cowork: o que a ponte com o computador pode e não pode fazer

O Cowork (a sessão de planejamento que escreve os briefs) tem, por uma ponte de dispositivo, acesso de leitura e escrita aos arquivos deste repositório no computador de Sidarta — mas essa ponte roda numa máquina virtual Linux separada do Mac, não no Mac. Por isso:

- **Pode:** ler qualquer arquivo e o código; escrever e revisar briefs (`docs/briefs/`), documentos e o `docs/PLAN_agente_nw.md`; inspecionar o resultado de um brief já executado (git log, arquivos alterados, conteúdo).
- **Não pode:** rodar o gate (`scripts/verificar.sh`) nem a suíte de testes — os binários do `.venv` são de macOS (Mach-O arm64) e a VM Linux não os executa ("Exec format error"), e o projeto depende de um pacote exclusivo do macOS (`pyobjc-framework-Contacts`, que lê a agenda do Mac), então nem um ambiente novo dentro dessa VM resolveria. Sem rodar o gate de verdade, o Cowork nunca declara que um código "passou" ou "funciona" (§8).
- **Não pode:** commitar nem publicar — a ponte não tem as credenciais do GitHub de Sidarta (sem chave SSH, sem `gh auth`, sem credential helper).
- **Não pode:** digitar comandos no terminal ou numa IDE de Sidarta por controle de tela — essa ferramenta bloqueia digitação em terminal/IDE por categoria, e nenhuma concessão de acesso remove essa trava.

**Conclusão prática:** gerar e validar código deste projeto continua sendo tarefa da sessão de terminal de Sidarta, com `/executar <NNN>`. O Cowork prepara o brief; Sidarta executa. Isto só muda se um brief futuro mudar alguma das quatro condições acima (por exemplo, um ambiente Linux equivalente dentro da ponte, ou credenciais de git configuradas nela por decisão explícita de Sidarta).

## 12. Estado local: uma árvore de trabalho só

Este projeto guarda estado que não é código nem está no git: o banco (`dados/agente.db` — caminho relativo em `config/local.yaml`, resolvido por `config/container.py::caminho_banco` contra `RAIZ`, que é a raiz da árvore de trabalho onde o processo roda) e a pasta `docs/` (`docs/PLAN_agente_nw.md`, `docs/briefs/`, `docs/docs/`). Até o relatório 078 o `.gitignore` excluía `docs/*` por inteiro; desde então os arquivos `.md` de `docs/` são versionados e vão ao GitHub (repositório privado, decisão de Sidarta), e o `.gitignore` continua ignorando ali qualquer outro tipo de arquivo. O banco segue só local. Um `.md` alterado em `docs/` só chega a outra árvore de trabalho depois de commitado.

Isso só se comporta como "o projeto" dentro de uma única árvore de trabalho. Uma sessão aberta numa **worktree** separada (`git worktree add`) tem sua própria cópia de disco, desconectada: seu próprio banco (vazio ou desatualizado) e sua própria pasta `docs/` (só com os `.md` do último commit, sem o que foi escrito ou alterado depois), mesmo rodando o mesmo código da `main`. Já existiu uma worktree deste tipo aqui: o registro de `agente_nw_040` (brief 040) continua em `.git/worktrees/`, embora a pasta já não exista.

As quatro superfícies do Claude Code (terminal, aplicativo Desktop, Remote Control, Dispatch) rodam a mesma engine e leem a mesma configuração do projeto, mas **não compartilham histórico de conversa**, e só compartilham disco dentro da mesma árvore de trabalho.

**Regra prática:** todo trabalho deste projeto — terminal, aplicativo Desktop ou Dispatch — roda na árvore de trabalho principal, nunca numa worktree. Para continuar, de outro aparelho, uma tarefa já em andamento, usar Remote Control (controla a sessão que já existe, com o mesmo estado) — nunca abrir uma sessão nova apontando para este projeto, porque ela não vai saber o que a sessão anterior já decidiu ou estava fazendo, e, se cair numa worktree, nem vai ver o banco ou o PLAN reais.

## 13. Quem executa o brief (campo `Modelo`) e IA local na programação

O campo `Modelo` do cabeçalho diz qual IA **executa o brief**. Não diz qual IA o software usa: isso é `config/llm_routing.yaml` e `ia_api` (§3). Origem: proposta da central "IA adequada para cada tipo de tarefa de programação", acolhida em parte por Sidarta em 2026-12-02 (`docs/coordenacao/resposta_proposta_ias_por_tarefa_agente_nw_2026-12-02.md`).

| Valor | Quando | Exemplos |
|---|---|---|
| `fable` (reserva: `opus`) | problema difícil, sem caminho claro, com muitas partes ao mesmo tempo | arquitetura nova; erro que resistiu a duas tentativas; auditoria que cruza projetos; brief exploratório grande |
| `opus` | código que exige entender o projeto e decidir | brief que mexe em vários módulos; escrever migração com regra de negócio; reanálise quando o brief não bate com o código |
| `sonnet` | executar o que já está especificado | escopo, arquivos e aceite definidos; correção apontada pelo gate; ajuste com as decisões já tomadas |
| `haiku` | ler, medir e relatar, sem decidir e sem alterar código de produção | rodar uma medição só de leitura numa cópia do banco e escrever o relatório |

- Valor fora dessa lista, ou campo ausente, para a execução, no `/executar` e na série. Nunca há modelo padrão silencioso.
- `fable` tem o `opus` de reserva: se o Fable não estiver disponível, o mesmo brief roda no Opus, e o relatório e o `STATUS.txt` da série dizem o modelo que **de fato** rodou.
- `terminal` não é valor deste projeto: comando previsível que dá para automatizar é rodado pelo executor (§8), dentro do brief que precisa dele ou num brief `haiku`. Aplicar migração no banco real continua exigindo autorização de Sidarta (§6).
- `local:<modelo>` só vale depois que a linha L2 abaixo for liberada; até lá, é valor fora da lista.

### IA local na programação (não no produto)

Uso de um modelo do Ollama para ajudar a programar este projeto. Nada aqui muda a IA do produto. Valem para todas as linhas:

- só no MacBook Pro de 48 GB, nunca no MacBook Air;
- as linhas que carregam modelo grande (L1, L2, L3) nunca rodam das 02:30 às 08:30, durante um lote de classificação de outro projeto, nem na semana de medição de uso deste projeto; quem pausa os projetos que usam o Ollama é Sidarta, e este projeto nunca para nem reinicia o Ollama (§3);
- nenhuma linha está liberada ainda: cada uma passa a valer quando Sidarta registrar em "Decisões" do `docs/PLAN_agente_nw.md` o teste que a aprovou.

| Linha | Uso | Modelo | Condições |
|---|---|---|---|
| L1. Investigar com dado real | conferir amostra no banco, ver por que uma classificação errou, sem mandar dado de contato para a nuvem | `qwen3-coder:30b` (instalado) | conexão só leitura; autorização de Sidarta a cada sessão, também para a cópia do `copiar-banco`, que tem contatos reais; Claude Code ligado ao Ollama com janela de 64k |
| L2. Brief mecânico | 1 a 3 arquivos, teste de aceite já escrito, exemplo no projeto para copiar | `qwen3-coder:30b` | só depois do teste da central no `pandora_96` e de uma comparação aqui (um brief já entregue refeito a partir do commit anterior a ele); duas falhas no gate: o mesmo brief vai para o `sonnet` |
| L3. Auditoria em massa | ler todos os arquivos com uma lista fixa de perguntas | `gemma3:27b` | script fora deste repositório; janela fixada em cada chamada; arquivo que não cabe inteiro é recusado em voz alta e cada arquivo que coube fica registrado (texto por inteiro, §4); antes de auditar, mede a concordância com a certificação já conferida do relatório 079; o resultado é triagem, confirmada pelo Claude |
| L4. Segunda opinião | ler a mudança do brief e registrar só riscos graves | `gemma3:27b` | nunca bloqueia o commit; experimento de 10 briefs: se nenhum alerta for real, a linha sai |
| L5. Resumo de log longo | resumir log extenso fora de uma sessão do Claude | `gemma4:12b-mlx`, raciocínio desligado | opcional; dentro da sessão, o Claude resume e escreve a mensagem do commit |
| L6. Busca por semelhança nos documentos | achar em que projeto um problema já foi resolvido | `bge-m3` | índice único da central, fora deste repositório, só com documentos; trecho com dado de contato real (nome, conversa, fato) só entra anonimizado; todas as partes de cada documento indexadas |
