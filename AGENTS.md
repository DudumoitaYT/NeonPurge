# AGENTS.md — Guia para agentes e colaboradores

Este arquivo orienta qualquer agente de IA (ou pessoa) que for alterar o **NEON PURGE**.
Leia também o [`STATE.md`](STATE.md) (estado atual do projeto, documento vivo) e o [`README.md`](README.md)
(documentação para quem joga).

## Regras de ouro (não quebrar)

1. **Um único arquivo de jogo:** todo o jogo (HTML + CSS + JS) vive em `index.html`, autocontido e offline.
   Não crie build, bundler, `package.json`, frameworks, imagens ou arquivos de áudio externos.
2. **Sem dependências:** JavaScript puro + Canvas 2D + WebAudio. As únicas requisições externas são as fontes
   Orbitron/Rajdhani do Google Fonts, que precisam continuar com fallback para fontes do sistema —
   o jogo tem de funcionar sem internet.
3. **Idioma:** interface, textos, documentação e mensagens de commit em pt-BR. Identificadores e comentários
   de código seguem o estilo existente (inglês/português mesclados, como já está no arquivo).
4. **Desktop + toque:** toda mecânica nova precisa funcionar com teclado/mouse e com toque
   (joystick virtual no ponto do dedo, botão DASH, mira automática).
5. **Loja e persistência:** 1 ponto da partida = 1 crédito. Chaves do `localStorage`:
   `neonpurge_credits`, `neonpurge_owned`, `neonpurge_map`, `neonpurge_skin`, `neonpurge_best`.
   Não renomeie essas chaves sem criar migração.
6. **`window.__NP` é contrato de teste:** ao mudar ou renomear lógica interna, mantenha o gancho
   `window.__NP` coerente e estenda-o se precisar testar algo novo. Ele não pode interferir na jogabilidade.
7. **Documentação sincronizada:** mudança que afeta quem joga atualiza `README.md`; **toda** mudança de
   jogo atualiza `STATE.md` (ver [Como manter o STATE.md](#como-manter-o-statemd)).
8. **Sempre commitar e enviar:** ao terminar qualquer alteração no jogo ou na documentação, faça
   `git add`, `git commit` e `git push` para `origin main` (ver [Fluxo de git](#fluxo-de-git)).
   O usuário autorizou explicitamente commits e push a cada atualização.

## Arquivos do repositório

| Arquivo | Papel |
| --- | --- |
| `index.html` | O jogo completo (HTML + CSS + JS). Único arquivo necessário para jogar. |
| `README.md` | Documentação para jogadores: controles, melhorias, loja, armas, chefes, inimigos. |
| `STATE.md` | Estado vivo do projeto: o que existe, o que foi validado, pendências, histórico. |
| `AGENTS.md` | Este guia. |

Não versione arquivos temporários de teste, screenshots, perfis de navegador nem scripts de teste —
eles ficam fora do repositório (veja [Como testar](#como-testar-receita-comprovada)).

## Como rodar

Basta abrir `index.html` em qualquer navegador moderno (Chrome, Edge, Firefox, Safari), no PC ou no celular.
Não há servidor, instalação nem build. Para testar offline, abra o arquivo diretamente (`file://`).

## Mapa do `index.html`

O arquivo tem CSS no `<head>`, o HTML das telas (menu, loja, HUD, level-up, pausa, game over) no `<body>`
e um único `<script>` com seções marcadas por comentários `//  NOME DA SEÇÃO`. Referências por nome de
símbolo são mais estáveis que números de linha; os principais pontos de entrada:

| Área | Símbolos / seção |
| --- | --- |
| Utilidades e áudio | `hexA`, `rand`, `TAU`, `SFX` (WebAudio sintetizado; `SFX.shoot(style)` muda por arma) |
| Entrada | teclado, mouse/toque, joystick virtual, `pointerdown` no canvas |
| Estado do jogo | `state` (`menu`, `playing`, `levelup`, `paused`, `over`, `dying`, `shop`), `G`, `newGame()` |
| Carteira / loja | `SAVE_KEYS`, `MAPS`, `SKINS`, `WEAPONS`, `ownedItems`, `openShop`, `closeShop`, `buyOrEquip`, `renderShop`, `refreshWallet` |
| Melhorias | `UPGRADES` (12), `ICONS`, `currentChoices`, `chooseUpgrade` |
| Inimigos | `ENEMY_TYPES` (base + `splitter`, `bomber`, `weaver`, `healer`, `mini`), `spawnEnemy(type, x, y, bossIdx)`, `updateEnemies`, `drawEnemies`, `killEnemy` |
| Chefes | `BOSSES` (4), `bossForWave(w)`, `updateBoss`, `paintBoss`, `drawBossExtras`, `G.bossAlive` |
| Armas | `firePlayer`, `weaponById`, `splashDamage`, `chainLightning`, projéteis em `drawBullets` |
| XP e efeitos | `drawOrbs` (losangos verde-menta), `G.arcs` / `drawArcs` (saltos elétricos e cura), `G.hazards` / `updateHazards` / `drawHazards` (meteoros) |
| Update / render | `update(dt)`, `render()`, `drawBullets`, `drawEnemyBullets`, HUD em `drawHUD`, loop principal `loop(now)` |
| Gancho de teste | `window.__NP` no fim do script |

Regras de balanceamento atuais (detalhes em `STATE.md` e `README.md`): chefes a cada 5 ondas em rotação
(`Devorador Neon` → `Sentinela Prisma` → `Colosso Gravitacional` → `Fênix Solar`), variações de inimigo
a partir da onda 5 (`splitter` 5+, `bomber` 6+, `weaver` 7+, `healer` 8+) e armas por skin
(`cyan` Pulso Ciano, `amber` Metralhadora Gêmea, `violet` Prisma Perfurante, `emerald` Arco Voltaico,
`solar` Fogo Solar).

## Como testar (receita comprovada)

Não há Node no ambiente. Os testes foram feitos com **Python 3.11 + Microsoft Edge headless**:

- Python: `C:\Users\eduar\AppData\Local\Programs\Python\Python311\python.exe` (no PATH como `python`).
- Edge: `C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe`.
- Sem PIL/Pillow: para recortar/ampliar screenshots, monte um HTML com a imagem em `data:` base64 e
  capture de novo com o Edge headless.

Receita:

1. Copie `index.html` para uma pasta temporária e injete, antes de `</body>`, um `<script>` com os testes
   (ou um `<script>` que grave o resultado em JSON dentro de um `<pre id="out">`).
2. Rode o Edge headless e leia o DOM:
   `msedge.exe --headless=new --disable-gpu --no-first-run --hide-scrollbars --window-size=1280,800 --user-data-dir=<perfil-tmp> --virtual-time-budget=N --dump-dom file:///.../teste.html`
3. Para screenshots, troque `--dump-dom` por `--screenshot=<arquivo.png>` (o setup do cenário pode ser
   feito por parâmetro na URL ou por script injetado).
4. Parseie `<pre id="out">` (com `html.unescape`) e valide os checks.

Cuidados indispensáveis:

- **`--virtual-time-budget` pequeno (ex.: 15.000–30.000).** Valores altos (ex.: 300.000) fazem o Edge
  “gastar” o orçamento virtual no loop de `requestAnimationFrame` e o teste leva muitos minutos.
- **Teste de estresse longo é caro** (5 armas × 3.600 quadros com render). O usuário já pediu para pular
  essa etapa uma vez; só rode se for realmente necessário e avise que demora.
- O hook `__NP` permite controlar o jogo sem depender do tempo real:
  - `NP.hold(true)` congela o `update` (o `render` continua); `NP.step(dt)` = update + render;
    `NP.tick(dt)` = só update.
  - `NP.startGame()`, `NP.chooseUpgrade(i)`, `NP.spawnEnemy(type, x, y, bossIdx)`, `NP.killEnemy(e)`,
    `NP.gainXp(n)`, `NP.hurtPlayer(n)`, `NP.tryDash()`, `NP.pauseGame()`, `NP.resumeGame()`, `NP.quitToMenu()`.
  - Loja: `NP.setCredits(n)`, `NP.buyOrEquip('maps'|'skins', id)`, `NP.openShop()`, `NP.closeShop()`,
    `NP.setTab('skins')`, getters `credits`, `owned`, `activeMapId`, `activeSkinId`, `shopTab`, `best`.
  - Dados: `NP.G`, `NP.state`, `NP.choices`, `NP.UPGRADES`, `NP.WEAPONS`, `NP.BOSSES`, `NP.ENEMY_TYPES`,
    `NP.bossForWave`, `NP.weaponById`, `NP.firePlayer`, `NP.splashDamage`, `NP.chainLightning`.
- Eventos de ponteiro: `window.dispatchEvent(new PointerEvent('pointermove', { pointerType: 'mouse', clientX, clientY }))`
  e `canvas.dispatchEvent(new PointerEvent('pointerdown', { pointerType: 'mouse', button: 0, clientX, clientY }))`.
- Viewport útil do Edge headless: ~1256×708 numa janela 1280×800.
- Persistência: rode uma primeira carga, depois uma segunda carga reutilizando o mesmo `--user-data-dir`
  para conferir `localStorage` (créditos, itens comprados/equipados, recorde).
- **Caminhos temporários:** use `%LOCALAPPDATA%\Temp\opencode` (no Python, `os.environ["TEMP"]` aponta para
  `C:\Users\eduar\AppData\Local\Temp`, então ajuste o caminho explicitamente). Apague as pastas de teste
  (scripts, HTML, perfis do Edge, screenshots) ao final.
- **PowerShell 5.1:** não aceita heredoc (`<<'EOF'`); para patches grandes use um arquivo `.py` ou a
  ferramenta de edição. `git` escreve progresso em `stderr`, então `git push 2>&1` pode aparecer em
  vermelho como `NativeCommandError` mesmo quando o push deu certo — confira a linha `main -> main` e o
  `git ls-remote origin main`.

Ao mudar lógica do jogo, rode no mínimo: checagens funcionais do que mudou + regressão (menu, loja,
persistência entre duas cargas, level-up por clique e por tecla, pausa/Esc, dash, morte, créditos, recorde)
+ revisão visual dos cenários afetados com screenshots.

## Checklist antes do commit

- [ ] `index.html` continua único, offline e sem dependências novas.
- [ ] Mecânica nova funciona em desktop e toque; textos em pt-BR.
- [ ] `window.__NP` continua coerente (e cobre o que foi adicionado, se aplicável).
- [ ] Testes e screenshots do que mudou foram executados; nenhum erro de console.
- [ ] `README.md` atualizado se a mudança for visível para quem joga.
- [ ] `STATE.md` atualizado (data, o que mudou, testes, pendências, changelog).
- [ ] Arquivos temporários apagados e fora do commit (`git status` limpo além do que será commitado).
- [ ] `git add` + `git commit` + `git push` feitos e conferidos.

## Fluxo de git

- **Git portátil:** `%LOCALAPPDATA%\Programs\Git\cmd\git.exe` (MinGit 2.56.1), adicionado ao PATH do usuário.
  Em terminais abertos antes da instalação, chame pelo caminho completo ou acrescente ao PATH da sessão:
  `$env:Path = "$env:Path;$env:LOCALAPPDATA\Programs\Git\cmd;$env:LOCALAPPDATA\Programs\Git\mingw64\bin"`.
- **Repositório:** `C:\Users\eduar\Documents\Projeto Padrão` — remoto `origin`
  `https://github.com/DudumoitaYT/NeonPurge.git`, branch `main` rastreando `origin/main`.
- **Identidade local do repo:** `DudumoitaYT <125833894+DudumoitaYT@users.noreply.github.com>`
  (configurada só neste repositório; não altere a configuração global sem necessidade).
- **Autenticação:** Git Credential Manager (login OAuth pelo navegador já salvo). Se expirar, o GCM abre
  o navegador e pede para concluir o login.
- **Commits:** mensagens curtas em pt-BR, imperativas e específicas (ex.: “Adiciona chefe Fênix Solar”,
  “Corrige dano em área do Fogo Solar”). Um commit por conjunto coerente de mudanças.
- **Nunca** faça `push --force`, `reset --hard` ou descarte trabalho existente sem confirmação do usuário.
- **Sempre** faça commit e push ao atualizar o jogo (autorização permanente do usuário). Só não faça se o
  push falhar (ex.: sem rede/autenticação): nesse caso relate o ocorrido e deixe o commit local pronto.
- **Conferência pós-push:** `git status -sb` deve mostrar `## main...origin/main` (sem `[ahead ...]`) e
  `git ls-remote origin main` deve bater com `git rev-parse HEAD`.
- No PowerShell, para evitar ruído de `stderr`, rode `git ... 2>&1 | Out-String` ou confira o código de
  saída real pelos comandos de verificação acima.

## Como manter o STATE.md

`STATE.md` é o retrato fiel do projeto **agora**. Atualize-o em toda mudança (jogo, documentação ou infra):

- **Cabeçalho:** data da última atualização.
- **Resumo:** status atual (ex.: estável/validado), último commit de jogo e conteúdo do repositório.
- **Funcionalidades implementadas:** lista do que existe hoje (edite a lista, não empilhe duplicatas).
- **Balanceamento:** preços, ondas das variações, rotação de chefes — só o que for útil consultar rápido.
- **Qualidade e testes:** última execução, resultados (ex.: “58/58 funcional, 53/53 regressão”), data e
  o que não foi testado.
- **Git:** remoto, branch, identidade, autenticação, último push.
- **Pendências e limitações conhecidas:** só o que realmente está em aberto (remova quando resolver).
- **Histórico:** acrescente uma entrada no topo com data e resumo do que mudou; não apague entradas antigas.
- Mantenha-o conciso e verdadeiro: se um teste não foi rodado, diga que não foi; não invente resultados.
