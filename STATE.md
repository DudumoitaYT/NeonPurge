# STATE.md — NEON PURGE

## Cabeçalho

- **Última atualização:** 2026-12-30

- **Status:** estável, jogável e validado; sem pendências de jogo.

- **Último commit relevante:** `cb416da` — jogo completo (loja, armas por nave, 4 chefes, variações de inimigos).

- **Próximo passo:** nenhum.

## Escopo existente

- Arcade de sobrevivência em arena (Canvas 2D + WebAudio sintetizado, 5 fundos procedurais, partículas e tremor de tela), ondas de 20 s que escalam, chefes a cada 5 ondas em rotação com fase de fúria.

- Level-up com 12 melhorias (clique ou teclas 1/2/3), dash, pausa, recorde e carteira persistente em `localStorage` (1 ponto = 1 crédito).

- 5 skins, cada uma com arma própria (projétil, som e mecânica de tiro), e 5 mapas; loja com vitrines animadas em que comprar já equipa.

- Inimigos base + 4 variações (ondas 5–8) + filhotes do divisor; XP em losangos verde-menta distintos das balas inimigas (esferas com anel de perigo); HUD com nome da arma e barra/nome do chefe.

- Desktop + toque (joystick virtual, botão DASH, mira automática); `window.__NP` para testes; docs vivas: `AGENTS.md` e este arquivo (`README.md` removido).

## Última validação

- **Data:** sessão que gerou o commit `cb416da` (scripts temporários de teste já apagados).

- **Funcional:** 58/58 checks, 0 erros — armas, variações de inimigos, mecânicas dos 4 chefes (fúria, ricochete, meteoros, lacaios), rotação por onda, distinção visual XP × projétil por pixels e estresse curto de 4.800 quadros (5 armas × 4 chefes).

- **Regressão:** 53/53 checks, 0 erros — 43 na 1ª carga + 10 na 2ª com persistência entre recargas (loja, compras/equipar, Esc/botões, level-up por clique e tecla, pausa, dash, morte, créditos, recorde e 25 combinações mapa × skin).

- **Revisão visual:** screenshots de menu, loja desktop/celular, XP × balas, 5 armas, variações de inimigos e 4 chefes, aprovados após polimentos.

- **NÃO testado:** estresse longo (5 armas × 3.600 quadros, passando da onda 40) — pulado a pedido do usuário. Após a remoção do `README.md` (só documentação) nenhum teste foi reexecutado.

## Pendências e limitações conhecidas

- Estresse longo não executado após as últimas mudanças; rodar somente com pedido explícito e orçamento virtual baixo.

- Sem suíte de testes versionada: recriar as checagens conforme a receita do `AGENTS.md` ao alterar o jogo.

- `README.md` removido a pedido do usuário; não recriá-lo sem pedido explícito.

## Histórico recente

- 2026-12-30 — `AGENTS.md` e `STATE.md` reescritos de forma enxuta; `README.md` removido.

- 2026-12-30 — Criação de `AGENTS.md` e `STATE.md` (`87711bb`).

- 2026-12-30 — Commit inicial `cb416da`: jogo com loja, armas por nave, 4 chefes e variações de inimigos.
