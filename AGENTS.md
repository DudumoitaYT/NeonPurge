# AGENTS.md — VALE DO ORVALHO

Guia operacional para agentes. Estado atual: `STATE.md`.

## Regras de ouro
- `index.html` é o jogo inteiro (HTML + CSS + JS): simulador de fazenda "Vale do Orvalho", único arquivo, offline, sem build, bundler, `package.json`, imagens ou áudio externos.
- Sem dependências: JS puro + Canvas 2D + WebAudio; fontes só do sistema (Trebuchet MS/Palatino/Georgia com fallback). Não adicionar Google Fonts nem requisições externas.
- `neon-purge.html` é o arcade antigo (NEON PURGE, com modo dev e co-op), preservado como veio da `origin/main` e sem relação com o jogo novo. Docs dele em `LEGADO-NEON-PURGE.md` (legado; não confundir com este guia).
- pt-BR na UI, nos docs e nos commits.
- Desktop + toque: toda mecânica funciona com teclado/mouse e toque (direcional virtual, botões Usar e Interagir contextual).
- `localStorage`: `vale_orvalho_save_v1` (save JSON) e `vale_orvalho_muted` (`1`/`0`); não renomear sem migração (`normalizeState` aceita saves antigos).
- `window.__VALE` (fim do script) é contrato de teste: manter coerente ao mudar/renomear lógica, estender se preciso, nunca interferir na jogabilidade.
- Autorização permanente: ao concluir qualquer mudança de jogo ou docs, fazer `git add`, `git commit` e `git push` em `origin main`.

## Mapa do `index.html` (símbolos-chave)
- Dados: `FIELD`, `SEASONS`, `CROPS`, `CROP_BY_ID`, `FISH`, `FORAGE`, `ITEMS`, `NPCS`, `TASKS`, `TIPS`, `cropSeeds`, `itemName`.
- Áudio: `Sound` (`init`, `unlock`, `sfx`, `toggleMute`, `setMuted`, `setRain`, `onMuteChange`).
- Ícones/retratos: `getIconCanvas`, `getIconURL`, `getPortraitURL`, `px`, `oval`.
- Mundo/cenário: `WORLD`, `buildWorld`, `buildGround`, `isFieldTile`, `tileAt`, `addTree`.
- Render: `renderScene`, `renderInterior`, `renderWorldScene`, `drawSoilAndCrops`, `drawTitleField`, `drawCrop`, `drawCharacter`, `drawFishingUI`, `computeCamera`.
- Núcleo (`game_core.js`): `S` (estado do save), `game` (runtime: `scene` play|interior, `modal`, `fishing`, `cam`, `hold`, `fadeLock`, `dialogue`), `input`; `makeState`, `normalizeState`, `saveGame`, `readSave`, `startNewGame`, `startFromLoaded`, `continueGame`, `updateGame`, `advanceDay(opts)` (retorna resumo e preenche `S.lastWake`), `getInteraction`, `doInteract`, `enterHouse`/`exitHouse`, `fishWaterPoint`, `startFishing`, `updateFishing`/`fishingAction`/`fishingCatch`/`cancelFishing`; `FIELD_OBSTACLES`, `CAN_UPGRADES`, `DAY_START`, `DAY_END`.
- Ações (`game_actions.js`): `useAction` → `useToolOn`/`harvestAt`/`tryForage`/`refillCan`/`tryStartFishing`; loja `getShopItems`/`openShop`/`buyItem`/`sellAll`/`sellOne`/`openSellModal`; dia `openSleepModal`/`confirmSleep`/`passOut`; NPCs `talkToNpc`/`giftToNpc`/`heartsFor`; `pauseGame`/`quitToTitle`.
- UI: `toast`, `beginFade`, `buildHotbar`, `refreshHotbar`, `refreshHudNow`, `refreshAllUI`, `selectSlot`; `renderModal`, `openModal`, `closeModal`, `handleModalClick`; `bindInput`, `clearInput`, `loop`, `init`, `isTouch`.
- HUD e modais são DOM sobre o canvas; `#stage` usa container query e medidas em `em`.

## Contrato `window.__VALE`
- Controle: getters `state` (`S`), `game`, `input`, `frames`; `hold(true)` congela update (render segue); `step(dt)` = update + render; `tick(dt)` = só update.
- Jogo: `newGame(skipIntro)`, `startGame(skipIntro)`, `continueGame`, `teleport(x, y, dir)`, `face(dir)`, `enterHouse`, `exitHouse`, `setInside(v)`, `advanceDay(opts)`, `confirmSleep`, `passOut`, `action`, `interact`, `useAction`, `doInteract`, `targetTile`, `feetTile`, `getInteraction`.
- Dados/loja: `setSlot(i, id, qty)`, `selectSlot(i)`, `addItem`, `countItem`, `removeItem`, `setCredits(n)`, `setEnergy(n)`, `setWater(n)`, `setTime(mins)`, `setWeather(w)`, `setSeason(s)`, `openShop`, `closeShop`, `buy(id)`, `buyItem`, `sellAll`, `sellOne(slot)`, `openSellModal`, `getShopItems`, `talkToNpc`, `giftToNpc(id, slot)`, `heartsFor`.
- Modais: `openModal(name)`, `closeModal()`, getter `modal`, `modalHTML()`, `refreshAllUI()`, `renderModal()`.
- Pesca: `tryStartFishing`, `fishingAction`, `openFishingGameDirect(fishId)`, `finishFishingNow`, `fishWaterPoint`, `cancelFishing`; getter `fishing`.
- Save/teste: `saveGame`, `readSave`, `hasSave`, `deleteSave`; listas `CROPS`, `ITEMS`, `NPCS`, `TASKS`, `FISH`, `FORAGE`, `SEASONS`, `CAN_UPGRADES`, `FIELD_OBSTACLES`, `FIELD`, `WORLD`; `taskProgress`, `nextTask`, `sellableStacks`; `Sound`.
- Jardim de teste: `harvestAt(tx, ty)`, `useToolOn(tx, ty)`, `fieldActionValid()`.

## Ambiente e testes
- Python 3.11: `C:\Users\eduar\AppData\Local\Programs\Python\Python311\python.exe` (no PATH como `python`).
- Edge: `C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe`.
- MinGit: `%LOCALAPPDATA%\Programs\Git\cmd\git.exe` (PATH do usuário; em sessão antiga, usar o caminho completo).
- Sem Node e sem PIL. Temporários em `%LOCALAPPDATA%\Temp\opencode` (no Python, `os.environ["TEMP"]` aponta para `...\Local\Temp`). Apagar tudo ao fim.
- Receita: copiar `index.html` para temp, injetar `<script>` antes de `</body>` com handler `load` + `setTimeout(80)` que roda o teste e grava JSON em `<pre id="out">`; rodar `msedge --headless=new --disable-gpu --no-first-run --hide-scrollbars --window-size=1280,800 --user-data-dir=<perfil-tmp> --virtual-time-budget=N --dump-dom file:///.../teste.html` e ler o JSON (com `html.unescape`).
- Fluxo típico: `V.hold(true); V.newGame(true); ...; V.step(0)`; para fade/DOM assíncrono retornar `Promise` com `setTimeout` (ex.: `confirmSleep`, `passOut`).
- Screenshot: `--screenshot=<png>` (sem `--dump-dom`); recortar/ampliar com HTML + `<img src="data:image/png;base64,...">`. Não sobrescrever `requestAnimationFrame`.
- `--virtual-time-budget` BAIXO (5.000–30.000). Persistência: 2 cargas com o mesmo `--user-data-dir`. Viewport útil ~1256×708 (janela 1280×800; canvas 640×360).
- Teclado em teste: `window.dispatchEvent(new KeyboardEvent('keydown', { code: 'KeyD'|'Space'|'KeyE'|'Escape'|'Digit3', bubbles: true }))`. Toque: `V.setTouch(true)` + `PointerEvent` em `#joystick`/`#btnAction`/`#btnInteract`/`#game`.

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
- `STATE.md` — atualizar somente quando: concluir mudança funcional/visual, corrigir bug, rodar validação/testes, mudar status de pendência ou trocar o próximo passo. Sobrescrever o snapshot; histórico recente com no máx. 3 linhas.
- `AGENTS.md` — atualizar somente quando: mudar arquitetura, contrato `window.__VALE`, chaves do `localStorage`, receita/ambiente de teste ou fluxo de git.
- `README.md` — atualizar somente quando a mudança for visível para quem joga; hoje não existe (não recriar sem pedido explícito).
- Não atualizar nenhum `.md` em: leitura/análise, perguntas, ajustes temporários revertidos ou mudanças que não alteram comportamento nem estado de validação.
