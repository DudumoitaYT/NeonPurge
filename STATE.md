# STATE.md — NEON PURGE

## Cabeçalho

- **Última atualização:** 2026-12-30

- **Status:** estável, jogável e validado; sem pendências de jogo.

- **Último commit relevante:** `5d0fa99` — chefes com cinemática/barra no topo, chefes a cada 4 ondas e Circuito refeito.

- **Próximo passo:** nenhum.

## Escopo existente

- Arcade de sobrevivência em arena (Canvas 2D + WebAudio sintetizado, 5 fundos procedurais, partículas e tremor de tela), ondas de 20 s que escalam; chefes a cada 4 ondas (`BOSS_EVERY`).

- Entrada de chefe com cinemática: purga inimigos/projéteis/perigos, portal, título gigante e nome + barra grandes no topo; jogador invulnerável durante a cena.

- Chefes reformulados, mais duros e frenéticos: mais golpes por ciclo, telegraphs mais curtos, movimento/projéteis mais rápidos e fúria agressiva; Devorador (mordida em investida, espiral), Sentinela (feixes giratórios, lâminas orbitais, satélites), Colosso (campo de atração, investida com "EXPOSTO!", singularidades), Fênix (penas teleguiadas, chuva de meteoros, lacaios).

- Mapa Circuito refeito: placa-mãe azul-marinho profunda com trilhas finas e pulsos discretos, sem competir com XP verde nem projéteis.

- Level-up com 12 melhorias, dash, pausa, recorde e carteira em `localStorage` (1 ponto = 1 crédito); 5 skins com armas próprias e 5 mapas; loja com vitrines animadas em que comprar já equipa.

- Desktop + toque (joystick virtual, botão DASH, mira automática); `window.__NP` para testes; docs vivas: `AGENTS.md` e este arquivo (`README.md` removido).

## Última validação

- **Data:** 2026-12-30 (antes do commit desta mudança).

- **Funcional:** 25/25 checks, 0 erros — cadência frenética dos 4 chefes (mordidas, espirais, feixes, investidas, "EXPOSTO!", singularidades, penas teleguiadas, meteoros, lacaios), fúria mais intensa, pico de projéteis, morte limpando a arena, cinemática, loja, level-up, dash e pausa.

- **Regressão:** loja/carteira (comprar já equipa), Circuito no jogo, cinemática de chefe na onda 4, `finishBossCine`, sem NaN durante 12 s por chefe (normal e fúria).

- **Revisão visual:** screenshots dos 4 chefes em luta e da fúria do Devorador e do Colosso; padrões legíveis e barra de chefe sem sobreposição.

- **NÃO testado:** estresse longo (5 armas × 3.600 quadros) — pulado a pedido do usuário; só rodar com pedido explícito.

## Pendências e limitações conhecidas

- Estresse longo não executado após as últimas mudanças; rodar somente com pedido explícito e orçamento virtual baixo.

- Sem suíte de testes versionada: recriar as checagens conforme a receita do `AGENTS.md` ao alterar o jogo.

- `README.md` removido a pedido do usuário; não recriá-lo sem pedido explícito.

## Histórico recente

- 2026-12-30 — Chefes mais frenéticos: ataques mais frequentes, telegraphs curtos, mais lacaios/projéteis e fúria agressiva.

- 2026-12-30 — Chefes a cada 4 ondas com cinemática, barra grande no topo, kits reformulados e Circuito azul-marinho (`5d0fa99`).

- 2026-12-30 — Jogo completo com loja, armas por nave, 4 chefes e variações de inimigos (`cb416da`).
