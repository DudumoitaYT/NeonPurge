# STATE.md — NEON PURGE

## Cabeçalho

- **Última atualização:** 2026-12-31

- **Status:** estável, jogável e validado; melhorias, modo dev, correção visual de chefes e co-op online MVP concluídos.

- **Último commit relevante:** co-op online até 4 jogadores com salas via MQTT/WSS.

- **Próximo passo:** nenhum.

## Escopo existente

- Arcade de sobrevivência em arena (Canvas 2D + WebAudio sintetizado, 5 fundos procedurais, partículas e tremor de tela), ondas de 20 s que escalam; chefes a cada 4 ondas (`BOSS_EVERY`).

- Entrada de chefe com cinemática e luta exclusiva do chefe; 4 chefes com kits próprios (Devorador, Sentinela, Colosso, Fênix).

- Level-up com 12 melhorias; cartas mostram valor atual → próximo. Impulso dá +20% de velocidade por acúmulo.

- Modo Dev (botão ou F2): mapa, skin/arma, chefe específico, sliders ao vivo de HP/dano/velocidade do chefe e do jogador, spawn e onda; invulnerabilidade, chefe-only e reset. Partidas dev não mexem em recorde nem créditos.

- Co-op online MVP até 4 jogadores: host cria sala, outros veem salas abertas e entram; host autoritativo simula e envia snapshots (~10 Hz), clientes enviam entrada (~20 Hz). Jogadores compartilham XP/melhorias; vida do chefe escala 1x/2x/3x/4x pelo tamanho da sala; partida termina em derrota do host; co-op não gera créditos/recorde. Usa MQTT sobre WebSocket público (EMQX, fallback HiveMQ), sem dependências; singleplayer segue offline.

- Dash, pausa, recorde e carteira em `localStorage`; 5 skins com armas próprias e 5 mapas; loja com vitrines animadas.

- Desktop + toque (joystick virtual, DASH, mira automática); `window.__NP` para testes; docs vivas: `AGENTS.md` e este arquivo (`README.md` removido).

## Última validação

- **Data:** 2026-12-31.

- **Co-op real (4 navegadores headless + broker EMQX):** sala listada e 3 clientes entram (4/4), início sincronizado, 4 jogadores em todos, movimento do cliente refletido no host, chefe com HP 1845 (4x de 461,25), fim sincronizado para `over` e créditos intactos. 0 erros.

- **Co-op headless:** HP do chefe 1x/2x/3x/4x (razões 1/2/3/4), singleplayer inalterado, snapshot cliente aplicado e renderizado sem erro, simulação do cliente bloqueada, morte de aliado não encerra, capacidade 4/4 e melhoria aplicada aos 4.

- **Chefes:** chefe visível no modo dev após 1 s (`introT` 0,75 → 0, 1 chefe vivo, pixels acesos); screenshots de lobby e partida co-op (host e cliente) revisados.

- **NÃO testado:** estresse longo (5 armas × 3.600 quadros) — pulado a pedido do usuário.

## Pendências e limitações conhecidas

- Co-op MVP depende de broker público; sem reconexão automática completa nem voz. Host morto encerra a partida; aliado morto vira espectador.

- Estresse longo não executado; rodar somente com pedido explícito e orçamento virtual baixo.

- Sem suíte de testes versionada: recriar as checagens conforme a receita do `AGENTS.md`.

- `README.md` removido a pedido do usuário; não recriá-lo sem pedido explícito.

## Histórico recente

- 2026-12-31 — Adiciona co-op online MVP até 4 jogadores com salas e chefe escalado por jogadores.

- 2026-12-31 — Corrige chefe invisível no modo dev: `introT` decresce em `updateEnemies` (`5039239`).

- 2026-12-31 — Adiciona modo dev com mapas, armas, chefes e sliders de balanceamento (`8e2c51a`).
