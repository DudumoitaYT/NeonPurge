# STATE.md — Estado atual do NEON PURGE

> Documento vivo. Atualize **sempre** que o jogo, a documentação ou a infraestrutura mudar
> (regras em [`AGENTS.md`](AGENTS.md)).
>
> **Última atualização:** 2026-12-30

## Resumo

- **Status:** estável, jogável e validado (testes funcionais e de regressão passando, 0 erros).
- **Versão do jogo:** sem versionamento semântico; o histórico fica no `git log`.
- **Último commit de jogo:** `cb416da` — “NEON PURGE: jogo completo com loja, armas por nave, chefes e
  variacoes de inimigos” (commit inicial, já enviado ao GitHub).
- **Repositório:** https://github.com/DudumoitaYT/NeonPurge — branch `main`, pública, offline/estática
  (basta abrir `index.html`).
- **Próximo passo obrigatório:** nenhum. Não há pendências conhecidas de jogo.

## Arquivos

| Arquivo | Tamanho | Observação |
| --- | --- | --- |
| `index.html` | 143.830 bytes (3.078 linhas) | Jogo completo, autocontido. SHA-256 (início): `EB09BEE7041E686A` |
| `README.md` | 9.301 bytes (117 linhas) | Documentação para jogadores |
| `STATE.md` | este arquivo (134 linhas) | Estado vivo do projeto |
| `AGENTS.md` | 12.079 bytes (168 linhas) | Guia operacional: regras, mapa do código, receita de teste e fluxo de git |

## Funcionalidades implementadas

**Jogo (arcade de sobrevivência em arena, Canvas 2D):**

- Loop com ondas de 20 s que ficam mais difíceis; chefes a cada 5 ondas (em rotação, mais fortes a cada ciclo).
- Controles: `WASD`/setas + mouse (tiro automático), dash (`Espaço`/`Shift`), pausa (`P`/`Esc`), som (`M`);
  no celular: arrastar o dedo, botão DASH, mira automática.
- Level-up pausa o jogo e oferece 3 de 12 melhorias (Dano +30%, Cadência +20%, Tiro Múltiplo +1,
  Perfuração +1, Impulso +10%, Blindagem +25, Ímã +60%, Dash Veloz, Crítico +12%, Regeneração,
  Nova de Energia, Projétil Pesado). Escolha por clique ou teclas `1` `2` `3`.
- Efeitos: partículas aditivas, ondas de choque, tremor de tela, arcos elétricos, meteoros telegrafados
  e 5 fundos procedurais animados. Áudio 100% sintetizado em WebAudio (sem arquivos).
- Vitória não existe: a partida termina em game over; **cada ponto vira 1 crédito** na carteira.

**Loja persistente (`localStorage`):**

- 5 mapas: `grid` Grade Neon (grátis), `sunset` Pôr do Sol (800), `circuit` Circuito (1.400),
  `orbital` Órbita (2.200), `abyss` Abismo (3.200).
- 5 skins com arma própria: `cyan` Ciano (grátis), `amber` Âmbar (600), `violet` Violeta (1.100),
  `emerald` Esmeralda (1.800), `solar` Solar (2.600).
- Comprar já equipa; clicar em item comprado apenas equipa. A loja tem vitrines animadas e mostra o nome
  da arma no cartão da skin.
- Chaves: `neonpurge_credits`, `neonpurge_owned`, `neonpurge_map`, `neonpurge_skin`, `neonpurge_best`.

**Armas por nave** (`WEAPONS`, `firePlayer`):

| Skin | Arma | Mecânica |
| --- | --- | --- |
| Ciano | Pulso Ciano | Leque original equilibrado; projétil em traço ciano. |
| Âmbar | Metralhadora Gêmea | 2 dardos paralelos (±12 px), 0,56× de dano cada, 1,08× de velocidade; multishot abre em leque por cano. |
| Violeta | Prisma Perfurante | 1,28× de dano, 0,86× de velocidade, +1 de perfuração, raio 1,3×; losango violeta com halo. |
| Esmeralda | Arco Voltaico | 0,9× de dano, 1,16× de velocidade; salta para até 2 inimigos (55% e 45%, `chainLightning`, arcos em `G.arcs`); projétil em raio. |
| Solar | Fogo Solar | 1,12× de dano, 0,92× de velocidade; explosão em área (raio `62 + bulletR*4.5`, 50% do dano via `splashDamage`); projétil em sol de 8 pontas. |

**Chefes** (`BOSSES`, `bossForWave(w) = max(0, floor(w/5) - 1) % 4`; HP base `760 * hpMul * (1 + 0.8*(wave/5 - 1))`; fúria com <40% de vida):

| Índice | Chefe | Ondas | Mecânica |
| --- | --- | --- | --- |
| 0 | Devorador Neon | 5, 25, 45… | Anel de projéteis rosa + rajada tripla laranja; na fúria acelera. |
| 1 | Sentinela Prisma | 10, 30, 50… | Mantém distância orbitando; 2 feixes laser giratórios telegrafados (`beamPhase` idle/charge/fire; 3 na fúria) + anel lento azul. |
| 2 | Colosso Gravitacional | 15, 35, 55… | Campo gravitacional (raio 470 px) puxa o jogador + investidas telegrafadas (860 px/s, ricochete nas paredes, 2 na fúria) + anel violeta. |
| 3 | Fênix Solar | 20, 40, 60… | Invoca lacaios (`darter`/`grunt`/`weaver`; +`bomber` na fúria), meteoros telegrafados em `G.hazards` (~1 s), leque de fogo (5; 7 na fúria). Meteoros somem ao morrer. |

**Inimigos** (`ENEMY_TYPES`):

- Base: triângulo vermelho (perseguidor), pontinha laranja (ziguezague), losango amarelo (atirador;
  tiro laranja `#ff8a3d`) e hexágono roxo (tanque).
- Variações: `splitter` (onda 5+, ao morrer gera 2 `mini`), `bomber` (onda 6+, pavio de 0,5 s ao encostar
  e explosão em raio 88 com 16× `dmgScale`; também explode ao morrer), `weaver` (onda 7+, orbita a
  ~230 px com raio `230 + sin*32`, velocidade angular 1,2, atira fios `#3dffd0` a cada ~2,3–3,1 s),
  `healer` (onda 8+, cura aliados em 250 px, 12% da vida máxima, até 5 por pulso, limite de
  `2 + floor(w/9)` vivos), `mini` (filhote do divisor, isento de nova).

**Visual e HUD:**

- XP = losangos verde-menta (`#42ff70`) pulsantes com anel de luz, balanço suave de ±23° (nunca viram
  “quadrado”); coleta com burst `#5cff80`. Projéteis inimigos = esferas com anel de perigo
  (laranja/azul/rosa/dourado). Distinção validada por análise de pixels nos testes.
- HUD: vida, XP/nível, onda, tempo, pontos, créditos e **nome da arma** (`ARMA · <NOME>`); barra e nome
  do chefe (topo e rodapé) conforme o `bossIdx`; banners de onda, chefe e fúria.

**Testes:** `window.__NP` expõe estado e funções internas (jogo, loja e chefes) sem interferir na jogabilidade.

## Qualidade e testes

Última execução (sessão que gerou o commit `cb416da`; scripts temporários já apagados):

- **Funcional: 58/58 checks**, 0 erros — armas, variações de inimigos, mecânicas dos 4 chefes
  (fúria, ricochete, meteoros, lacaios), rotação por onda, distinção visual XP × projétil por pixels
  e checagem de estresse de 4.800 quadros (5 armas × 4 chefes).
- **Regressão: 53/53 checks**, 0 erros — 43 na primeira carga + 10 na segunda carga com persistência
  entre recargas (loja, compras/equipar, Esc/botões, level-up por clique e tecla, pausa, dash, morte,
  créditos, recorde e 25 combinações mapa × skin em 1.000 quadros).
- **Screenshots revisados visualmente:** menu, loja desktop/celular, XP × balas, 5 armas, variações de
  inimigos e 4 chefes.
- **Não testado:** teste de estresse longo (5 armas × 3.600 quadros, passando da onda 40) foi
  **pulado a pedido do usuário** (“pule essa parte”). Se for retomado, usar orçamento virtual pequeno
  (ver `AGENTS.md`).
- **Testes versionados:** não há suíte de testes no repositório; a receita para recriá-los está em
  `AGENTS.md`. Ao voltar a mexer no jogo, reexecute as checagens relevantes.

## Git e infraestrutura

- **Remoto:** `origin` → `https://github.com/DudumoitaYT/NeonPurge.git` (público, branch padrão `main`, já com o commit `cb416da`).
- **Local:** `C:\Users\eduar\Documents\Projeto Padrão`; `main` rastreia `origin/main`.
- **Git:** MinGit 2.56.1 portátil em `%LOCALAPPDATA%\Programs\Git` (adicionado ao PATH do usuário em 2026-12-30;
  não havia Git nem winget na máquina).
- **Identidade (local do repo):** `DudumoitaYT <125833894+DudumoitaYT@users.noreply.github.com>`.
- **Autenticação:** Git Credential Manager (OAuth pelo navegador; credencial salva em 2026-12-30).
- **Remote sem conflitos:** o repositório remoto estava vazio antes do primeiro push.

## Pendências e limitações conhecidas

- Teste de estresse longo não executado após as últimas mudanças (pulado pelo usuário; ver acima).
- O jogo não tem suíte de testes automatizada versionada (os testes foram descartáveis, por instrução do fluxo).
- Sem outras pendências ou bugs conhecidos.

## Histórico

- **2026-12-30** — Criados `STATE.md` e `AGENTS.md`; definido que toda atualização do jogo atualiza a
  documentação e é commitada e enviada ao GitHub. Primeiro push já havia sido feito (`cb416da`).
- **2026-12-30** — Projeto conectado ao GitHub (`origin` = DudumoitaYT/NeonPurge, branch `main`); Git portátil
  instalado; commit inicial `cb416da` com `index.html` e `README.md`.
- **2026-12-30** — Melhorias de gameplay: 5 armas (uma por skin), 4 chefes em rotação com mecânicas únicas,
  variações de inimigos (Divisor, Estourador, Tecelão, Curandeiro), XP em losango verde-menta distinto
  das balas inimigas; `README.md` atualizado; validação 58/58 funcional + 53/53 regressão.
- **Versão base** — Arcade de sobrevivência com loja persistente (5 mapas, 5 skins), 12 melhorias, chefe
  único (Devorador Neon), áudio WebAudio e suporte a toque.
