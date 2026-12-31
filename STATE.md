# STATE.md — NEON PURGE

## Cabeçalho

- **Última atualização:** 2026-12-31

- **Status:** estável, jogável e validado; melhorias, modo dev e correção visual de chefes concluídos.

- **Último commit relevante:** correção de chefe invisível (tempo de entrada `introT` agora corre também fora da cinemática).

- **Próximo passo:** implementar co-op online MVP para até 4 jogadores (salas, entrada e chefe com HP × jogadores).

## Escopo existente

- Arcade de sobrevivência em arena (Canvas 2D + WebAudio sintetizado, 5 fundos procedurais, partículas e tremor de tela), ondas de 20 s que escalam; chefes a cada 4 ondas (`BOSS_EVERY`).

- Entrada de chefe com cinemática: purga inimigos/projéteis/perigos, portal, título gigante e nome + barra grandes no topo; jogador invulnerável durante a cena. A luta é só do chefe: spawner comum parado e relógio da onda congelado até a morte dele (aí a onda retoma).

- Chefes reformulados, mais duros e frenéticos, com 4 kits distintos: Devorador, Sentinela, Colosso e Fênix.

- Level-up com 12 melhorias; cartas mostram valor atual → próximo de cada atributo. Impulso agora dá +20% de velocidade por acúmulo.

- Modo Dev (botão na tela inicial ou F2): escolha de mapa, skin/arma, chefe específico e sliders ao vivo de HP/dano/velocidade do chefe, dano/cadência/velocidade do jogador, spawn e onda; invulnerabilidade, chefe-only e reset. Partidas dev não alteram recorde nem créditos.

- Dash, pausa, recorde e carteira em `localStorage` (1 ponto = 1 crédito); 5 skins com armas próprias e 5 mapas; loja com vitrines animadas em que comprar já equipa.

- Desktop + toque (joystick virtual, botão DASH, mira automática); `window.__NP` para testes; docs vivas: `AGENTS.md` e este arquivo (`README.md` removido).

## Última validação

- **Data:** 2026-12-31.

- **Chefes:** screenshot e checagem headless confirmam chefe visível no modo dev após a entrada (`introT` 0,75 → 0 em 1 s, 1 chefe vivo, pixels brilhantes no centro).

- **Funcional:** 36/36 checks do modo dev e 19/19 do level-up passaram antes das mudanças de co-op; 0 erros de console.

- **NÃO testado:** estresse longo (5 armas × 3.600 quadros) — pulado a pedido do usuário; só rodar com pedido explícito.

## Pendências e limitações conhecidas

- Estresse longo não executado após as últimas mudanças; rodar somente com pedido explícito e orçamento virtual baixo.

- Sem suíte de testes versionada: recriar as checagens conforme a receita do `AGENTS.md` ao alterar o jogo.

- `README.md` removido a pedido do usuário; não recriá-lo sem pedido explícito.

## Histórico recente

- 2026-12-31 — Corrige chefe invisível no modo dev: `introT` decresce em `updateEnemies`.

- 2026-12-31 — Adiciona modo dev com mapas, armas, chefes e sliders de balanceamento (`8e2c51a`).

- 2026-12-30 — Cartas de melhoria mostram atual → próximo e Impulso sobe para +20% (`e968077`).
