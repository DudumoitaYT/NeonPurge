# STATE.md — VALE DO ORVALHO

## Cabeçalho

- **Última atualização:** 2027-01-02

- **Status:** estável, jogável e validado; sem pendências conhecidas.

- **Último commit relevante:** este commit — novo jogo "Vale do Orvalho" em `index.html`; NEON PURGE (com modo dev/co-op da `origin/main`) preservado em `neon-purge.html`, docs legados em `LEGADO-NEON-PURGE.md`.

- **Próximo passo:** nenhum.

## Escopo existente

- Simulador de fazenda aconchegante em arquivo único (Canvas 2D 640×360 com pixel art procedural + WebAudio sintetizado): mundo 70×50 com fazenda, vila (Mercado do Bento, casa da Dona Rosa), lago com cais, bosque e praça.

- Horta: enxada prepara canteiros; 12 culturas (3 por estação, 28 dias cada), sementes só crescem na estação certa; regador com água limitada (poço/lago reabastecem); crescimento noturno só se regado; chuva rega tudo; obstáculos (mato, folhas, galhos, pedras) e forragens diárias.

- Ferramentas e itens: enxada, regador (melhorias de cobre e prata no mercado), machado, picareta, foice, vara de pesca e comidas (pão, café, sopa); 10 slots; energia; desmaio às 02:00.

- Pesca em minigame: fisgar no "!" e manter o peixe na faixa verde; 5 espécies com peso, estação e clima.

- Economia: caixote de envio ao lado de casa e mercado (compra, venda e melhorias); 8 tarefas + objetivo final com recompensa em ouro.

- Vida no vale: 3 NPCs com retratos, diálogos por clima/amizade, presente diário e 5 corações.

- Sono na cama com resumo da manhã, virada de estação/ano, save automático (`vale_orvalho_save_v1`) e mudo (`vale_orvalho_muted`).

- UI em DOM (carta, loja, venda, diário, diálogo, sono, resumo, pausa, ajuda); desktop + toque (direcional virtual, Usar, Interagir contextual); contrato `window.__VALE`.

## Última validação

- **Data:** 2027-01-02.

- **Funcional (Edge headless):** 6/6 suítes, 0 erros — fazenda (enxada, plantar, regar, colher, tarefas, dia, venda, loja, melhoria), misc (forragem, NPC/presente, teclado, pausa, diário, casa/cama/saída, pesca completa e sem água), fluxos (novo jogo com confirmação, ajuda, pausa, voltar ao título, continuar, mudo), assíncrono (sono/fade/resumo e desmaio), toque (joystick, Usar, Interagir, pesca por toque/clique), ano (virada de estação/ano e tarefa final).

- **Persistência:** 2 cargas com o mesmo perfil restauram ouro, cultura, água e cena interna.

- **Revisão visual:** screenshots de título, fazenda com plantações, noite na vila, interior, pesca, loja, diário, diálogo, resumo da manhã e toque (retrato e paisagem 844×390).

- **NÃO testado:** áudio real (headless sem saída de som) e desempenho em celular físico.

## Pendências e limitações conhecidas

- Sem suíte de testes versionada: recriar as checagens conforme a receita do `AGENTS.md` ao alterar o jogo.

- Um único save local, sem múltiplos slots ou nuvem.

- `README.md` ausente (não recriar sem pedido explícito).

## Histórico recente

- 2027-01-02 — Lançamento do "Vale do Orvalho" em `index.html`; NEON PURGE (última versão da `origin/main`) movido para `neon-purge.html`.
