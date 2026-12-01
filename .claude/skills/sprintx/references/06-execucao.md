# F6 — EXECUÇÃO

Você está na F6. A partir de agora você implementa até o fim, sob as regras de autonomia. Você NÃO pergunta nada, NÃO pede autorização para nada e NÃO para no meio. Toda a ambiguidade já foi eliminada nas fases anteriores; se você sentir falta de uma decisão, isso é um bloqueio a registrar, nunca uma pergunta a fazer.

## Pré-requisitos verificáveis

- `docs/sprintx/features/<slug>/00-AUDITORIA.md` existe e contém `VEREDITO: SIM`.
- O estado do planejamento é `aprovado`: `scripts/planejamento.sh fase <slug>` responde `F6`. Com `fase=CHECKPOINT` a aprovação ainda não está no `HEAD` da `feature/<slug>`: a F6 **não começa** até `checkpoint <slug>` persistir o estado (`references/02-descoberta.md`).
- Se contém `VEREDITO: NÃO`, volte para a F3. Se não existe, falta a F5: diga qual fase falta e execute-a primeiro.
- Com o estado em `orcamento_esgotado` **não existe F6**: a F6 nunca começa, nem por pedido de retomada, nem com `ORQUESTRADOR.md` pronto.
- Com `replanejar_execucao` (ou qualquer estado do laço com `replanejamento_execucao=ativo` na saída de `fase`) a F6 **não roda**: o plano voltou ao planejamento e a fase é a que `fase` responde. Com `replanejamento_execucao_esgotado` ou `replanejamento_execucao_recusado` não existe F6: o estado é terminal.

## Passo 1 — Carregar o mapa

Leia `docs/sprintx/features/<slug>/ORQUESTRADOR.md` inteiro e siga a ordem de leitura que ele define. Ele é a fonte da rota, do paralelismo, do caminho crítico, das ferramentas e da definição de pronto. Em caso de conflito entre a sua memória da conversa e o ORQUESTRADOR, vale o ORQUESTRADOR.

Se está retomando uma sessão interrompida, siga a seção "Como retomar" do ORQUESTRADOR: status em cada `tasks.md` + `00-BLOQUEIOS.md` dizem onde você parou.

**De volta de um replanejamento da execução.** Quando a F5 aprova um plano replanejado a partir da F6, o fechamento da rodada já resolveu os B-NN que a abriram e devolveu a task bloqueada de cada um a `pendente`. A F6 retoma **só pelo que resta**: task `concluida` não reabre, não roda de novo e não tem teste nem commit refeito — os commits dela continuam valendo. Executáveis são as `pendente` do plano replanejado, inclusive as tasks novas, pela rota do `ORQUESTRADOR.md` atualizado. Se a rodada preservou trabalho parcial da task bloqueada (`parciais_replanejamento_f6`, tipicamente o teste que ela escreveu antes de barrar — a ordem TDD da F6), esse trabalho continua na árvore, exatamente como estava: a task reaberta **retoma a partir dele**, sem reescrevê-lo do zero, sem descartá-lo e sem commit técnico parcial, e o E1 dela leva o teste preservado junto com o resto dos seus arquivos.

**O estado da barra.** Ao carregar o mapa, grave `fase: f6` em `.expx/estado.json`
(`references/09-estado.md`). Numa retomada, aproveite e reconcilie os contadores com o que o
disco diz de verdade — `tasks_total`, `tasks_concluidas` e `bloqueios` — porque a sessão
anterior pode ter morrido entre a gravação de `tasks.md` e a do estado. O disco é a verdade; o
`estado.json` é a cópia para exibição.

## Passo 1.1 — Abertura do trabalho no repositório

Se `.claude/skills/mergex/SKILL.md` existir, acione a **etapa E0 da `mergex`** agora: depois de
ler o `ORQUESTRADOR.md`, antes da primeira task. Sem a `mergex` instalada, siga direto para o
Passo 2 — a F6 roda exatamente como sempre rodou, e a ausência dela não gera aviso nenhum.

Num projeto OpenCode a skill pode estar em `.opencode/skills/mergex/SKILL.md` (é para lá que o
`install.sh` copia as skills de projeto nesse harness). **Qualquer um dos dois caminhos conta
como "a `mergex` instalada"**, e é assim que os dois harnesses enxergam a mesma integração;
daqui em diante este arquivo diz só "se a `mergex` existir".

A F1 já abriu `feature/<slug>` e o worktree da feature (regra 21). O E0 **adota** o que existe:
não troca de branch, não cria uma segunda, não renomeia a da F1, não remove worktree e **não
exige árvore limpa** para isso — os artefatos de F1 a F5 estão na árvore e, com Git, já nos
checkpoints de planejamento da `feature/<slug>` (`references/02-descoberta.md`), que é
exatamente onde deveriam estar. Ele registra a branch no `ORQUESTRADOR.md` e cria
`docs/entregas/<slug>/ENTREGA.md`.

**Base encadeada.** Se a F1 abriu a feature sobre uma base informada pelo caller, ela está em
`git config branch.feature/<slug>.expxBase` (`references/01-ingestao.md`). Repasse-a ao E0 como
**base informada pelo chamador**: é ela que vai para a `branch_base` do `ENTREGA.md`, e é contra
ela que o E7 mede e abre o PR — empilhado na PR da predecessora, mostrando só o diff desta
feature. Sem a chave, o E0 determina a base pela ordem dele, como sempre. Só se empilha sobre
predecessora que pode ser mesclada: quando ela é uma sprint sem PR com código fora da main
(passo 3, DS-223), o sucessor nasce da base padrão do projeto, onde a sprint teria entrado.

Se **não** houver branch para este trabalho (execução sem git, "sem worktree" explícito, ou
fluxo que não passou pela F1), o E0 cria `feature/<slug>` a partir da base — e aí a árvore
precisa estar limpa. Se a `mergex` avisar que há alteração não commitada pendente nesse caso,
**pare a F6** e repasse o aviso: não se começa a executar por cima de trabalho não salvo de
outra pessoa.

Se a `mergex` avisar que a branch do trabalho está em **outro worktree**, pare a F6 e repasse o
caminho: o trabalho continua de dentro daquele diretório.

Você aciona e devolve o controle: **nenhum comando de versionamento entra na F6 por sua conta**.
A branch e o worktree continuam sendo da F1; o versionamento é da `mergex`.

## Passo 2 — Executar task a task

Ordem: sprints em ordem numérica; dentro da sprint, a rota do ORQUESTRADOR. Só execute em paralelo o que o plano declarou paralelizável. Uma task só começa quando todas em `depende_de` estão `concluida`.

Para CADA task, nesta ordem:

**Antes de abrir**, quando há mais de uma sessão trabalhando na mesma feature (regra 21,
"Sessões paralelas" do `SKILL.md`): checagem de reivindicação — leia
`docs/eventos/<trabalho_id>.jsonl` e procure, para a task em questão, o `task_iniciada` mais
recente. Se ele foi gravado por outra sessão e não há `task_concluida`/`task_bloqueada` dela
depois, a task está reivindicada — não a abra. Pule para a próxima paralelizável cujas
dependências estão satisfeitas; sem nenhuma, registre um bloqueio `task_reivindicada`.

1. Marque `status: em_andamento` em `tasks.md` e reivindique a task no rastro — **antes da primeira edição de teste ou de produto**, pelo escritor (`references/08-rastro.md`, "Como gravar"):

   ```bash
   bash <raiz-da-skill>/scripts/rastro.sh task-iniciada <slug> <T-NN.MM>
   ```

   O escritor grava `task_iniciada` com a identidade desta sessão, que ele mesmo deriva; é ela que faz o hook `escopo-da-task` aceitar as edições da task. Você não informa sessão nem harness, não copia identidade de mensagem nenhuma e não monta a linha à mão. Código diferente de `0`: nada foi gravado e a task **não** está reivindicada — **não comece a editar**, porque o `escopo-da-task` não conferiria a edição contra a task (`sessao_ambigua`: aviso no modo padrão, bloqueio em `bloqueio`, DS-236); siga a tabela de respostas de `references/08-rastro.md` para o código recebido (no `4`, corrija o slug ou a task, ou feche a task aberta do outro trabalho; nos `3` e `5`, e no `4` com a task de outra sessão, registre bloqueio), nunca seguindo sem o evento nem gravando-o à mão. Grave `task: T-NN.MM` em `.expx/estado.json` (`references/09-estado.md`).

   **Passo 2.0 — obrigação de `fraco:teste`, antes de qualquer código de produto.** Liste as
   obrigações que a última F5 deixou:

   ```bash
   bash <raiz-da-skill>/scripts/planejamento.sh obrigacoes-f6 <slug>
   ```

   Cada linha é `task`, `cláusula` e `implementação errada`, de um achado `[fraco:teste]` (MÉDIA).
   Para toda task que aparece ali, **antes de escrever qualquer código de produto**, e não no
   fechamento da task:

   1. localize a cláusula citada (`criterio_aceite`, `D-NN`, `base/<arquivo>` ou `origem:<ref>`);
   2. fortaleça o teste declarado, ou crie o que falta, para provar essa cláusula;
   3. demonstre que o teste **discrimina explicitamente** a implementação errada registrada — o
      teste precisa falhar contra ela;
   4. rode e obtenha **vermelho pelo motivo esperado**: a asserção da cláusula, não erro de
      compilação, import ou fixture;
   5. **somente então** implemente (passo 3).

   **Se não conseguir tornar o teste discriminante, registre bloqueio da task** (classe
   `defeito_de_plano`, Regra de bloqueio, abaixo) e **não implemente**. É TDD sem atalho: teste discriminante primeiro, produto
   depois — um `fraco:teste` que chega à implementação sem ter sido endurecido deixa de ser MÉDIA
   e vira exatamente o teste verde e falso que a F5 existia para impedir.
2. **Escreva o teste de integração e o teste funcional ANTES de qualquer código de implementação**, exatamente como a task os descreve. Rode-os e confirme que falham (vermelho).
3. Implemente até os dois testes passarem (verde). **Rode o subconjunto de testes afetado pela task** — os que ela criou ou alterou, mais os que cobrem os arquivos em `arquivos.cria` e `arquivos.altera` — e grave `suite: parcial`.

   A suíte inteira roda **uma vez, ao fechar a sprint** (ver "Portões de fase e de sprint"). Rodá-la ao fim de cada task custa uma execução completa por task e não descobre nada que a execução do portão não descubra — só descobre mais cedo, ao preço de repetir tudo N vezes. Se o subconjunto ficar difícil de delimitar, rode a suíte inteira e grave `suite: verde`: o valor mais forte nunca é violação.

   O que não muda: **task com teste vermelho não fecha**, seja o subconjunto ou a suíte inteira. `parcial` significa "o que era desta task passou", nunca "passou mais ou menos".

   **Única exceção: suíte vermelha só por ambiente (DS-238).** Há testes que falham pela máquina, não pelo código. Eles ficam em `.expx/falhas-de-ambiente.tsv`, versionado, uma linha por arquivo: `caminho<TAB>plataforma<TAB>motivo<TAB>desde`. A task fecha com `suite: vermelha` somente quando as três condições valem:

   - `suite_falhas` lista todos os arquivos de teste que falharam, e não está vazia;
   - todo caminho dela está no TSV para a plataforma desta máquina (`EXPX_PLATAFORMA` ou `uname`), com caminho exato e motivo preenchido;
   - nenhum desses arquivos está no diff do trabalho (a V2 e o E1 da `mergex` conferem).

   Caminho com vírgula vai entre aspas duplas ou simples na lista em fluxo (`["tests/a,b.test.ts", tests/c.test.ts]`), e as aspas saem do item; aspa sem par invalida a lista e a task não fecha (DS-239).

   Os testes de integração e funcional da própria task continuam obrigatoriamente verdes. Falha fora da lista barra a task. Não grave `verde` nem `parcial` no lugar de uma suíte que falhou.

   **Timeout por máquina carregada não entra na lista.** Reexecute sozinho o arquivo que estourou o prazo. Passando, grave `suite: parcial` e anote a reexecução na linha da task. Falhando de novo, é falha comum.
4. Assuma os três papéis do ORQUESTRADOR, em sequência: implementador (passos 2–3), revisor de testes, auditor de aceite (o `criterio_aceite` é verdade agora? verifique de fato, não presuma).

   **O papel de revisor de testes é do agente `sprintx-revisor-testes`, quando ele existir neste harness.** Acione-o sobre a task que está fechando, com o pedido neutro de `references/05-auditoria.md` (Passo 1.0: alvo, arquivos, prova e formato, sem as suas hipóteses): ele lê os testes e responde no formato determinístico (`T-NN.MM | solido`, ou `T-NN.MM | fraco | <tipo> | <cláusula> | <implementação errada>`). Passe a ele também as implementações erradas que a última F5 registrou como `[fraco:teste]` para esta task (`obrigacoes-f6`): além do julgamento normal, ele confere que **cada uma delas é discriminada** pelo teste escrito. **A task não conclui se alguma delas continuar passando.** Um `fraco` significa que o teste passaria com a implementação errada — e teste fraco é pior que teste ausente, porque produz suíte verde e falsa confiança. Task com teste `fraco` NÃO fecha: corrija o teste e, antes de seguir, rode-o contra a implementação errada que o revisor apontou — ele tem que falhar, e pelo motivo esperado. Teste corrigido que nunca foi visto vermelho contra o erro não prova que o detecta; só com ele vermelho e depois verde a task segue. Sem o agente disponível, faça você mesma a pergunta, com o mesmo rigor.

   **Revisão por task, depois do aceite.** Com o critério de aceite verificado, e antes de marcar a task concluída, rode a revisão por task do núcleo do expx (contrato `expx-revisao`). A evidência que ela grava, `docs/entregas/<slug>/revisao/<T-NN.MM>.json`, entra no commit da task pelo E1 da mergex, que só a aceita junto do produto da task: rodar a revisão depois do commit não cria evidência para ele, e um commit só com ela é recusado.

   **Primeiro, o modo.** Com o leitor do núcleo instalado, ele roda sempre, e o modo é o `revisao_por_task.modo` que ele imprime: sem `.expx/fatiamento.json`, ele imprime o padrão, `se_disponivel`; uma pasta ou um link quebrado no lugar do arquivo o fazem falhar.

   ```bash
   RAIZ="$(git rev-parse --show-toplevel)"; N="$RAIZ/.expx/marketplace/plugins/expx/nucleo/scripts"
   if [ -f "$N/expx-fatiamento.mjs" ]; then node "$N/expx-fatiamento.mjs" --formato json --raiz "$RAIZ"
   elif [ -e "$RAIZ/.expx/fatiamento.json" ] || [ -L "$RAIZ/.expx/fatiamento.json" ]; then echo "sem leitor"; fi
   ```

   Com o leitor falhando, ou sem o leitor e com qualquer entrada `.expx/fatiamento.json` (arquivo, pasta ou link; o bloco imprime `sem leitor`), o modo não pode ser conhecido: não rode a revisão, a task não fecha, e o bloqueio é `prerequisito_ausente` ("atualize o expx"). Sem o leitor e sem entrada nenhuma, vale o padrão, `se_disponivel` (limite: sem o leitor, uma pasta sem permissão de leitura esconde o arquivo, e vale o padrão). Com `desligada`, pule o resto deste passo.

   **Depois, só com `se_disponivel` ou `obrigatoria`, a revisão.** Sem o `expx-revisao.mjs`, trate como a saída 2.

   ```bash
   RAIZ="$(git rev-parse --show-toplevel)"; N="$RAIZ/.expx/marketplace/plugins/expx/nucleo/scripts"
   node "$N/expx-revisao.mjs" revisar --trabalho "<slug>" --task "<T-NN.MM>" --raiz "$RAIZ" --arquivos "<arquivos.cria e arquivos.altera da task, separados por vírgula>"
   ```

   - **Saída 0** (`ok`): siga.
   - **Saída 1** com a última linha `<T-NN.MM> achados` (`achados`): há achado aberto: em linha que a task alterou, ou sem vínculo a uma linha de um arquivo da task (arquivo fora da task, ou sem linha). Corrija na própria task, rode de novo o subconjunto afetado e a revisão, até duas tentativas. Se persistir, registre o bloqueio: `revisao_defeito` quando o achado é real e não cabe na task, `revisao_contestada` quando você argumenta falso positivo, com o argumento. **Só o desenvolvedor rejeita** um achado (`expx-revisao.mjs rejeitar`): você classifica e contesta, nunca rejeita nem aceita o risco. Achado em linha que a task não alterou não bloqueia. Depois de um `rejeitar` do desenvolvedor que imprime `<T-NN.MM> ok`, a revisão da task está feita: siga ao passo 5 sem rodar o `revisar` de novo. A CLI varia entre chamadas e redescreve o mesmo ponto com outra identidade, o que reabre o achado e troca a evidência que o desenvolvedor fechou. Só revise de novo se um arquivo da task mudou depois do último `revisar`. Se ele mudou antes do `rejeitar`, o `rejeitar` recusa (`evidencia desatualizada: <arquivo>`, saída 1, nada gravado): rode o `revisar` de novo, não rejeite. O achado "o lock não foi atualizado", sobre um `package-lock.json` da task alterado junto com o `package.json`, é falso positivo conhecido (o lock não vai à CLI; contrato `expx-revisao`, "Orientação ao consumidor"): `revisao_contestada`, com o diff do lock como argumento, mostrando nele a mesma mudança do `package.json` (a versão ou a dependência nova), e com a instalação congelada do lockfile (`npm ci` ou equivalente) passando com ele. Se o lock não traz a mudança, ou se a instalação congelada o recusa por não bater com o `package.json`, o achado é real: corrija o lock na task. Se ela falha por outro motivo (rede, registro, script de instalação), não há prova: registre a contestação com essa falha, e o desenvolvedor decide. A instalação congelada troca as dependências instaladas pelas do lock: rode de novo o subconjunto afetado antes de concluir a task.
   - **Saída 2** (`indisponivel`): nem a CodeAnt nem o Codex revisaram, ou o que revisaram não vale porque um arquivo da task mudou durante a revisão (`arquivo-mudou-durante-revisao`). Com o núcleo 0.14.0 ou mais novo, com a CodeAnt fora (ausente, sem acesso, com erro ou fora do prazo), o próprio núcleo já escalou para o Codex, e o resultado é o dele (saída 0 ou 1); a saída 2 vem só quando ele também falhou (`<motivo da CodeAnt>+codex-<motivo>`) ou quando a falha não escala (`snapshot`, `arquivo-mudou-durante-revisao`, erro do pedido); com um núcleo anterior, a saída 2 é só a CodeAnt fora, sem a tentativa do Codex. A rota de cada motivo está na "Orientação ao consumidor" do contrato `expx-revisao`, e você nunca chama o Codex. O `arquivo-mudou-durante-revisao` não é indisponibilidade: rode de novo o subconjunto afetado, confira o critério de aceite e rode o `revisar` de novo; se um arquivo mudar outra vez, pare e diga. Nos outros motivos, em `se_disponivel` é aviso, que vai no detalhe da conclusão, e a task segue. Em `obrigatoria`, a task não fecha: bloqueio `prerequisito_ausente`. Depois de uma saída 1, a saída 2 de uma nova tentativa não fecha a task, em nenhum modo, fora o `arquivo-mudou-durante-revisao`, que segue a rota acima: nada confirmou que o achado saiu, e a evidência nova apagaria o registro dele. O bloqueio é `prerequisito_ausente`, com o achado na descrição. Nunca rode `codeant login` nem `codex login`, nem defina credencial.
   - **Saída 3** (`incompleta:<motivo>`): bloqueio `revisao_incompleta`, com a rota do motivo na tabela "Orientação ao consumidor" do contrato `expx-revisao` (`L1`: dividir a task; `lote-falhou`: revisar de novo a task inteira).
   - **Saída 64 ou 75**: uso errado, ou evidência travada por outra execução. Com 75, espere e repita uma vez. Se persistir, ou com 64, bloqueio `prerequisito_ausente`, com a saída.
   - **Outra saída** (`127` sem o `node`, `70` erro interno do núcleo, ou a saída 1 sem a linha `<T-NN.MM> achados`, por exemplo): a revisão não rodou; trate como a saída 2.

   O bloqueio segue a Regra de bloqueio, abaixo; as classes `revisao_defeito`, `revisao_contestada`, `revisao_incompleta` só nascem neste passo. A evidência fica na árvore para o E1, inclusive com `indisponivel`.
5. Só então marque `status: concluida` em `tasks.md` e grave `task_concluida` no rastro pelo escritor — `bash <raiz-da-skill>/scripts/rastro.sh task-concluida <slug> <T-NN.MM> "<resultado da suíte> · revisao: <resultado>" <arquivos da task>` —, com o `<resultado>` que o `revisar` imprimiu depois do id da task (`ok`, `indisponivel:<motivo>`), ou `desligada` quando a revisão foi pulada, acrescentando na linha da task: data (obtenha com `date +%Y-%m-%d` do sistema) e resultado da suíte (ex.: `2026-08-26 · suíte: 42 passed, 0 failed`). Em seguida grave em `.expx/estado.json` (`references/09-estado.md`) o novo `tasks_concluidas` e o campo `task`: o id da próxima task que você vai abrir, ou `null` se não houver próxima.
6. **Registre o esforço real da task**, em horas de trabalho focado, na mesma linha (ex.: `2026-08-26 · suíte: 42 passed, 0 failed · real: 3,5 h`). O real cobre o que a task de fato custou — escrever os dois testes, implementar, rodar a suíte e verificar o critério de aceite — e NÃO inclui reunião, revisão de código, deploy nem ida e volta com o cliente. Isso alimenta a calibração das estimativas futuras (ver "Passo 4"); anote no momento de concluir, não reconstrua de memória no fim do trabalho.
7. Critério de aceite não atendido ou teste não passando: a task NÃO é concluída. Não existe "concluído com ressalva".
8. **Atualize a cor daquele nó no diagrama**, quando a sprint tiver diagrama. **Sprint condensada (`tasks.md` com `kind: plano`) não tem `fases.md` e não tem diagrama** — a F3 só gera o bloco Mermaid quando grava `fases.md`. Nesse caso pule este passo inteiro, **sem registrar aviso**: não há diagrama ausente, há um formato que não usa diagrama. Tendo `fases.md`: troque a classe na linha `class` do nó da task, e nada mais (`concluida`, `em_andamento` ou `bloqueada`, conforme `references/09-diagrama.md`). Não recalcule o caminho crítico, não reordene, não reescreva o bloco — durante a execução a estrutura do grafo não muda, só a cor. Se a atualização falhar, ou se `fases.md` não tiver bloco Mermaid (plano de uma versão anterior da skill), registre no rastro com `resultado: aviso` e siga: o diagrama é derivado e **nunca** impede uma task de fechar.

9. **O commit da task.** Se `.claude/skills/mergex/SKILL.md` existir, acione a **etapa E1 da `mergex`** para esta task. Ela commita os arquivos de produto declarados em `arquivos`, mais os artefatos de método deste trabalho que estiverem sujos (a pasta `docs/sprintx/features/<slug>/`, a começar pelo `tasks.md` que você acabou de atualizar), com a mensagem que traz o objetivo e os testes da task, depois de varrer o diff em busca de segredo, credencial e dado real de cliente.

   **A ordem é obrigatória e é esta:** teste → implementação → suíte afetada → revisão de testes → aceite → revisão por task → `status: concluida` → `tasks.md` atualizado (data, resultado da suíte e esforço real dos passos 5 e 6) → E1. O commit registra a task **já marcada** como concluída, e é o `tasks.md` atualizado que dá à mensagem o objetivo e os testes.

   **`suite: parcial` fecha task e sustenta commit** — é o registro normal da F6, e a suíte inteira continua sendo cobrada no fechamento da sprint. O E1 não lê a suíte. No commit, o hook `commit-por-task` da `mergex` confere a suíte e nasce em modo `aviso`. O portão é a V2 no E2: ela dá FALHA para `suite: nao_executada` e para a vermelha que não se enquadra na exceção de ambiente do passo 3.

   Se a `mergex` abortar o commit por suspeita de segredo, **não contorne**: a task fica sem commit, o aviso vai para o relatório final, e o portão de prontidão vai barrá-la depois.

   **Task marcada `bloqueada` não gera commit** — a regra de bloqueio abaixo segue para a próxima task sem passar por aqui. Sem a `mergex` instalada, a task fecha no passo 8, como sempre fechou.

   **Task sem arquivos não gera commit no E1.** É a task que declara `cria: []` e `altera: []`, como a que só roda `npm ci`. Ela segue os mesmos testes, revisão por task e aceite. O `tasks.md` atualizado entra no próximo commit como artefato de método da feature. A evidência `revisao/<T>.json` não entra no E1 de outra task, que só leva a revisão da task atual: ela entra no commit de método `pre-e2` da `mergex`, ao fim da execução, mesmo quando a task sem arquivos é a última (DM-360). A V12 dá n/a para essa task (DM-356). A V11 da `mergex` a dispensa quando nenhum commit tem o trailer `Task: <id>` dela (DS-238). Não crie commit vazio para ela.

**Frontmatter (obrigatório) — o YAML e a prosa andam juntos.** Cada arquivo de estado que
você tocar na F6 é gravado com o frontmatter do contrato expx-schema v1
(`references/00-schema.md`, leitura obrigatória antes da primeira gravação). Ao atualizar o
status de uma task, atualize TANTO o frontmatter QUANTO a prosa do bloco — nunca só um dos
dois. A cada gravação de `tasks.md`:

- `status` da task na lista `tasks:` do frontmatter recebe o mesmo valor que a prosa
  (`pendente` → `em_andamento` → `concluida`, ou `bloqueada`).
- `atualizado_em` do arquivo é reescrito com a data do sistema (`date +%Y-%m-%d`).
- `concluida_em` recebe a data quando a task passa a `concluida`; permanece `null` em
  qualquer outro status.
- `suite` recebe `parcial` quando o subconjunto afetado pela task terminou com 0 failed,
  `verde` quando foi a suíte inteira que rodou sem falha, `vermelha` quando houve falha, e
  permanece `nao_executada` enquanto nada rodou para aquela task.
- `suite_falhas` recebe os arquivos de teste que falharam quando `suite` é `vermelha`, e é
  `[]` nos outros casos. Com ela, a task só fecha pela exceção de ambiente do passo 3. O
  timeout reexecutado sozinho e verde é gravado como `parcial`. Na lista em fluxo, depois
  do `]` só cabe espaço e comentário (`[a] # nota`); `[a]lixo` invalida a lista e a task
  vermelha não fecha.

**Onde gravar, nos dois formatos.** A lista `tasks:` acima é a mesma chave nos dois formatos —
`kind: tasks` e `kind: plano` carregam tasks idênticas —, então fechar uma task funciona igual
em ambos. O que muda é onde ficam a fase e a sprint (regra única em `references/00-schema.md`):

- **Condensado** (`tasks.md` com `kind: plano`): tudo vive no mesmo frontmatter, num único
  bloco YAML. Fechar fase atualiza o item correspondente em `fases`; fechar sprint atualiza
  `sprint.status`. Você reescreve um arquivo só.
- **Três arquivos**: fechar fase atualiza `fases.md`; fechar sprint atualiza `sprint.md`.

Em qualquer dos dois, `atualizado_em` do arquivo tocado é reescrito, e o YAML e a prosa daquele
arquivo continuam dizendo a mesma coisa.

Deixar o frontmatter desatualizado em relação à prosa equivale a não ter gravado a task: o
painel de operação lê o YAML, não a prosa.

## Regra de bloqueio — nunca parar

Surgiu algo que impede a task de seguir. **O caminho que te trouxe aqui fixa a classe** — escolha pela linha da tabela, nunca pelo texto que você vai escrever na descrição:

| O que aconteceu | `classe` |
|---|---|
| Cumprir a task exige mudar o plano aprovado: arquivo necessário fora de `arquivos` da task (de outra task ou de nenhuma), `depende_de` que o plano não declara, `fraco:teste` que não fica discriminante (Passo 2.0), `criterio_saida` sem task que o cumpra | `defeito_de_plano` |
| Dúvida nova que nenhuma `D-NN` responde; operação barrada pelo `git-perigoso` | `lacuna_de_decisao` |
| Pré-requisito fora do repositório faltando: segredo inexistente, serviço fora do ar, dependência externa quebrada | `prerequisito_ausente` |
| Suíte inteira vermelha no portão da sprint, sem correção | `suite_vermelha` |
| Nenhuma task executável porque as restantes estão reivindicadas por outra sessão | `task_reivindicada` |
| Revisão por task: achado aberto real, em linha que a task alterou, que não sai em duas tentativas ou não cabe na task (`revisar` saiu `1`) | `revisao_defeito` |
| Revisão por task: achado aberto que você argumenta ser falso positivo, com o argumento (`revisar` saiu `1`) | `revisao_contestada` |
| Revisão por task: a revisão não cobriu a task (`revisar` saiu `3`, `incompleta:<motivo>`) | `revisao_incompleta` |

1. Registre o bloqueio com a classe da tabela — é o único jeito de criar um B-NN:

   ```bash
   bash <raiz-da-skill>/scripts/bloqueios.sh registrar <slug> <T-NN.MM|null> <classe> "<descrição em uma linha>" "<o que destravaria>"
   ```

   Ele grava o item no frontmatter `kind: bloqueios` de `00-BLOQUEIOS.md` (`id`, `task`, `classe`, `aberto_em` com a data do sistema, `resolvido_em: null`, `descricao`), a linha `B-NN | task | descrição do bloqueio | o que destravaria` da prosa e `atualizado_em`. Classe vazia ou fora do enum: código `4`, nada gravado — escolha a linha da tabela e registre de novo. Arquivo antigo sem frontmatter: migre o frontmatter antes (`references/00-schema.md`, regra de migração — sem inventar classe para os B-NN antigos). `task` é `null` só quando o bloqueio não é de uma task (portão da sprint).
2. Marque a task como `status: bloqueada` em `tasks.md` e grave `task_bloqueada` no rastro pelo escritor — `bash <raiz-da-skill>/scripts/rastro.sh task-bloqueada <slug> <T-NN.MM> "<B-NN>"` —, e grave `bloqueios` em `.expx/estado.json` com a nova contagem de bloqueios **abertos** (`references/09-estado.md`). Um bloqueio resolvido depois diminui essa contagem, na mesma gravação em que `resolvido_em` deixa de ser `null`; a `classe` dele não muda. A task muda para `bloqueada` no frontmatter e na prosa de `tasks.md`.
3. **Classe `defeito_de_plano`: devolva o plano ao planejamento agora**, sem abrir task nova e sem esperar o fim das outras — continuar executando sobre um plano que já se sabe errado só produz mais trabalho para desfazer. Se o plano for legado (sem `00-PLANEJAMENTO.md`), migre antes, com o orçamento da F6 e o dono que o humano declarou: rode os comandos da migração que o `bloqueios.sh resolver` imprime, já com o caminho do script e a raiz (o `criar` com `null`, o dono e o teto, e depois o `checkpoint`) (DS-225). Sem essa declaração, não invente teto nem dono: o comando abaixo recusa `planejamento_legado` sem gravar nada, e o comando da migração vai como pauta do relatório final. Com o B-NN registrado (passo 1) e a task gravada como `bloqueada` (passo 2):

   ```bash
   bash <raiz-da-skill>/scripts/planejamento.sh replanejar-execucao <slug>
   ```

   O gatilho é a **chave** `classe` dos B-NN abertos, lida por `scripts/bloqueios.sh listar` — nunca a descrição. Todos os abertos precisam ser `defeito_de_plano`: vários entram numa rodada só, em ordem de id. O que fazer com a resposta:

   - `replanejamento=iniciado` (código `0`): estado `replanejar_execucao`, `replanejamentos_f6` consumido, checkpoint feito. **Pare a F6** e siga para a F3 (`references/03-plano.md`, "Retorno da F6").
   - `replanejamento=retomada` (código `0`): a rodada já existia — sessão retomada. Nada foi consumido de novo; siga para a fase que `proxima=` indica.
   - `replanejamento=esgotado` (código `0`): o orçamento da F6 já foi consumido e o estado é o terminal `replanejamento_execucao_esgotado`. **Pare**, entregue o relatório final e devolva o controle: decidir o que fazer é de quem declarou o orçamento.
     - **O teto da F6 não se amplia** (DS-223). Nem `criar` com outro orçamento ("orçamento não muda em silêncio"), nem uma segunda autorização tardia (ela fixa o teto uma vez, e só vale para `orcamento_f6_nao_declarado`), nem edição do YAML. O relatório final diz onde o defeito está, porque a rota depende disso:
       - **PR ainda aberto com achado de revisão válido** (inclusive o achado que chega depois do E8): a remediação não tem como entrar nesta feature, e o PR não é mesclável enquanto o achado não for remediado (`REVIEW EVIDENCE` da mergex, "bloqueio corrigível por remediação"). Fechar o PR e abrir trabalho sucessor a partir da main, ou mantê-lo aberto até a decisão, é escolha humana; nunca mesclar com o achado aberto nem editar o plano para caber.
       - **Código já na main** (uma sprint anterior mesclada, ou o PR mesclado por decisão humana fora do método): a correção sai por OC da runx, a partir da main. Uma OC só corrige o que já está na main: ela não serve para código que só existe no PR aberto.
       - **Sprint sem PR com código fora da main** (as tasks têm o commit do E1, o PR nunca abriu, e o próprio E2 da sprint só passa com a correção): a sprint fica encerrada sem PR, no terminal `replanejamento_execucao_esgotado`. O trabalho sucessor sprintx nasce, sem base encadeada e sem `expxBase`, da base padrão do projeto, a mesma em que a sprint teria entrado (a F1 a determina pela ordem do item 1 de `references/01-ingestao.md`, sem base informada pelo caller: `CONVENCOES.md`, depois `origin/HEAD`, e por fim a branch atual quando ela é a principal (`main`, `master`, `develop` ou equivalente); confira que é essa antes de seguir), e absorve no plano dele as tasks não entregues e a correção, com os arquivos em `cria`/`altera`. O código já escrito pode ser reaproveitado task a task, nos commits do E1 do sucessor; a branch da sprint não é mesclada. Não empilhe o sucessor sobre uma predecessora que não pode ser mesclada: o empilhado só entra depois dela (`references/09-revisao.md` da `mergex`), e ela só passaria no E2 com a correção que está nele, o que fecha um ciclo. Nunca task nova na sprint encerrada, nem edição do plano para caber.
   - `replanejamento=recusado` com `estado=replanejamento_execucao_recusado` e `proxima=PARAR` (código `5`) — recusa **operacional**, gravada e persistida: `classes_mistas` (há bloqueio aberto de outra classe ou legado; nenhuma precedência é inventada), `orcamento_f6_nao_declarado` ou `orcamento_f6_legado` (e `planejamento_legado`, só num arquivo gravado por versão anterior à DS-225: nenhum comando sai dele, e a saída é decisão humana). O estado terminal e o motivo (`recusa_replanejamento_f6`) estão no `HEAD` da `feature/<slug>` quando o checkpoint commitou (`checkpoint=commit` ou `sem_mudanca`): uma sessão nova, ou outra árvore, lê o mesmo resultado em `fase` e em `replanejar-execucao`, que o repete sem gravar nada. Sem Git, fora da `feature/<slug>` ou com a pasta ignorada, o checkpoint sai `ignorado_*` e o terminal fica só no disco desta árvore: diga isso no relatório final, porque outra árvore não o vê. **Não abra task nova**: encerre com o relatório final, com o motivo e os bloqueios abertos como pauta.
     - **Somente uma decisão humana explícita** pode autorizar o orçamento tardio da F6, e apenas
       quando o motivo durável é `orcamento_f6_nao_declarado`. Nesse caso execute o
       `autorizar-replanejamento-execucao` pela instrução canônica do `references/03-plano.md`
       (com `bash`, o caminho do script, o teto e quem autorizou). Não edite o YAML e não reutilize
       `orcamento_declarado_por` como autoridade tardia. A resposta pode ser
       `autorizacao_f6=aplicada`, `autorizacao_f6=retomada` ou `autorizacao_f6=checkpoint_pendente`;
       nesta última, rode o checkpoint (instrução canônica no `references/02-descoberta.md`) e repita.
       A ordem de uma repetição é `argumentos → congeladas/parciais → B-NN/task se pendente → persistência`. O próprio `checkpoint <slug>` repete as provas antes de preparar o índice.
       Códigos: `0` aplicada/retomada; `2` trava existente, fronteira ou parcial (com `motivo=` estruturado); `3` checkpoint; `4` contrato; `5` transição ou indisponibilidade da trava; `64` uso.
       Qualquer outro motivo permanece terminal.
   - `replanejamento=recusado` com o estado ainda `aprovado` (código `5`) — `sem_bloqueio_aberto`, `sem_defeito_de_plano` ou `estado`: erro de quem chamou, **nada foi gravado**. **PARE** e relate: registre o B-NN com a classe certa (passo 1) antes de chamar.
   - `motivo=fronteira_insegura` (código `2`): há sujeira na árvore que **não se atribui inequivocamente à task bloqueada** — `nao_preservaveis=` lista cada caminho com o motivo (`task_irma:`, `task_concluida:`, `compartilhado:`, `nao_declarado`, `staged`, `estado_nao_mecanico`, `nao_identificavel`, `segredo`). **PARE** e relate. Nunca `stash`, nunca limpe, nunca descarte: o retorno ao planejamento só começa em fronteira segura.
   - **Fronteira segura não é árvore limpa.** O trabalho parcial da **própria** task bloqueada é preservado: um caminho declarado em `arquivos` da task bloqueada e de nenhuma outra task, não staged, novo, modificado ou removido, sem segredo. É o caso do teste que a task escreveu primeiro, como manda a ordem TDD, antes de descobrir que precisava de um arquivo da irmã. O script grava a lista em `parciais_replanejamento_f6` (caminho, task, estado Git e hash do conteúdo), no `00-PLANEJAMENTO.md` commitado, e **não toca** nesses arquivos: nada de commit parcial, `stash`, `reset` ou descarte.
   - `motivo=parcial_divergente` (código `2`, na retomada e em todo portão da rodada): a árvore mudou desde que a rodada a preservou — um caminho preservado mudou de conteúdo ou de estado, sumiu, foi para o índice, ou apareceu sujeira nova. **PARE** e relate; nada foi gravado.
   - `motivo=parcial_perdido` (código `2`; `fase` responde `fase=PARAR` com `trabalho_parcial=perdido`): a rodada preservou trabalho parcial e esta árvore não tem nenhum dele — worktree perdida ou outro clone. O conteúdo parcial **não se reconstrói** do estado versionado, e nada o reconstrói. É **perda de estado de execução**, não decisão de produto: não registre `lacuna_de_decisao`, não abra B-NN novo durante a rodada. **PARE** e relate; no relatório, a condição é `prerequisito_ausente` — o que falta é a árvore de execução, que está fora do repositório versionado. Restaurados os mesmos arquivos, byte a byte, o portão volta a passar.
   - Código `3`: checkpoint pendente — rode o checkpoint (a instrução canônica está em `references/02-descoberta.md`) e repita. Código `4`: a task do B-NN não está gravada como `bloqueada`, ou o arquivo de estado é inválido — corrija o registro e repita.
4. Qualquer outra classe: pule para a próxima task paralelizável cujas dependências estão satisfeitas.
5. NUNCA pare para esperar resposta humana. Se não resta nenhuma task executável, encerre com o relatório final — os bloqueios são a pauta do usuário, não uma conversa sua.

**Resolver um bloqueio** é sempre pelo script, nunca editando `resolvido_em` à mão:

```bash
bash <raiz-da-skill>/scripts/bloqueios.sh resolver <slug> <B-NN>
```

Ele grava só `resolvido_em`, `atualizado_em` e a marca de resolvido na linha da prosa; a classe não muda. `lacuna_de_decisao`, `prerequisito_ausente`, `suite_vermelha`, `task_reivindicada`, `revisao_incompleta` e o legado são resolvidos por ele quando a causa deixa de existir; `revisao_defeito` e `revisao_contestada`, quando o desenvolvedor corrige o código ou rejeita o achado, e a revisão da task sai `0`. **`defeito_de_plano` não**: editar o plano não resolve um defeito de plano, e o script recusa (código `5`) até o plano replanejado voltar a `aprovado` pela F5 — quem o resolve é o fechamento da rodada que ele abriu, junto com a reabertura da task. A recusa diz o motivo (`motivo: fora_da_rodada`, `rodada_nao_aprovada`).

**Plano legado (sem `00-PLANEJAMENTO.md`)** (DS-224): não há rodada que resolva o `defeito_de_plano`, e o `resolver` diz isso e imprime os comandos da migração, executáveis como saem (com `bash`, o caminho do script, o slug e a raiz): o `criar` com `null`, o dono e o teto que o humano declarar (nada é inventado), nos marcadores `DECLARADO_POR` e `MAX_REPLANEJAMENTOS_F6`, que não são sintaxe da shell: colado sem a troca, o comando é recusado pelo `criar`, nunca vira redirecionamento, o `checkpoint` e, depois, o `fase`, que diz se o plano migrado está na F6 (então o `replanejar-execucao` do passo 3) ou voltou à F3 (o `replanejar-execucao` vem depois de F3, F4 e F5). Os comandos impressos levam o `SPRINTX_RAIZ` que o `resolver` usou, quando ele veio do ambiente, e saem citados pela shell. Migre **antes** do `replanejar-execucao`: sem a migração, ele recusa `planejamento_legado` (código `5`) sem gravar nada e dá o mesmo comando (DS-225). A migração não abre rodada nem consome o orçamento da F6; ela nasce no estado que o disco mostra (DS-137). Se a última linha `VEREDITO:` de `00-AUDITORIA.md` for `NÃO` — inclusive quando a rodada seguinte não usou essa linha —, o plano volta à F3, e as rodadas da F5 que vêm antes do replanejamento da execução são do laço F3 ↔ F5, contadas nas reprovações da F5, nunca no orçamento da F6. O checkpoint da migração sai rotulado `f5 rodada 1`: é a rodada legada, não uma passagem nova pela F5.

## Portões de fase e de sprint

- Fase só é dada como concluída quando seu `criterio_saida` é verdade.
- Sprint só é dada como concluída quando seu `criterio_saida` é verdade.
- **Onde esses critérios moram depende do formato da sprint** (regra única em `references/00-schema.md`, "Como resolver o formato de uma sprint"): nos três arquivos, em `fases.md` e `sprint.md`; no condensado (`tasks.md` com `kind: plano`), em `fases[].criterio_saida` e `sprint.criterio_saida` do frontmatter do próprio `tasks.md`. **Nenhuma condição afrouxa por causa do formato** — só muda onde você lê e onde você grava.
- Critério não atendido = não avança para a próxima fase/sprint; trate como bloqueio `defeito_de_plano` se não houver task que o resolva.

### A suíte inteira é cobrada aqui

**Confira antes que a árvore não tem trabalho de outra sessão** (regra 21): arquivo sujo
(`git status --porcelain --untracked-files=all`) fora do `arquivos` de qualquer task da
feature, ou task `em_andamento` reivindicada por outra sessão. Achando qualquer um dos dois,
**não rode a suíte e não feche a sprint** — anuncie o que está contaminando a árvore e
aguarde; isso não é falha da sprint, é árvore ainda não pronta.

**Antes de dar qualquer sprint como concluída, rode a suíte INTEIRA e exija 0 failed.**

Durante a sprint cada task roda o subconjunto que lhe cabe e grava `suite: parcial`. É neste
portão que a garantia de que nada mais quebrou é efetivamente cobrada — a sprintx não tem um
estágio de QA depois da execução, então o fim da sprint é o último ponto em que uma quebra
colateral ainda é barata de achar.

- Suíte inteira vermelha: a sprint **não fecha**. Corrija, ou registre bloqueio `suite_vermelha` em
  `00-BLOQUEIOS.md` e trate como qualquer outro critério de saída não atendido.
- Vermelha só por ambiente (as condições do passo 3): a sprint fecha, com aviso. No relatório da
  sprint, registre o resultado como vermelho, com `suite_falhas` e a saída colada. Com a
  `mergex`, confira por
  `bash .claude/skills/mergex/scripts/portao-v2.sh --conferir-falhas --base <branch_base> <caminhos>`.
  Um único arquivo fora da lista, ou tocado pelo diff, mantém a sprint aberta.
- Suíte inteira verde: cole a saída no relatório da sprint e siga. As tasks daquela sprint
  **permanecem com `suite: parcial`** — o valor descreve o que rodou para aquela task, e
  reescrevê-lo em massa apagaria justamente essa informação.
- Escreva a suíte inteira no `criterio_saida` da sprint desde a F3, para que o portão seja
  verificável e não dependa de alguém lembrar dele aqui.

## Passo 3 — Atualizar o histórico de esforço

Ao fim do trabalho (tudo concluído, ou nada mais executável), atualize `docs/sprintx/estimativas/HISTORICO.md` a partir de `assets/TEMPLATE-HISTORICO.md` (`kind: estimativa_historico`, contrato em `references/00-schema.md`). Este é o único arquivo da skill que é **apendado**, nunca sobrescrito: entrada de trabalho anterior não se apaga nem se reescreve. Se o arquivo não existir, crie-o a partir do template.

**Quem é dono deste arquivo.** `docs/sprintx/estimativas/HISTORICO.md` é o **artefato global de
método da `sprintx`**. Ele não é arquivo de produto, não pertence a nenhuma task e **não é
feature-local**: mora fora de `features/` porque a calibração atravessa trabalhos, é lida por
features futuras e precisa sobreviver a máquina, sessão e worktree. Por isso ele é
**deliberadamente versionado** — ao contrário do rastro e do `.expx/estado.json`, que são
estado local e ficam fora do versionador (`references/01-ingestao.md`).

Com a `mergex` instalada, a `sprintx` **escreve** e a `mergex` **versiona**: o `HISTORICO.md`
entra no commit de artefatos de método que antecede o push (E6), junto com os artefatos da
feature, e **não deve aparecer como desvio** na classificação de atenção humana — ele é
artefato de método declarado, não arquivo fora do plano. Continua sujeito à varredura de
segredo como qualquer outro arquivo do commit.

Sem a `mergex`, a `sprintx` grava o arquivo do mesmo jeito e **não commita**: versionamento
nunca é trabalho desta skill na F6 — a única exceção são os checkpoints de planejamento, que
terminam antes dela (`references/02-descoberta.md`). Um `HISTORICO.md` não rastreado ao fim de uma execução standalone
é o resultado esperado, não uma pendência.

Uma entrada por task **concluída**, com: `trabalho_id`, `task_id`, `tipo_task`, `area`, `sinais`, `estimado_min`, `estimado_max`, `estimado_media`, `real`, `desvio` e `duracao_observada`. Task `bloqueada` não entra — ela não tem real completo a registrar.

**O desvio.** Se `docs/sprintx/features/<slug>/00-ESTIMATIVA.md` existe, cada entrada traz o estimado daquela task e o desvio entre estimado e real:

```
desvio_calibracao_task = arredonda( real / estimado_media )   # estimado_media = (o + 4m + p) / 6
arredonda(x)           = duas casas decimais, meio para cima (half-up)
```

`1,00` é o alvo; `1,40` significa que levou 40% a mais que o previsto.

**Precisão e desempate (DS-160).** São **duas casas decimais**, com desempate **half-up**: terceira casa exatamente `5`, a segunda sobe. A razão `1,125` vira `1,13`, nunca `1,12`. As duas casas são **fixas**: a razão `1,2` grava-se `1.20` no YAML e escreve-se `1,20` na prosa — nunca `1.2`. O arredondamento tem **estágio**: cada `desvio` é arredondado **antes** de ser persistido, e é o valor persistido que a calibração agrega. Sem a precisão fixa, dois executores honestos gravam números diferentes do mesmo histórico, e a unicidade do agregador (DS-37) não basta para fechar a conta.

**A duração observada, vinda do rastro.** O rastro registra o instante de `task_iniciada` e de `task_concluida`, o que dá a duração de cada task **sem ninguém anotar nada** (`references/08-rastro.md`). Use-a para conferir o `real` que você anotou no Passo 2 — mas **não a confunda com esforço**:

> Tempo de parede não é esforço. Uma task "aberta" por seis horas pode ter tido vinte minutos de trabalho e um almoço no meio.

Por isso a duração vinda do rastro entra no `HISTORICO.md` como `duracao_observada`, um campo distinto de `real`, e **nunca a substitui**. Quando as duas divergirem muito, vale o `real` — e a divergência é, ela própria, um sinal de que a task teve interrupção.

Pela mesma razão, a `duracao_observada` **não entra na calibração** — e, por não alimentá-la, **não escolhe o agregador** dela. O que a calibração agrega é o `desvio_calibracao_task`, nunca o `desvio_padrao_task` — razão adimensional, não dispersão em horas —, calculado sobre o `real` anotado por quem executou, que já deixa pausa, reunião e espera de fora: a pausa que distorceria uma média de tempo de parede não chega ao número que calibra, porque tempo de parede não entra nele. Por isso o agregado por tipo é a **média** dos `desvio_calibracao_task`, nunca a mediana.

Se a F3.5 não rodou (não existe `00-ESTIMATIVA.md`), registre o real mesmo assim, com `estimado_min`, `estimado_max`, `estimado_media` e `desvio` em `null`: o real continua alimentando a comparabilidade por tipo e área nas estimativas futuras.

**Recalcule a tabela de calibração por tipo** ao acrescentar as entradas. A calibração agrega somente **entrada calibrável** (DS-164), a entrada encerrada cujo `desvio` persistido é número: para cada `tipo_task`, `entradas` conta somente as entradas daquele tipo com `desvio` numérico (não nulo), e `desvio_medio` é a média somente dessas entradas elegíveis — os `desvio_calibracao_task` **já persistidos**, a chave `desvio` como ela está gravada, nunca a média das razões brutas —, **arredondada de novo** a duas casas com half-up. O divisor é o número de entradas elegíveis, e cada entrada com `desvio: null` fica fora dele — nunca como zero. E `fator_ativo` é `true` com **3 ou mais entradas elegíveis** daquele tipo; com 1 ou 2, o item do tipo existe na `calibracao` com `fator_ativo: false`. Exemplo: `desvio` persistidos `1.13`, `1.13`, `1.17` e `1.20` dão média `1,1575`, que se grava `desvio_medio: 1.16` com `entradas: 4`; acrescentar três entradas do mesmo tipo com `desvio: null` não muda nem o contador nem a média. Esse desvio é o que vira fator de correção nas estimativas seguintes — e ele é sempre declarado na saída da estimativa, nunca embutido em silêncio (`references/07-estimativa.md`).

**Calibração vazia tem forma própria.** Se o recálculo não encontrar **nenhuma entrada elegível** em tipo nenhum — o caso do primeiro trabalho do projeto, e de todo trabalho que rodou sem a F3.5, em que `desvio` é `null` em cada entrada —, grave `calibracao: []` e a tabela `Calibração por tipo de task` **só com cabeçalho e separador, sem nenhuma linha de dados**. Uma linha de dados por item de `calibracao`, e nenhuma linha fabricada para a tabela não ficar vazia: `—` é a regra de célula ausente de uma linha real (`assets/TEMPLATE-HISTORICO.md`), e `| — | — | — | — |` declara um `tipo_task` fora do enum — tabela sem linha de dados é o que diz a verdade sobre `calibracao: []`.

Se houve estimativa, inclua no relatório final (Passo 4) uma linha por sprint com estimado × real e o desvio, para que a divergência fique visível junto com as demais.

## Passo 3.1 — Fechar o trabalho: agregar e gravar o `FECHAMENTO.md`

Ao fechar a **última task** (tudo concluído, ou nada mais executável), o trabalho ainda não
acabou: falta torná-lo encontrável. Este passo é o que coloca a feature no índice.

**Primeiro, agregue no `ORQUESTRADOR.md`.** Percorra todos os `sprint-NN/tasks.md` do trabalho
e monte a união dos campos `arquivos` (`cria` + `altera`) de **todas as tasks `concluida`**:

- Task `bloqueada` ou `pendente` **não entra** — ela não alterou arquivo nenhum.
- **Sem repetição.** O mesmo arquivo tocado por seis tasks aparece UMA vez. Um arquivo que uma
  task `cria` e outra `altera` também aparece uma vez só: a lista é de arquivos, não de
  eventos.
- Caminhos relativos à raiz do repositório, na mesma forma em que aparecem nas tasks. Ordene
  como preferir; a ordem não é contrato, a ausência de duplicata é.

Grave o resultado em `arquivos_alterados` no frontmatter do `ORQUESTRADOR.md`, e confira que
`modulo_afetado` continua verdadeiro: se a execução tocou um módulo que o plano não previa
(uma divergência do Passo 4, seção 4), acrescente-o agora — o campo descreve o que foi feito,
não o que se pretendia fazer. Reescreva `atualizado_em`, e também `estagio`, `status` e
`concluido_em`, como o critério de saída desta fase já exige.

**Depois, grave `docs/sprintx/features/<slug>/FECHAMENTO.md`**, a partir de
`assets/TEMPLATE-FECHAMENTO.md` (`kind: fechamento`, contrato em `references/00-schema.md`). Os três campos de indexação são cópia fiel do que o
`ORQUESTRADOR.md` acabou de receber. Os quatro campos de conteúdo saem do trabalho que você
acabou de executar:

- `resumo` — uma linha sobre o que a feature entregou. O que o sistema faz agora que não fazia
  antes, não o que você fez.
- `decisao_principal` — a decisão de maior impacto, uma linha. Normalmente uma das linhas
  `D-NN` de `00-DECISOES.md`; quando for, use a mesma redação. Quando a decisão de maior
  impacto tiver surgido na execução, é ela que entra.
- `risco_residual` — o que ficou por observar: limite não testado, bloqueio aberto, caminho
  que a suíte não cobre. Nada ficou? Escreva a frase que diz isso — a chave nunca é `null`.
- `testes_adicionados` — quantos testes o trabalho criou (não o tamanho da suíte).

Abaixo do frontmatter, prosa curta com o **mesmo conteúdo**: resumo, decisão principal e risco
residual em texto corrido, como esta skill já escreve para humano. O YAML e a prosa dizem a
mesma coisa.

O `FECHAMENTO.md` é o equivalente, do lado Build, ao relatório técnico da runx.
**Sem ele, feature nova não entra no índice**: um `memox` instalado no projeto conheceria
apenas as ocorrências, e metade da história do sistema ficaria invisível para o próximo
trabalho — inclusive para o seu. Não deixe este passo para "depois do relatório": o relatório
é para o usuário desta sessão, o fechamento é para quem chegar daqui a seis meses.

Se o trabalho terminou com tasks bloqueadas (nada mais executável), o `FECHAMENTO.md` é
gravado do mesmo jeito, com o que de fato foi entregue: `arquivos_alterados` traz só as tasks
concluídas, e os bloqueios abertos são o `risco_residual`. Um fechamento parcial registrado
vale mais que um fechamento perfeito que nunca aconteceu.

**Por último, feche o trabalho no estado da barra.** Com o `FECHAMENTO.md` gravado, grave
`.expx/estado.json` com `trabalho: null`, `fase: null` e `task: null`
(`references/09-estado.md`). `tasks_concluidas` e `tasks_total` ficam como estão: são o placar
do que foi entregue, e a barra continua mostrando `4/9` depois do fim, o que é exatamente a
informação útil. `bloqueios` fica com a contagem dos que continuaram abertos. O arquivo
continua existindo — fechar trabalho não é apagar o estado.

Este é o último passo do trabalho, e é o mais dispensável de todos: se `.expx/` não existir, ou
se a gravação falhar, o trabalho está entregue do mesmo jeito. Registre no rastro e siga.

## Passo 3.2 — Entrega

Se `.claude/skills/mergex/SKILL.md` existir, acione as **etapas E2 a E8 da `mergex`**, nesta
ordem: portão de prontidão, classificação da atenção humana, descrição do pull request, pacote
de QA, push, abertura do PR e registro da entrega. Os artefatos de método deste
trabalho são a pasta `docs/sprintx/features/<slug>/` **e** o `docs/sprintx/estimativas/HISTORICO.md`
(Passo 3), que é global e entra no mesmo commit de artefatos, antes do push. Sem a `mergex` instalada, siga direto para o
Passo 4 — e não escreva nada sobre a ausência dela.

**A ordem é crítica, e este passo vem depois do Passo 3.1 inteiro.** Primeiro a execução
possível termina, depois os portões de sprint rodam, depois o `FECHAMENTO.md` é gravado — e
**só então** E2 a E8. O `FECHAMENTO.md` precisa já existir quando o E2 começa, porque ele entra
no commit de artefatos de método que a `mergex` faz antes do push; gravado depois, ficaria de
fora da entrega.

Se o portão devolver `BLOQUEADO`, **inclua no relatório final o que ele apontou** e não tente
contornar: a `mergex` barra e explica, nunca maquia. Achado de auditoria ALTA em aberto na F5
faz o portão barrar, e sprint fechada sem a suíte inteira registrada aparece como aviso do
portão.

**A integração para no E8.** Não sugira o merge, não encadeie a revisão e não mencione o
comando de revisão da `mergex` — nem no relatório, nem como próximo passo, nem como dica.
Integrar código é decisão humana: o desenvolvedor chama a revisão pelo nome, quando quiser.

## Passo 4 — Relatório final

Ao terminar (tudo concluído, ou nada mais executável), entregue ao usuário um relatório com exatamente estas seções — a 5ª existe apenas quando a `mergex` estiver instalada:

1. **Concluído por sprint** — por sprint: tasks concluídas / total, e o que ficou funcionando.
2. **Bloqueios** — o conteúdo de `00-BLOQUEIOS.md` (ou "nenhum").
3. **Saída da suíte** — o resultado da última execução completa da suíte de testes, colado, não resumido de memória.
4. **Divergências entre o plano e a realidade** — tudo que foi diferente do planejado (arquivo a mais, teste ajustado, limite da base que se comportou diferente), uma linha por divergência.
5. **Entrega** — **somente quando a `mergex` estiver instalada** (Passo 3.2), com o que estiver disponível: a branch, a quantidade de commits, o resultado do portão, a contagem das três faixas de atenção humana, e a URL do pull request (ou o caminho de `PR.md`, quando a ferramenta do serviço não estiver disponível). Se o portão devolveu `BLOQUEADO`, é aqui que o motivo aparece, dito com todas as letras. Sem a `mergex`, esta seção **não existe**: não a crie vazia e não avise que ela falta.

Ao entregar o relatório, informe também, em uma linha, que o `FECHAMENTO.md` foi gravado e
quais módulos ele declara — é assim que o usuário sabe que a feature entrou no índice.

## Critério de saída da fase

- [ ] Toda task está `concluida` ou `bloqueada` (nenhuma `pendente`/`em_andamento` executável restante).
- [ ] `tasks.md` atualizado com data e resultado de suíte em cada task concluída.
- [ ] Toda task concluída tem `suite: parcial` ou `suite: verde`, ou `vermelha` só por ambiente, com `suite_falhas` toda em `.expx/falhas-de-ambiente.tsv` e fora do diff. Nenhuma com `nao_executada`.
- [ ] Toda sprint concluída teve a suíte INTEIRA executada, com a saída colada no relatório: verde, ou vermelha só por ambiente, com `suite_falhas` registrada.
- [ ] Em todo arquivo de estado tocado, o frontmatter está válido e coerente com a prosa: `status`, `concluida_em`, `suite` e `atualizado_em` refletem o estado real (`references/00-schema.md`).
- [ ] Se o trabalho inteiro foi entregue, `ORQUESTRADOR.md` teve `estagio`, `status`, `concluido_em` e `atualizado_em` reescritos; sprints e fases concluídas tiveram `status` atualizado onde o formato daquela sprint o guarda — `sprint.md` e `fases.md` nos três arquivos, `sprint.status` e `fases[].status` do `tasks.md` no condensado.
- [ ] Toda task concluída tem o esforço real registrado em `tasks.md`.
- [ ] Toda task que chegou da F5 com `[fraco:teste]` teve o teste endurecido e vermelho pelo motivo esperado antes do primeiro código de produto, e o `sprintx-revisor-testes` confirmou que cada implementação errada registrada é discriminada — ou a task está `bloqueada` sem implementação.
- [ ] `docs/sprintx/estimativas/HISTORICO.md` recebeu uma entrada por task concluída, com o desvio calculado (ou `null` quando não houve estimativa), e a tabela de calibração por tipo foi recalculada — com uma linha de dados por item de `calibracao`, ou apenas cabeçalho e separador quando `calibracao` é `[]`.
- [ ] `ORQUESTRADOR.md` teve `arquivos_alterados` agregado (união sem repetição dos `arquivos` das tasks concluídas) e `modulo_afetado` conferido contra o que a execução de fato tocou.
- [ ] `FECHAMENTO.md` existe em `docs/sprintx/features/<slug>/` com frontmatter `kind: fechamento` válido e a prosa correspondente abaixo dele.
- [ ] Relatório final entregue com as 4 seções — 5 quando a `mergex` estiver instalada, com a seção **Entrega**.
- [ ] Com a `mergex` instalada: o E0 rodou depois do `ORQUESTRADOR.md` e antes da primeira task, o E1 rodou depois de cada task dada como `concluida`, e o E2 a E8 rodaram com o `FECHAMENTO.md` já gravado. Portão `BLOQUEADO` aparece no relatório e não foi contornado. Sem a `mergex`, nenhum desses passos aconteceu e nada nesta fase mudou por causa disso.
- [ ] `.expx/estado.json` fechou o trabalho (`trabalho`, `fase` e `task` em `null`), ou `.expx/` não existe no projeto, ou a falha de gravação está registrada no rastro. Este item **nunca impede** a fase de ser dada como concluída: o arquivo é de exibição, e sua ausência é inofensiva.
