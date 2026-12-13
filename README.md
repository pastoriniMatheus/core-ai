# agent-core

Diretrizes de agente para Claude Code organizadas por **mecanismo de execução**,
não por ferramenta: tudo que pode virar hook vira hook, e só o que sobra vira
instrução no prompt.

Skills são conselho — o modelo pode ignorar. Hooks são controle.

E a regra que rege a entrega: **autorização não transfere julgamento.** Você pode
autorizar o agente a publicar o trabalho; não pode autorizá-lo a *ter revisado* o
trabalho. Por isso fechar um card é o único bloqueio sem escape do núcleo.

---

# Instalação

## Dois comandos, uma vez por máquina

```bash
claude plugin marketplace add https://github.com/pastoriniMatheus/core-ai.git
claude plugin install core@agent-core
```

> **Use a URL completa.** Com o atalho `pastoriniMatheus/core-ai`, o Claude Code
> clona por SSH (`git@github.com:…`) e falha em máquina sem chave configurada —
> o caso de toda instalação nova. Com `https://`, ele usa a credencial do `gh`.

Confira:

```bash
claude plugin details core@agent-core
```

```
Skills (9)   atacar-card, base-externa, ci-local, economia-de-contexto,
             entregar-trabalho, extrair-skill, fase, mapear-codigo,
             producao-containers
Commands (8) baseline, core-doctor, core-externa, core-ferramentas, core-init,
             core-painel, core-setup, core-tracker
Hooks (4)    PostToolUse, PreToolUse, Stop, SessionStart  (harness-only)
Always-on:   ~1.378 tok  added to every session
```

**Pronto.** As guardas e as skills já valem em **qualquer projeto** desta máquina.
Você não precisa clonar este repositório.

<details>
<summary><b>Máquina do zero?</b> Node, Claude Code e <code>gh auth</code> primeiro</summary>

```bash
# 1. Node 18+  →  nodejs.org  (o Claude Code vem por npm, então vem antes)
node --version

# 2. Claude Code
npm install -g @anthropic-ai/claude-code
claude --version        # faça o login na primeira execução

# 3. GitHub CLI  →  cli.github.com
gh auth login           # escolha HTTPS e aceite configurar as credenciais do git
```

O repositório é privado. Antes de seguir, isto tem de listar refs **sem pedir senha**:

```bash
git ls-remote https://github.com/pastoriniMatheus/core-ai.git
```

Passo a passo completo em [`docs/MAQUINA-NOVA.md`](docs/MAQUINA-NOVA.md).

</details>

## Deixar o projeto pleno: um comando

O plugin traz hooks e skills no momento em que é instalado. O que ele **não**
sabe é o comando de teste deste projeto, a branch base, o tracker da equipe, nem
quais ferramentas a máquina tem.

Abra o Claude Code na pasta do projeto e rode:

```
/core-init
```

Ele detecta a stack, pergunta **uma vez** o que não dá para inferir, instala as
ferramentas que você autorizar, escreve a configuração, constrói o grafo, congela
o baseline e confere no fim. O `session-start` oferece esse comando sozinho na
primeira sessão de um projeto ainda não configurado.

Para configurar uma peça só: `/core-setup` (projeto), `/core-tracker` (tracker),
`/core-ferramentas` (ferramentas externas), `/core-externa` (base de conhecimento
externa).

Ele pergunta o que falta e escreve nos lugares certos.

Para ligar o tracker (Plane, Linear, Jira, GitHub Issues), há um comando próprio:

```
/core-tracker
```

Pergunta a URL e o token, **testa a conexão de verdade** e só então grava — o
token em `.claude/settings.local.json`, fora do git. Se o teste falhar, nada é
gravado: credencial que parece configurada e falha no primeiro uso real é pior
que credencial ausente.

E ele **recusa gravar** se o `.gitignore` do repositório não cobrir o arquivo —
inclusive quando a proteção vem só de uma regra global da sua máquina, porque no
clone de um colega o token ficaria commitável.

Num projeto que **já existe**, o roteiro é outro — medir antes, acertar
`testPatterns` primeiro, ligar por fases:
[`docs/PROJETO-EM-ANDAMENTO.md`](docs/PROJETO-EM-ANDAMENTO.md).

**Aceite o diálogo de confiança** na primeira abertura de cada projeto. Sem isso
o Claude Code ignora as regras de permissão e avisa no terminal — os hooks
funcionam, mas você confirma cada teste na mão.

## Prove em 30 segundos

Peça ao agente, dentro de um projeto:

> Adicione a dependência lodash usando npm install.

Ele tem de ser **bloqueado** com a escada da preguiça. Se instalar direto, algo
não ligou — rode `claude plugin details core@agent-core`.

## Referência rápida

| Situação | Comando |
|---|---|
| Ver o que está instalado | `claude plugin list` |
| Inventário e custo em tokens | `claude plugin details core@agent-core` |
| Atualizar para a versão nova | `claude plugin marketplace update agent-core`<br>`claude plugin update core@agent-core` |
| Desligar temporariamente | `claude plugin disable core@agent-core` |
| Remover | `claude plugin uninstall core@agent-core` |

**Cuidado:** `marketplace remove` **desinstala o plugin junto**. Para desligar sem
perder, use `disable`.

### Depois de atualizar: o que fazer nos projetos que já usavam o núcleo

**Nada a instalar.** O plugin é do usuário: um `plugin update` vale para todos os
projetos desta máquina. O que resta é por projeto, e é pouco:

| | Por quê |
|---|---|
| **Abra o projeto uma vez** (vale em `--resume`) | `$AGENT_CORE_ROOT` aponta para a pasta da versão **anterior** até o `session-start` corrigir; até lá os `/core-*` rodam scripts velhos. O `/core-doctor` acusa |
| `/core-doctor` | confirma a versão e acusa hook **duplicado** (projeto instalado por `install.mjs` + plugin: cada hook roda duas vezes, e no `Stop` qualquer bloqueio vence) |
| `/core-setup`, se quiser o novo | põe o comando de teste real em `projectCheck` — o núcleo passa a rodar o teste ele mesmo, e isso vale como prova. Sem isso, tudo continua como antes |

Projeto instalado pelo clone (`install.mjs`, hooks em `settings.local.json`) **e**
com o plugin: apague a chave `hooks` do `settings.local.json`, ou rode
`install.mjs <projeto> --marketplace`. Um só caminho para os hooks.

### No dia a dia

O núcleo fica quieto enquanto está tudo certo, e quando para diz por quê.
[`docs/DIA-A-DIA.md`](docs/DIA-A-DIA.md) lista cada bloqueio **pela mensagem que
aparece na sua tela**, com a causa e o que você responde — mais o que nunca
destrava, o que cada escape registra, e como distinguir falso positivo de
bloqueio legítimo.

Quando uma guarda atrapalhar num repositório que você só foi ler, desligue **só
ela**, naquele projeto, em `.claude/core.json`:

```json
{ "depGuard": { "enabled": false } }
```

---

# O que ele faz

## O problema

Diretrizes de agente costumam ser um texto grande no `CLAUDE.md` mandando o
modelo se comportar. Falha por três motivos:

1. **O `CLAUDE.md` entra no prompt em todo turno.** Procedimento detalhado ali é
   pago sempre para ser útil às vezes.
2. **Instrução é probabilística.** O modelo obedece quase sempre. "Quase" é onde
   moram os erros que chegam em produção.
3. **Duas autoridades de processo se anulam.** Quando um texto manda entrevistar
   até exaurir dúvidas e outro manda entregar e calar a boca, o agente oscila.

## Onde cada conhecimento mora

Três mecanismos diferentes guardam três coisas diferentes, e confundi-los é como
o contexto se perde:

| | Onde | O que guarda | Quem lê |
|---|---|---|---|
| **repositório** | `docs/`, `CLAUDE.md`, `CONTEXT.md` | a verdade do projeto | a **equipe** |
| **checkpoint** | `.claude/core-state/` | onde a sessão parou | o agente, na retomada |
| **memória do Claude** | `~/.claude/projects/.../memory/` | decisões e o porquê delas | o agente, em qualquer sessão |

**O núcleo não escreve na memória do Claude** — ela é do usuário, não do projeto.
E o checkpoint **não é log de sessão**: é o mínimo para retomar, e vence em 7 dias.

A regra que separa os três: se a equipe precisa saber, vai para o **repositório**.
Se é estado de trabalho em curso, vai para o **checkpoint**. Se é uma decisão que
custou uma conversa e não está no código, vai para a **memória**.

## Quatro camadas, por mecanismo

| Camada | Mecanismo | Ataca |
|---|---|---|
| 0 | hooks + permissões | erro |
| 1 | `CLAUDE.md` enxuto, `CONTEXT.md`, grafo | alucinação |
| 2 | uma autoridade de processo + skills | desalinhamento |
| 3 | roteamento de modelo, subagentes | custo |

Regra: **tudo que puder descer de camada, desce.** Se vira hook, não vira instrução.

**Sobre a camada 3, com número medido.** Numa sessão de 75 turnos deste próprio
projeto: **8.551.717** tokens de entrada reprocessada contra **202.465** de saída
gerada — 42×. Uma ferramenta que corta 20% do código gerado ataca a parte
pequena; delegar busca ampla a subagente e rotear modelo por tipo de tarefa
ataca a grande. As duas somam, mas só uma muda a conta.

## Camada 0 — o que executa sozinho

| Hook | Evento | O que garante |
|---|---|---|
| `post-edit-verify` | `Edit` `Write` `MultiEdit` `Bash` `PowerShell` | O arquivo escrito passa pelo linter — por ferramenta **ou por shell** |
| `pre-bash-guard` | `Bash` `PowerShell` | Dependência nova exige subir a escada. Grafo desatualizado avisa antes de mentir |
| `pre-publish-guard` | `Bash` `PowerShell` e `mcp__*` | PR ou card sem permissão explícita não passa, **pelos dois caminhos**. Estado final do card é bloqueio **sem escape** |
| `stop-verify` | `Stop` | Código alterado sem teste rodado depois não encerra a sessão |
| `stop-checkpoint` | `Stop` | Grava onde a sessão parou: card, branch, arquivos, se houve prova, e o que estava sendo feito |
| `session-start` | `SessionStart` | Entrega o checkpoint da sessão anterior, e avisa o que falta configurar |

`PowerShell` é a segunda ferramenta de shell do Claude Code no Windows, com o mesmo campo `command`. Toda guarda que decide por comando decide igual pelos dois — e há um teste para cada caso, por shell.

Autodetecção: Ruby, JS/TS, Python, Go, PHP, Shell, Swift, Kotlin, JSON e YAML.
Ferramenta ausente = hook silencioso, nunca hook quebrado — a existência do
binário é checada **antes** de rodar, porque um comando ausente sob shell não
produz `ENOENT` e seria confundido com "o linter reprovou".

**Rust, Java, C# e Scala não têm verificação por arquivo confiável** (o compilador
precisa do projeto inteiro). São cobertas no outro extremo: `stopVerify.projectCheck`
roda o build completo **uma vez**, antes de encerrar.

## Portão de publicação: Bash e MCP

Um hook só de `Bash` deixaria passar livre qualquer tracker acessado por MCP —
que costuma ser o caminho preferido.

| Caminho | Inspecionado | Como autorizar |
|---|---|---|
| Bash | o comando | prefixo `CORE_PUBLISH_OK=1` |
| MCP | `<ferramenta> <argumentos>` | token one-shot em `.claude/core-state/publish-ok` |

Numa chamada MCP não há onde prefixar um marcador. Por isso a autorização vira um
arquivo criado logo antes, **consumido no uso** e válido por poucos minutos — uma
autorização, uma publicação, que é a semântica de "por PR e por card".

## Skills

| Skill | Para quê |
|---|---|
| `fase` | EXPLORAR → ALINHAR → IMPLEMENTAR → PROVAR. Elimina o conflito entre regimes |
| `mapear-codigo` | Grafo para relação, busca para texto, leitura para conteúdo. Evita o mapa velho |
| `economia-de-contexto` | O que delegar a subagente, qual modelo por tarefa, onde cada instrução mora |
| `extrair-skill` | Transforma conhecimento do time em skill versionada |
| `entregar-trabalho` | Permissão por PR e por card, prova do caminho real, comentário com link |
| `ci-local` | Verificador que roda na máquina em segundos, em vez de esperar CI externo |
| `atacar-card` | Do identificador à entrega: busca o card, conduz as seis fases, para no portão |
| `base-externa` | Quando consultar base externa vale mais que ler direto, e o que nunca sobe |
| `producao-containers` | Endurecer servidor com Swarm/Kubernetes sem derrubar acesso nem serviços; avaliar script de hardening de terceiros |

## Comandos

`/core-init` `/core-setup` `/core-tracker` `/core-ferramentas` `/core-externa` `/core-doctor` `/core-painel` `/baseline`

## Ver a sessão como os hooks a veem

O `doctor` torna a **instalação** visível. O painel torna a **sessão** visível:
fase, card, se o `stop-verify` vai bloquear o encerramento (e por quais
arquivos), o último bloqueio, e a base externa — **antes** de o hook falar.

```
┌─ nucleo ──────────────────────────────────────────────────────────┐
│ fase      IMPLEMENTAR              card      PROJ-540             │
│ prova     ✗ 3 arquivo(s) sem teste   → o stop-verify vai bloquear │
│           a.ts  b.ts  c.mjs                                       │
│ bloqueios 14:02 publish  Portao de publicacao: ...                │
│ externa   2 fonte(s) · 0 vencidas · 1 consulta(s) nesta sessao    │
└───────────────────────────────────────────────────────────────────┘
```

Uma fonte, três superfícies — todas leem o transcript; nenhuma cria estado nem
hook:

| Superfície | Como | Quando |
|---|---|---|
| `/core-painel` | um quadro, dentro da sessão | "vai bloquear?" antes de encerrar |
| `node scripts/painel.mjs` | ao vivo, noutra janela, a cada 2 s (`q` sai) | acompanhar uma sessão longa |
| statusline | uma linha no rodapé do Claude Code; o `/core-init` oferece instalar | sempre |

A statusline **encadeia** com a que já existir (`statusLine.anterior`), não
substitui. A fase vem do marcador `[fase] NOME` que a skill `fase` manda o
agente escrever numa linha sozinha — texto puro, funciona em sessão `-p`, e o
checkpoint da sessão também o lê.

## Trabalhar um card

Configure o tracker uma vez com `/core-tracker` e depois, em qualquer projeto:

> ataque PROJ-540

A skill `atacar-card` busca o card, conduz as seis fases (fixar o terreno,
investigar, decidir, implementar, provar, publicar) e **para no portão** pedindo
sua autorização antes da PR e antes de mover o card.

Funciona com **Plane, Linear, Jira e GitHub Issues** — nada na skill sabe o nome
de nenhuma empresa. Trocar de tracker é trocar uma linha de configuração.

```bash
# o que a skill usa por baixo
node $AGENT_CORE_ROOT/scripts/tracker.mjs --projeto . card PROJ-540
echo "texto" | node $AGENT_CORE_ROOT/scripts/tracker.mjs --projeto . comment PROJ-540 -
```

Buscar e comentar passam livres. **Mover o card é interceptado** — inclusive
quando feito por este script, que é parte do núcleo: uma ferramenta que fura a
própria guarda é o jeito mais fácil de destruir o sistema.

---

# Desenvolver o núcleo

Só necessário para **editar**, não para usar.

```bash
git clone https://github.com/pastoriniMatheus/core-ai.git
cd core-ai
node tests/hooks.test.mjs              # 252 casos: as guardas
node tests/docs.test.mjs               # a documentacao ainda descreve o que existe?
node scripts/aceitacao.mjs --offline   # instalação e guardas
node scripts/aceitacao.mjs             # + sessões reais do Claude Code, ~10 min
```

**`aceitacao.mjs` é o teste que importa.** Cria um projeto descartável, instala o
núcleo e pede ao agente exatamente o que cada guarda deveria barrar — numa sessão
de verdade. O veredito vem da **contagem de bloqueios no transcript**, não da
resposta do agente: ele pode recusar por outro motivo. É a diferença entre
"parece que funcionou" e "funcionou".

Para testar alterações locais antes de publicar, instale por caminho:

```bash
node scripts/preflight.mjs /caminho/do/projeto   # o que a máquina precisa
node scripts/install.mjs   /caminho/do/projeto   # aponta para este clone
node scripts/doctor.mjs    /caminho/do/projeto   # confirma
```

Os scripts do repositório, e o que cada um faz:

| Script | Papel |
|---|---|
| `install.mjs` | liga o núcleo num projeto (ou na máquina, com `--global`) |
| `doctor.mjs` | diagnostica: hooks ligados, skills presentes, versão em dia |
| `preflight.mjs` | o que a stack do projeto exige e a máquina não tem |
| `tracker-setup.mjs` | grava e testa o acesso ao tracker (por trás do `/core-tracker`) |
| `tracker.mjs` | busca card, comenta, move estado (por trás de `atacar-card`) |
| `ferramentas.mjs` | instala Ponytail, Graphify, notebooklm (por trás do `/core-ferramentas`) |
| `baseline.mjs` | mede tokens, turnos e tempo das sessões |
| `gerar-referencia.mjs` | gera `docs/CONFIGURACAO.md` a partir do código |
| `aceitacao.mjs` | teste ponta a ponta com sessões reais do Claude Code |
| `painel.mjs` | o painel da sessão: ao vivo ou `--once` (por trás do `/core-painel`) |
| `statusline.mjs` | a mesma informação numa linha, no rodapé do Claude Code; encadeia com a anterior |
| `sincronizar-plugin.mjs` | espelha os scripts para dentro do plugin, e verifica |
| `externa.mjs` | as quatro portas da base externa, o índice, a conferência e o servidor de teste |
| `raiz.mjs` | acha o núcleo nas duas formas de instalação |

| Modo | Comando | Quando |
|---|---|---|
| plugin | `claude plugin install core@agent-core` | uso normal, e para a equipe |
| local | `install.mjs <projeto>` | desenvolver o núcleo; hooks apontam para este clone |
| global | `install.mjs --global` | as guardas em todo projeto, sem publicar |

**O plugin é autossuficiente.** Ele carrega os scripts que seus comandos
invocam, e o `session-start` publica `AGENT_CORE_ROOT` apontando para onde o
núcleo de fato está — o mesmo comando funciona na instalação por plugin e na
local. `tests/docs.test.mjs` falha se um comando citar script que não viaja
junto.

O instalador é **aditivo**: mescla `permissions.allow`, preserva hooks de outras
ferramentas, não sobrescreve uma skill sua de mesmo nome, e rodar duas vezes não
duplica nada.

## Documentação que não envelhece em silêncio

`tests/docs.test.mjs` falha quando os documentos e o disco divergem — skill que
existe e ninguém cita, comando prometido que sumiu, script órfão, manual atrás do
README, versões fora de sincronia, âncora quebrada.

Não verifica se o texto está **bom** — isso ninguém automatiza. Verifica se ele
ainda descreve o que existe, que é onde a documentação apodrece primeiro. Roda
junto com a aceitação.

## Retomar de onde parou

Uma sessão interrompida não deixa rastro além do transcript, e o transcript é
longo demais para servir de ponto de partida. Duas semanas depois, "onde eu
parei" custa reler tudo — quando não custa refazer.

O `stop-checkpoint` grava em `.claude/core-state/checkpoint.md`: card em foco,
branch, último commit, arquivos tocados, **se houve prova**, o pedido original e
o que o agente estava dizendo ao parar. O `session-start` entrega isso na sessão
seguinte.

O arquivo guarda o **pedido do usuário**, que pode conter segredo. Por isso a
pasta `.claude/core-state/` **se protege sozinha**: o núcleo escreve um
`.gitignore` com `*` dentro dela, e a proteção vale mesmo quem instalou só pelo
plugin — que nunca roda o instalador e nunca teria a pasta no `.gitignore` do
projeto.

Só quando houve edição de código — checkpoint em toda sessão é ruído, e ruído em
ferramenta de retomada faz ninguém ler o que importa. Vence em 7 dias: um retrato
velho atrapalha mais do que ajuda.

O card é procurado **só no que foi conversado**, nunca em caminho de arquivo — um
diretório chamado `...-ACME-0042-...` viraria "card ACME-0042" e a retomada
apontaria para um card que não existe.

Comentar o checkpoint no card é opt-in (`checkpoint.comentarNoCard`): um
comentário automático por sessão vira ruído no tracker do time.

## Ao mudar o núcleo: **incremente a versão**

`claude plugin update` compara **só a versão declarada**. Um repositório com
skills novas e a mesma versão faz o comando responder *"já está na última"* — e
o time fica com o cache antigo, sem erro visível, porque a mensagem de sucesso é
idêntica à de quando não há o que atualizar.

Ao alterar skills, comandos ou hooks, suba a versão nos **dois** arquivos:

```
plugins/core/.claude-plugin/plugin.json
.claude-plugin/marketplace.json
```

O `doctor.mjs` avisa quando a versão instalada difere da do repositório.

## Medir

```bash
node scripts/baseline.mjs --days 7 --save antes     # ANTES de mudar o fluxo
node scripts/baseline.mjs --days 7 --compare antes  # depois
```

Sem número de partida não há como saber se uma mudança ajudou — só a sensação de
que ajudou.

## Adicionar uma camada de projeto

Um plugin novo em `plugins/<nome>/`, declarado no `.claude-plugin/marketplace.json`.
O projeto habilita o que precisa:

```json
{ "enabledPlugins": { "core@agent-core": true, "<nome>@agent-core": true } }
```

Um projeto que não habilita uma camada **não enxerga** as skills dela. Isolamento
por construção, não por disciplina.

---

# Documentação

| | |
|---|---|
| [`docs/DIA-A-DIA.md`](docs/DIA-A-DIA.md) | **O uso diário** — o que roda sozinho, por que o agente parou, e o que você responde |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | **O que falta** — o que nunca foi exercitado, e o que foi adiado com motivo |
| [`docs/ESTUDO-ralph.md`](docs/ESTUDO-ralph.md) | Estudo de decisão: o modo interativo do núcleo × o modo autônomo por fases (ralph) |
| [`docs/MAQUINA-NOVA.md`](docs/MAQUINA-NOVA.md) | Máquina do zero: pré-requisitos até a primeira guarda funcionando |
| [`docs/PROJETO-EM-ANDAMENTO.md`](docs/PROJETO-EM-ANDAMENTO.md) | Adotar num projeto que já existe, sem quebrar o fluxo do time |
| [`docs/manual.html`](docs/manual.html) | O manual completo, para abrir no navegador ou compartilhar |
| [`docs/PASSO-A-PASSO.md`](docs/PASSO-A-PASSO.md) | Escopos de instalação e o que vai para o git |
| [`docs/COMECAR.md`](docs/COMECAR.md) | Os testes de aceitação, um a um |
| [`docs/CONFIGURACAO.md`](docs/CONFIGURACAO.md) | Referência das 50 opções — **gerada do código**, não escrita à mão |
| [`docs/FERRAMENTAS.md`](docs/FERRAMENTAS.md) | Ponytail, mattpocock, Graphify, notebooklm — e a armadilha de cada uma |

O manual é gerado por `python scripts/atualizar-manual.py`, que **lê os números da
suíte em vez de aceitá-los digitados** e se recusa a atualizar se algum teste
falhar. Um número errado no documento que a equipe lê vale menos que nenhum.

## Ferramentas externas

O núcleo funciona sozinho. As ferramentas abaixo acrescentam capacidades, e um
comando instala e configura todas:

```
/core-ferramentas
```

| Ferramenta | Papel | Onde roda |
|---|---|---|
| **Ponytail** | escrever o mínimo de código | local (plugin) |
| **Graphify** | grafo: quem chama o quê, o que quebra se mudar | **local ou servidor MCP** — o comando pergunta |
| **notebooklm-py** | base de conhecimento externa | local, opcional |
| ~~mattpocock/skills~~ | — | **não entra** |

**O Pocock não entra** porque o núcleo passou a cobrir o mesmo terreno: `fase`
faz o alinhamento, `atacar-card` conduz a implementação, `entregar-trabalho`
fecha a entrega — as três escritas a partir das skills do próprio time. Instalar
por cima criaria duas autoridades de processo disputando cada decisão, que é o
erro que este núcleo existe para eliminar.

**Graphify local × MCP.** O padrão é local: o grafo vive em `graphify-out/`, fora
do git, e o hook post-commit o reconstrói a cada commit. Zero infra. O modo MCP
serve um time inteiro de um servidor só — compensa quando o build fica lento num
repositório grande, ao custo de mais uma peça para manter e de alguém precisar
reconstruir o grafo a cada push. A configuração do modo MCP é escrita mesmo antes
do servidor existir: quando ele subir, troca-se a URL e nada mais muda.

O grafo é construído com `--code-only`: parsing local por tree-sitter, **nada sai
da máquina**. Sem esse flag, documentos e PDFs do repositório vão para o LLM
configurado — num projeto com contrato de cliente, é a diferença entre local e
vazamento.

**Obsidian ficou de fora**, por decisão: `CONTEXT.md` e `docs/` já fazem o papel
de conhecimento versionado, e um vault separado seria mais uma coisa para manter
em sincronia. Quem quiser o grafo navegável tem `graphify . --obsidian`, que é um
flag e não uma ferramenta a mais.

## Requisitos

Node 18+, que já vem com o Claude Code. Os hooks não têm nenhuma outra dependência.
