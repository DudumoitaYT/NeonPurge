# STATE.md — NEON PURGE

## Cabeçalho

- **Última atualização:** 2026-12-30

- **Status:** estável, jogável e validado; sem pendências de jogo.

- **Último commit relevante:** `5d0fa99` — chefes com cinemática/barra no topo, chefes a cada 4 ondas e Circuito refeito.

- **Próximo passo:** nenhum.

## Escopo existente

- Arcade de sobrevivência em arena (Canvas 2D + WebAudio sintetizado, 5 fundos procedurais, partículas e tremor de tela), ondas de 20 s que escalam; chefes a cada 4 ondas (`BOSS_EVERY`).

- Entrada de chefe com cinemática: purga inimigos/projéteis/perigos, portal, título gigante e nome + barra grandes no topo; jogador invulnerável durante a cena. A luta é só do chefe: spawner comum parado e relógio da onda congelado até a morte dele (aí a onda retoma).

- Chefes reformulados, mais duros e frenéticos: mais golpes por ciclo, telegraphs mais curtos, movimento/projéteis mais rápidos e fúria agressiva; Devorador (mordida em investida, espiral), Sentinela (feixes giratórios, lâminas orbitais, satélites), Colosso (campo de atração, investida com "EXPOSTO!", singularidades), Fênix (penas teleguiadas, chuva de meteoros, lacaios).

- Mapa Circuito refeito: placa-mãe azul-marinho profunda com trilhas finas e pulsos discretos, sem competir com XP verde nem projéteis.

- Level-up com 12 melhorias, dash, pausa, recorde e carteira em `localStorage` (1 ponto = 1 crédito); 5 skins com armas próprias e 5 mapas; loja com vitrines animadas em que comprar já equipa.

- Desktop + toque (joystick virtual, botão DASH, mira automática); `window.__NP` para testes; docs vivas: `AGENTS.md` e este arquivo (`README.md` removido).

## Última validação

- **Data:** 2026-12-30 (antes do commit desta mudança).

- **Funcional:** 19/19 checks, 0 erros — arena exclusiva do chefe (purga na entrada; 15 s de luta sem nenhum inimigo comum: Colosso sozinho, Fênix/Devorador/Sentinela só com os próprios lacaios), spawner e relógio congelados e retomando na morte, próxima onda após o chefe.

- **Regressão:** 25/25 checks da rodada anterior (cadência frenética dos 4 chefes, fúria, morte limpando a arena, cinemática, loja, level-up, dash, pausa).

- **Revisão visual:** screenshots dos 4 chefes em luta e da fúria do Devorador e do Colosso; padrões legíveis e barra de chefe sem sobreposição.

- **NÃO testado:** estresse longo (5 armas × 3.600 quadros) — pulado a pedido do usuário; só rodar com pedido explícito.

## Pendências e limitações conhecidas

- Estresse longo não executado após as últimas mudanças; rodar somente com pedido explícito e orçamento virtual baixo.

- Sem suíte de testes versionada: recriar as checagens conforme a receita do `AGENTS.md` ao alterar o jogo.

- `README.md` removido a pedido do usuário; não recriá-lo sem pedido explícito.

## Histórico recente

- 2026-12-30 — Boss fight vira arena exclusiva do chefe: spawner comum parado e relógio da onda congelado até a morte dele.

- 2026-12-30 — Chefes mais frenéticos: ataques mais frequentes, telegraphs curtos, fúria agressiva (`1d93daf`).

- 2026-12-30 — Chefes a cada 4 ondas com cinemática, barra no topo, kits reformulados e Circuito azul-marinho (`5d0fa99`).
