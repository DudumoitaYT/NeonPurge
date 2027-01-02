# LEGADO — NEON PURGE (`neon-purge.html`)

Documentação preservada do jogo anterior, agora em `neon-purge.html` (o jogo ativo do repo é o `index.html`, com o guia em `AGENTS.md` e o estado em `STATE.md`). O NEON PURGE segue jogável ao abrir `neon-purge.html` no navegador, incluindo loja, chefes, modo dev e co-op online. Para mexer nele, vale o que está abaixo (referências a `index.html` significam `neon-purge.html`).

---

# NEON PURGE — AGENTS (legado)

Guia operacional para agentes. Estado atual: `STATE.md`.

## Regras de ouro
- `index.html` é o jogo inteiro (HTML + CSS + JS): único arquivo, offline, sem build, bundler, `package.json`, imagens ou áudio externos.
- Sem dependências: JS puro + Canvas 2D + WebAudio. Singleplayer só busca Google Fonts (com fallback local); co-op online usa MQTT sobre WSS público (HiveMQ primário, fallback EMQX; `?broker=wss://...` opcional) e é opcional.
- pt-BR na UI, nos docs e nos commits.
- Desktop + toque: toda mecânica funciona com teclado/mouse e com toque (joystick virtual, botão DASH, mira automática).
- `localStorage`: `neonpurge_credits`, `neonpurge_owned`, `neonpurge_map`, `neonpurge_skin`, `neonpurge_best`; não renomear sem migração.
- `window.__NP` (fim do script) é contrato de teste: manter coerente ao mudar/renomear lógica, estender se preciso, nunca interferir na jogabilidade.
- Autorização permanente: ao concluir qualquer mudança de jogo ou docs, fazer `git add`, `git commit` e `git push` em `origin main`.

## Mapa do `index.html` (símbolos-chave)
- Estado/loop: `state` (menu|playing|levelup|paused|over|dying|shop|dev|coop), `G`, `newGame`, `update`, `render`, `loop`.
- Loja/carteira: `SAVE_KEYS`, `MAPS`, `SKINS`, `WEAPONS`, `ownedItems`, `openShop`, `closeShop`, `buyOrEquip`, `renderShop`, `refreshWallet`.
- Melhorias: `UPGRADES`, `currentChoices`, `chooseUpgrade` (aplica a todos em co-op).
- Inimigos: `ENEMY_TYPES`, `spawnEnemy(type, x, y, bossIdx)`, `updateEnemies`, `drawEnemies`, `killEnemy`; `activePlayers`, `nearestPlayerTo` para alvos em co-op.
- Chefes: `BOSSES`, `bossForWave(w)`, `beginBossCine`/`updateBossCine`/`G.cine`, `updateBoss`, `paintBoss`, `drawBossExtras`, `drawBossCine`, `updateSinguls`/`G.singuls`, `G.bossAlive`; `introT` decresce em `updateEnemies` (fora da cinemática).
- Armas: `firePlayer(p = G.player)`, `weaponById`, `splashDamage`, `chainLightning`.
- XP/efeitos: `drawOrbs` (alvo mais próximo), `G.arcs`/`drawArcs`, `G.hazards`/`updateHazards`/`drawHazards`.
- HUD/áudio: `drawHUD`, `drawBullets`, `drawEnemyBullets`, `drawPlayer(target)`, `SFX` (`SFX.shoot(style)` por arma).
- Modo dev: `DEV`, `DEV_SLIDERS`, `startDevRun`, `devSpawnBoss`, `openDevSetup`, `toggleDevPanel`.
- Co-op: `COOP` (sala, roster, inputs, timers, status, `vis`/`pred*`), `openCoop`, `coopCreateRoomNow`, `coopJoinRoom`, `coopHostStartMatch`, `startCoopHostRun`, `setupHostCoopPlayers`, `startCoopClient`, `coopSendStart`, `coopSnapJson`, `coopApplySnapshot`, `coopClientPredict`, `coopSmoothList`/`coopSmoothStep`, `coopPublishTiming`, `updateRemotePlayer`, `activePlayers`, `nearestPlayerTo`, `coopLeaveRoom`. Tópicos MQTT: `neonpurge/v1/lobby` e `neonpurge/v1/r/<CODIGO>/in|out`. Host autoritativo publica snapshots em `/out` e assina `/in`; clientes publicam input em `/in` e assinam `/out`. Cadência 50 ms (20 Hz); fallback EMQX cai para 100 ms (10 Hz).

## Ambiente e testes
- Linux CachyOS: Python 3 (`python3`), Chromium `/usr/bin/chromium`. Temporários em `/tmp/opencode`; apagar ao fim. Sem Node e sem PIL.
- Receita headless: copiar `index.html` para `/tmp/opencode/test.html`, injetar `<script>` antes de `</body>`, rodar `chromium --headless=new --no-sandbox --disable-gpu --no-first-run --hide-scrollbars --window-size=1280,800 --user-data-dir=<perfil-tmp> --virtual-time-budget=N --dump-dom file:///.../test.html` e ler JSON em `<pre id="out">`.
- Screenshot: `--screenshot=<png>`; usar `hold(true)` + `step(0)` e deixar o loop renderizar; `--virtual-time-budget` BAIXO (12.000–30.000) para não queimar no `requestAnimationFrame`.
- Rede/co-op: `--virtual-time-budget` não espera WebSocket; testar MQTT real com tempo real via Chromium `--headless=new --remote-debugging-port=<porta>` + CDP (`Runtime.evaluate` com `awaitPromise`, `Input.dispatchKeyEvent`, `Page.captureScreenshot`), 2–4 navegadores/perfis separados. Brokers públicos: `wss://broker.hivemq.com:8884/mqtt` (primário) e `wss://broker.emqx.io:8084/mqtt` (fallback); `?broker=wss://...` força/troca o broker.
- Nunca subir servidor HTTP: abrir `file:///.../index.html` diretamente.
- Estresse longo (5 armas × 3.600 quadros) é caro e foi pulado a pedido do usuário: não rodar salvo pedido explícito.
- `__NP` fluxo: `hold(true)` congela update (render segue); `step(dt)` = update + render; `tick(dt)` = só update; `startGame`, `chooseUpgrade(i)`, `spawnEnemy`, `killEnemy`, `gainXp`, `hurtPlayer(dmg, target?)`, `tryDash`, `pauseGame`, `resumeGame`, `quitToMenu`, `G`, `state`, `choices`.
- `__NP` loja/dados: `setCredits`, `buyOrEquip`, `openShop`, `closeShop`, `setTab`, getters `credits`, `owned`, `activeMapId`, `activeSkinId`, `shopTab`, `best`; `UPGRADES`, `WEAPONS`, `BOSSES`, `ENEMY_TYPES`, `bossForWave`, `weaponById`, `firePlayer`, `splashDamage`, `chainLightning`, `BOSS_EVERY`, `BOSS_CINE_TIME`, `BOSS_HP`, `finishBossCine`.
- `__NP` dev/co-op: `DEV`, `DEV_SLIDERS`, `startDevRun`, `devSpawnBoss`, `setDevChoice`, `setDevSlider`, `resetDev`, `openDevSetup`, `closeDevSetup`, `toggleDevPanel`; `COOP`, `openCoop`, `closeCoop`, `coopCreateRoomNow`, `coopJoinRoom`, `coopHostStartMatch`, `startCoopHostRun`, `startCoopClient`, `coopSnapJson`, `coopApplySnapshot`, `coopOnMessage`, `coopOnRoomMessage`, `coopLeaveRoom`, `coopPublishRoom`, `coopPublishLobby`, `coopSendSnapshot`, `coopSendStart`, `coopPublishTiming`, `activePlayers`, `nearestPlayerTo`, `updateRemotePlayers`, `startCoopTest(n)` (host local com bots `botN`).
- Ponteiro: `window.dispatchEvent(new PointerEvent('pointermove', { pointerType: 'mouse', clientX, clientY }))`; `canvas.dispatchEvent(new PointerEvent('pointerdown', { pointerType: 'mouse', button: 0, clientX, clientY }))`.

## Pegadinhas do ambiente
- Chromium headless ignora `--virtual-time-budget` para I/O de rede: use CDP em tempo real para MQTT.
- EMQX público descarta QoS 0 acima de ~10 msg/s por cliente (testado 15–25 Hz); HiveMQ entregou 100% até 25 Hz. Não subir a cadência no fallback EMQX.
- `git` pode escrever em `stderr`; validar sucesso por `git status -sb` e `git ls-remote origin main`.
- Pós-push: `git status -sb` deve mostrar `## main...origin/main` (sem `ahead`) e `git ls-remote origin main` deve bater com `git rev-parse HEAD`.
- Só commitar arquivos previstos; nunca versionar temporários, screenshots ou perfis.

## Git
- Repositório: `/home/jeipi/NeonPurge`; `origin` = `git@github.com:DudumoitaYT/NeonPurge.git` (SSH); branch `main` rastreando `origin/main`.
- Identidade local do repo: `DudumoitaYT <125833894+DudumoitaYT@users.noreply.github.com>` (não alterar a global).
- Commits: pt-BR, imperativos, curtos e específicos; um por mudança coerente. Sempre commitar e fazer push ao concluir.
- Nunca usar `--force`, `reset --hard` ou descartar trabalho sem confirmação do usuário.
- Se o push falhar (rede/auth): manter o commit local e relatar.

## Manutenção dos `.md`
- Estilo obrigatório: frases curtas, densidade alta; nunca duplicar balanceamento, bytes, SHA-256 ou o que já está no código/git. Tetos: `AGENTS.md` ≤ ~80 linhas; `STATE.md` ≤ ~60 linhas; passou disso, comprimir ou sobrescrever antes de commitar.
- `STATE.md` — atualizar somente quando: concluir mudança funcional/visual, corrigir bug, rodar validação/testes, mudar status de pendência ou trocar o próximo passo. Sobrescrever o snapshot; histórico recente com no máx. 3 linhas (o resto fica no `git log`).
- `AGENTS.md` — atualizar somente quando: mudar arquitetura, contrato `window.__NP`, chaves do `localStorage`, receita/ambiente de teste ou fluxo de git. Não atualizar em tweaks comuns de gameplay, CSS ou balanceamento.
- `README.md` — removido a pedido do usuário; não recriar sem pedido explícito.
- Não atualizar nenhum `.md` em: leitura/análise, perguntas, ajustes temporários revertidos ou mudanças que não alteram comportamento nem estado de validação.


---

# NEON PURGE — STATE (legado)

## Cabeçalho

- **Última atualização:** 2026-12-31

- **Status:** estável, jogável e validado; melhorias, modo dev, chefes e co-op online com rede suavizada concluídos.

- **Último commit relevante:** co-op online com predição local, suavização, snapshot compacto e HiveMQ primário.

- **Próximo passo:** nenhum (opcional: validar com jogadores reais e avaliar QoS 1/reconexão).

## Escopo existente

- Arcade de sobrevivência em arena (Canvas 2D + WebAudio sintetizado, 5 fundos procedurais, partículas e tremor de tela), ondas de 20 s que escalam; chefes a cada 4 ondas (`BOSS_EVERY`).

- Entrada de chefe com cinemática e luta exclusiva do chefe; 4 chefes com kits próprios (Devorador, Sentinela, Colosso, Fênix).

- Level-up com 12 melhorias; cartas mostram valor atual → próximo. Impulso dá +20% de velocidade por acúmulo.

- Modo Dev (botão ou F2): mapa, skin/arma, chefe específico, sliders ao vivo de HP/dano/velocidade do chefe e do jogador, spawn e onda; invulnerabilidade, chefe-only e reset. Partidas dev não mexem em recorde nem créditos.

- Co-op online MVP até 4 jogadores: host cria sala, outros veem salas abertas e entram; host autoritativo simula e publica snapshots em `/out`, clientes enviam entrada em `/in`. Predição local de movimento/mira/dash, suavização/extrapolação com `eid` estável e snapshot compacto arredondado. Cadência de 20 Hz; fallback EMQX reduz para 10 Hz. HiveMQ primário, EMQX fallback, `?broker=wss://...` para broker próprio; singleplayer segue offline. Jogadores compartilham XP/melhorias; vida do chefe escala 1x/2x/3x/4x; partida termina em derrota do host; co-op não gera créditos/recorde.

- Dash, pausa, recorde e carteira em `localStorage`; 5 skins com armas próprias e 5 mapas; loja com vitrines animadas.

- Desktop + toque (joystick virtual, DASH, mira automática); `window.__NP` para testes; docs vivas: `AGENTS.md` e este arquivo (`README.md` removido).

## Última validação

- **Data:** 2026-12-31.

- **Co-op real (2 navegadores headless via CDP):** HiveMQ primário entregou 20 snapshots e 20 inputs/s; movimento predito respondeu na hora, dash previsto e confirmado no host, chefe 2p com HP 922,5, fim sincronizado para `over` sem créditos e retorno ao menu; 0 erros. Fallback EMQX em 10 Hz entregou 10 snapshots e 10 inputs/s com o mesmo fluxo validado.

- **Sondagem de brokers:** EMQX público entregou QoS 0 a 5–10 Hz e descartou acima de ~10 msg/s por cliente; HiveMQ entregou 100% entre 5 e 25 Hz.

- **Co-op headless:** HP do chefe 1x–4x, singleplayer inalterado, snapshot compacto/arredondado com `eid` estável, predição/suavização, dash, `over` sem créditos e cena cheia (46 inimigos) sem erro; screenshots de host e cliente revisados.

- **NÃO testado:** estresse longo (5 armas × 3.600 quadros) — pulado a pedido do usuário.

## Pendências e limitações conhecidas

- Co-op depende de broker público; HiveMQ é primário e EMQX fallback limitado a ~10 msg/s. Broker próprio pode ser usado via `?broker=wss://...`. Sem reconexão automática completa nem voz. Host morto encerra a partida; aliado morto vira espectador.

- Snapshots/inputs usam QoS 0; perdas são mitigadas por predição/suavização e reenvio de `start`, dash e `over`.

- Estresse longo não executado; rodar somente com pedido explícito e orçamento virtual baixo.

- Sem suíte de testes versionada: recriar as checagens conforme a receita do `AGENTS.md`.

- `README.md` removido a pedido do usuário; não recriá-lo sem pedido explícito.

## Histórico recente

- 2026-12-31 — Melhora co-op online: predição local, suavização, snapshot compacto, tópicos `/in`/`/out` e HiveMQ primário.

- 2026-12-31 — Adiciona co-op online MVP até 4 jogadores com salas e chefe escalado por jogadores.

- 2026-12-31 — Corrige chefe invisível no modo dev: `introT` decresce em `updateEnemies` (`5039239`).
