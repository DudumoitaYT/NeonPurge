# AGENTS.md — NEON PURGE

Guia operacional para agentes. Estado atual: `STATE.md`.

## Regras de ouro
- `index.html` é o jogo inteiro (HTML + CSS + JS): único arquivo, offline, sem build, bundler, `package.json`, imagens ou áudio externos.
- Sem dependências: JS puro + Canvas 2D + WebAudio. Google Fonts (Orbitron/Rajdhani) é a única requisição externa e precisa manter fallback para fontes do sistema (funcionar sem internet).
- pt-BR na UI, nos docs e nos commits.
- Desktop + toque: toda mecânica funciona com teclado/mouse e com toque (joystick virtual, botão DASH, mira automática).
- `localStorage`: `neonpurge_credits`, `neonpurge_owned`, `neonpurge_map`, `neonpurge_skin`, `neonpurge_best`; não renomear sem migração.
- `window.__NP` (fim do script) é contrato de teste: manter coerente ao mudar/renomear lógica, estender se preciso, nunca interferir na jogabilidade.
- Autorização permanente: ao concluir qualquer mudança de jogo ou docs, fazer `git add`, `git commit` e `git push` em `origin main`.

## Mapa do `index.html` (símbolos-chave)
- Estado/loop: `state` (menu|playing|levelup|paused|over|dying|shop), `G`, `newGame`, `update`, `render`, `loop`.
- Loja/carteira: `SAVE_KEYS`, `MAPS`, `SKINS`, `WEAPONS`, `ownedItems`, `openShop`, `closeShop`, `buyOrEquip`, `renderShop`, `refreshWallet`.
- Melhorias: `UPGRADES`, `currentChoices`, `chooseUpgrade`.
- Inimigos: `ENEMY_TYPES`, `spawnEnemy(type, x, y, bossIdx)`, `updateEnemies`, `drawEnemies`, `killEnemy`.
- Chefes: `BOSSES`, `bossForWave(w)`, `beginBossCine`/`updateBossCine`/`G.cine` (cinemática dentro de `playing`), `updateBoss`, `paintBoss`, `drawBossExtras`, `drawBossCine`, `updateSinguls`/`G.singuls`, `G.bossAlive`.
- Armas: `firePlayer`, `weaponById`, `splashDamage`, `chainLightning`.
- XP/efeitos: `drawOrbs`, `G.arcs`/`drawArcs`, `G.hazards`/`updateHazards`/`drawHazards`.
- HUD/áudio: `drawHUD`, `drawBullets`, `drawEnemyBullets`, `SFX` (`SFX.shoot(style)` por arma).

## Ambiente e testes
- Python 3.11: `C:\Users\eduar\AppData\Local\Programs\Python\Python311\python.exe` (no PATH como `python`).
- Edge: `C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe`.
- MinGit: `%LOCALAPPDATA%\Programs\Git\cmd\git.exe` (PATH do usuário; em sessão antiga, usar o caminho completo ou adicionar `...\Git\cmd` ao PATH).
- Sem Node e sem PIL. Temporários em `%LOCALAPPDATA%\Temp\opencode` (no Python, `os.environ["TEMP"]` aponta para `...\Local\Temp`: ajustar o caminho). Apagar tudo ao fim.
- Receita: copiar `index.html` para temp, injetar `<script>` antes de `</body>`, rodar `msedge --headless=new --disable-gpu --no-first-run --hide-scrollbars --window-size=1280,800 --user-data-dir=<perfil-tmp> --virtual-time-budget=N --dump-dom file:///.../teste.html` e ler o JSON em `<pre id="out">` (com `html.unescape`).
- Screenshot: `--screenshot=<png>`; sem PIL, recortar/ampliar com HTML + `<img src="data:image/png;base64,...">` e novo screenshot. Não sobrescrever `requestAnimationFrame`: usar `hold(true)` + `step(0)` e deixar o loop renderizar (um resize tardio limparia o canvas).
- `--virtual-time-budget` BAIXO (15.000–30.000); alto (ex.: 300.000) queima o orçamento no `requestAnimationFrame` e leva minutos.
- Estresse longo (5 armas × 3.600 quadros) é caro e foi pulado a pedido do usuário: não rodar salvo pedido explícito.
- Persistência: 2 cargas com o mesmo `--user-data-dir`. Viewport útil ~1256×708 (janela 1280×800).
- `__NP` fluxo: `hold(true)` congela update (render segue); `step(dt)` = update + render; `tick(dt)` = só update; `startGame`, `chooseUpgrade(i)`, `spawnEnemy`, `killEnemy`, `gainXp`, `hurtPlayer`, `tryDash`, `pauseGame`, `resumeGame`, `quitToMenu`, `G`, `state`, `choices`.
- `__NP` loja/dados: `setCredits`, `buyOrEquip('maps'|'skins', id)`, `openShop`, `closeShop`, `setTab('skins')`, getters `credits`, `owned`, `activeMapId`, `activeSkinId`, `shopTab`, `best`; `UPGRADES`, `WEAPONS`, `BOSSES`, `ENEMY_TYPES`, `bossForWave`, `weaponById`, `firePlayer`, `splashDamage`, `chainLightning`, `BOSS_EVERY`, `BOSS_CINE_TIME`, `BOSS_HP`, `finishBossCine`.
- Chefe em teste: `spawnEnemy('boss', x, y, idx)`; com `hold(true)`, `tick(dt)` avança cinemática/chefe; `finishBossCine()` pula a cena.
- Ponteiro: `window.dispatchEvent(new PointerEvent('pointermove', { pointerType: 'mouse', clientX, clientY }))`; `canvas.dispatchEvent(new PointerEvent('pointerdown', { pointerType: 'mouse', button: 0, clientX, clientY }))`.

## Pegadinhas do ambiente
- PowerShell 5.1 não aceita heredoc (`<<'EOF'`): usar arquivo `.py`, `python -c` ou a ferramenta de edição.
- `git` escreve em `stderr`: `git push 2>&1` pode aparecer como `NativeCommandError` vermelho mesmo com sucesso; validar pelo resultado.
- Pós-push: `git status -sb` deve mostrar `## main...origin/main` (sem `ahead`) e `git ls-remote origin main` deve bater com `git rev-parse HEAD`.
- Só commitar arquivos previstos; nunca versionar temporários, screenshots ou perfis.

## Git
- Repositório: `C:\Users\eduar\Documents\Projeto Padrão`; `origin` = `https://github.com/DudumoitaYT/NeonPurge.git`; branch `main` rastreando `origin/main`.
- Identidade local do repo: `DudumoitaYT <125833894+DudumoitaYT@users.noreply.github.com>` (não alterar a global).
- Autenticação: Git Credential Manager (OAuth pelo navegador já salvo; se expirar, concluir o login na janela aberta).
- Commits: pt-BR, imperativos, curtos e específicos; um por mudança coerente. Sempre commitar e fazer push ao concluir.
- Nunca usar `--force`, `reset --hard` ou descartar trabalho sem confirmação do usuário.
- Se o push falhar (rede/auth): manter o commit local e relatar.

## Manutenção dos `.md`
- Estilo obrigatório: frases curtas, densidade alta; nunca duplicar balanceamento, bytes, SHA-256 ou o que já está no código/git. Tetos: `AGENTS.md` ≤ ~80 linhas; `STATE.md` ≤ ~60 linhas; passou disso, comprimir ou sobrescrever antes de commitar.
- `STATE.md` — atualizar somente quando: concluir mudança funcional/visual, corrigir bug, rodar validação/testes, mudar status de pendência ou trocar o próximo passo. Sobrescrever o snapshot; histórico recente com no máx. 3 linhas (o resto fica no `git log`).
- `AGENTS.md` — atualizar somente quando: mudar arquitetura, contrato `window.__NP`, chaves do `localStorage`, receita/ambiente de teste ou fluxo de git. Não atualizar em tweaks comuns de gameplay, CSS ou balanceamento.
- `README.md` — atualizar somente quando a mudança for visível para quem joga (controles, mecânicas, loja, armas, chefes, inimigos).
- Não atualizar nenhum `.md` em: leitura/análise, perguntas, ajustes temporários revertidos ou mudanças que não alteram comportamento nem estado de validação.
