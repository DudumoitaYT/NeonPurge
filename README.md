# NEON PURGE

Arcade de sobrevivência em arena, em página única (`index.html`), sem dependências e sem build.
Abra o arquivo em qualquer navegador moderno (Chrome, Edge, Firefox, Safari) e jogue — no PC ou no celular.

## Como jogar

- **Mover:** `W A S D` ou setas (no celular: arraste o dedo na tela).
- **Mirar:** mouse — o tiro é automático (no celular: mira sozinho no inimigo mais próximo).
- **Dash:** `Espaço` ou `Shift` (no celular: botão **DASH**). Atravessa inimigos, causa dano e dá invulnerabilidade breve.
- **Pausar:** `P` ou `Esc`.
- **Escolher melhoria:** clique no cartão ou pressione `1` `2` `3`.
- **Loja:** botão **Loja** no menu inicial ou na tela de game over (`Esc` ou **Voltar** fecha a loja).
- **Som:** `M` liga/desliga.

## Objetivo

Sobreviva o máximo que puder. Cada onda dura 20 segundos e fica mais difícil; a cada 5 ondas surge um **chefe** diferente
(4 chefes em rotação, cada um com barra de vida própria, nome, visual e mecânica única — veja [Chefes](#chefes)).
A cada ciclo completo de 5 ondas os chefes voltam mais fortes.

Inimigos derrotados soltam **orbes de energia** (XP), desenhados como **losangos verde-menta pulsantes com um anel de luz**.
Eles são inconfundíveis com os projéteis inimigos, que são **esferas com anel de perigo** em cores hostis (laranja, azul, rosa, dourado).
Ao subir de nível, o jogo pausa e oferece **3 melhorias** entre 12 tipos:

| Melhoria | Efeito |
| --- | --- |
| Dano +30% | Projéteis mais fortes |
| Cadência +20% | Atira mais rápido |
| Tiro Múltiplo +1 | Um projétil extra em leque |
| Perfuração +1 | Projéteis atravessam mais inimigos |
| Impulso +10% | Movimento mais rápido |
| Blindagem +25 | Mais vida máxima e cura |
| Ímã +60% | Coleta orbes de mais longe e +10% XP |
| Dash Veloz | Menos recarga no dash e cura |
| Crítico +12% | Chance de dano crítico (x2) |
| Regeneração | Recupera vida por segundo |
| Nova de Energia | Inimigos explodem em área ao morrer |
| Projétil Pesado | Projéteis maiores e mais velozes |

O recorde fica salvo no navegador (`localStorage`).

## Loja: créditos, mapas e skins

Ao terminar uma partida, **cada ponto vira 1 crédito** na sua carteira (o game over mostra o total ganho: `VOCÊ GANHOU +X CRÉDITOS`).
Os créditos ficam guardados no navegador e são usados para comprar e equipar **5 mapas** e **5 skins**. O primeiro item de cada
categoria já vem equipado; os outros quatro são desbloqueados com créditos. Comprar já equipa o item na hora, e clicar em um item
já comprado apenas o equipa. Tudo (créditos, itens comprados e itens equipados) é salvo em `localStorage`.

| Mapas | Preço | Visual da arena |
| --- | --- | --- |
| Grade Neon | Grátis | A arena original: grade ciano sobre o vazio roxo |
| Pôr do Sol | 800 | Horizonte retrô com sol em fatias, céu estrelado e grade magenta em perspectiva |
| Circuito | 1.400 | Trilhas de placa-mãe com pulsos de dados percorrendo o caminho |
| Órbita | 2.200 | Estação espacial com anéis girando e planetas entre estrelas |
| Abismo | 3.200 | Fendas incandescentes pulsando e brasas subindo no escuro |

| Skins | Preço | Nave | Arma própria |
| --- | --- | --- | --- |
| Ciano | Grátis | O caça original, ponta afiada | **Pulso Ciano** — leque equilibrado de pulsos rápidos |
| Âmbar | 600 | Interceptador de asas duplas com fuselagem dourada | **Metralhadora Gêmea** — dois canos paralelos, cadência altíssima |
| Violeta | 1.100 | Cristal facetado com dois satélites em órbita | **Prisma Perfurante** — cristais lentos que atravessam +1 inimigo |
| Esmeralda | 1.800 | Casco curvo de bioengenharia com escudos verdes | **Arco Voltaico** — descargas que saltam para inimigos próximos |
| Solar | 2.600 | Coroa de oito raios girando em volta de um núcleo estelar | **Fogo Solar** — sóis explosivos que causam dano em área |

A skin escolhida muda a nave, a **arma** (projéteis, cadência, som e mecânica de tiro), o rastro do dash, a explosão final e o anel de recarga;
o mapa escolhido muda o fundo da arena (e também aparece desfocado atrás da loja). A loja tem vitrines animadas: as naves flutuam,
os mapas se movem e cada cartão de skin mostra o nome da arma. Durante a partida, o nome da arma aparece no HUD, abaixo da barra de XP.

## Armas das naves

Cada skin tem um estilo de tiro próprio. Todas as armas continuam crescendo com as melhorias (Dano, Cadência, Tiro Múltiplo, Perfuração,
Crítico, Projétil Pesado etc.) e desenham projéteis com formato e cor próprios:

| Arma | Skin | Como funciona |
| --- | --- | --- |
| **Pulso Ciano** | Ciano | Um pulso em leque por disparo, equilibrado (a arma original). Projétil em traço ciano. |
| **Metralhadora Gêmea** | Âmbar | Dois dardos paralelos por disparo (um em cada asa), com 56% do dano cada e 8% mais velocidade; com Tiro Múltiplo cada cano abre em leque. Projétil em dardo dourado. |
| **Prisma Perfurante** | Violeta | Cristais maiores, 28% mais fortes, 14% mais lentos e que atravessam +1 inimigo (além da Perfuração). Projétil em losango violeta. |
| **Arco Voltaico** | Esmeralda | Descargas rápidas que, ao acertar, saltam para até 2 inimigos próximos (55% e 45% do dano). Projétil em raio zigue-zague; os saltos aparecem como arcos elétricos. |
| **Fogo Solar** | Solar | Sóis flamejantes 12% mais fortes e 8% mais lentos que explodem ao acertar, causando 50% do dano em área (raio ~62px) nos inimigos ao redor. Projétil em sol de 8 pontas. |

## Chefes

A cada 5 ondas surge um chefe, em rotação. Todos têm barra de vida própria (no topo do chefe e na parte de baixo da tela), nome,
silhueta e cor próprios, e entram em **FÚRIA** (anúncio, onda de choque e ataques mais rápidos/letais) quando ficam com menos de 40% de vida.
Depois de cada ciclo de 5 ondas eles voltam mais fortes.

| Chefe | Ondas | Visual | Mecânica única |
| --- | --- | --- | --- |
| **Devorador Neon** | 5, 25, 45… | Octógono rosa com anéis concêntricos | Dispara **anéis de projéteis** que ficam mais densos com a onda e **rajadas triplas miradas**. Na fúria fica mais rápido e acelera os dois ataques. |
| **Sentinela Prisma** | 10, 30, 50… | Prisma triangular azul com 3 lâminas girando | Mantém distância orbitando e dispara **2 feixes laser giratórios** (3 na fúria). Os feixes são telegrafados por linhas tracejadas antes de queimar; enquanto atira, também solta um anel lento de projéteis azuis. |
| **Colosso Gravitacional** | 15, 35, 55… | Hexágono violeta gigante com anéis gravitacionais | Gera um **campo gravitacional** (raio 470px) que puxa o jogador para perto, e faz **investidas** telegrafadas que ricocheteiam nas paredes (2 seguidas na fúria) antes de ficar exausto. Também dispara anéis largos de projéteis. |
| **Fênix Solar** | 20, 40, 60… | Coroa de chamas douradas ao redor de um núcleo | **Invoca lacaios** (velozes e tecelões; estouradores na fúria), **marca meteoros** no chão na posição do jogador (círculos tracejados que enchem e explodem após ~1s) e dispara **leques de fogo** (5 projéteis; 7 na fúria). Ao ser destruída, os meteoros pendentes somem. |

## Inimigos

- **Triângulo vermelho:** perseguidor básico.
- **Pontinha laranja:** veloz e imprevisível, faz ziguezague.
- **Losango amarelo:** mantém distância e atira projéteis laranja com anel de perigo.
- **Hexágono roxo (tanque):** lento e resistente.
- **Variações (surgem a partir da onda 5, misturadas aos inimigos comuns):**
  - **Pentágono rosa com corte (Divisor, onda 5+):** avança oscilando e, ao morrer, **se parte em dois filhotes** (mini triângulos rosas rápidos).
  - **Hexágono laranja com pavio (Estourador, onda 6+):** persegue o jogador, acelera quando fica ferido e, ao encostar, **acende um pavio de meio segundo e explode**; também explode ao ser abatido. A explosão (raio ~88px) fere quem estiver perto — vale para os dois casos.
  - **Dardo curvo ciano-esverdeado (Tecelão, onda 7+):** **orbita o jogador** a ~230px em alta velocidade, difícil de acertar, e dispara **fios de energia** enquanto circula.
  - **Círculo verde com cruz (Curandeiro, onda 8+):** fica atrás e **cura aliados feridos** num raio de 250px (pulso a cada ~2,5–3,3s, até 12% da vida máxima por aliado, com arcos elétricos verdes). No máximo poucos curandeiros ficam vivos ao mesmo tempo.
- **Chefes:** veja a seção [Chefes](#chefes).

## Detalhes técnicos

- Um único arquivo: HTML + CSS + JavaScript puro, renderizado em `<canvas>` 2D.
- Efeitos sonoros sintetizados em tempo real com WebAudio (nenhum arquivo de áudio).
- Visual neon com partículas aditivas, ondas de choque, tremor de tela e 5 fundos procedurais animados (desenhados em `<canvas>`, sem imagens).
- Loja em HTML/CSS com vitrines em miniatura animadas e persistência em `localStorage` (`neonpurge_credits`, `neonpurge_owned`, `neonpurge_map`, `neonpurge_skin`, `neonpurge_best`).
- Suporte a toque (joystick virtual no ponto do dedo + botão de dash) e layout responsivo para celular.
- As fontes Orbitron/Rajdhani vêm do Google Fonts; sem internet, o jogo usa fontes do sistema e continua funcionando.
- O objeto `window.__NP` expõe funções internas apenas para testes automatizados; não interfere na jogabilidade.
