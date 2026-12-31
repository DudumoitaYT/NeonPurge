# STATE.md — NEON PURGE

## Cabeçalho

- **Última atualização:** 2026-12-31

- **Status:** estável, jogável e validado; melhorias, modo dev, chefes e co-op online com rede suavizada concluídos.

- **Último commit relevante:** co-op online com predição local, suavização, snapshot compacto e HiveMQ primário.

- **Próximo passo:** nenhum (opcional: validar com jogadores reais e avaliar QoS 1/reconexão).

## Escopo existente

- Arcade de sobrevivência em arena (Canvas 2D + WebAudio sintetizado, 5 fundos procedurais, partículas e tremor de tela), ondas de 20 s que escalam; chefes a cada 4 ondas (`BOSS_EVERY`).

- Entrada de chefe com cinemática e luta exclusiva do chefe; 4 chefes com kits próprios (Devorador, Sentinela, Colosso, Fênix).

- Level-up com 12 melhorias; cartas mostram valor atual → próximo. Impulso dá +20% de velocidade por acúmulo.

- Modo Dev (botão ou F2): mapa, skin/arma, chefe específico, sliders ao vivo de HP/dano/velocidade do chefe e do jogador, spawn e onda; invulnerabilidade, chefe-only e reset. Partidas dev não mexem em recorde nem créditos.

- Co-op online MVP até 4 jogadores: host cria sala, outros veem salas abertas e entram; host autoritativo simula e publica snapshots em `/out`, clientes enviam entrada em `/in`. Predição local de movimento/mira/dash, suavização/extrapolação com `eid` estável e snapshot compacto arredondado. Cadência de 20 Hz; fallback EMQX reduz para 10 Hz. HiveMQ primário, EMQX fallback, `?broker=wss://...` para broker próprio; singleplayer segue offline. Jogadores compartilham XP/melhorias; vida do chefe escala 1x/2x/3x/4x; partida termina em derrota do host; co-op não gera créditos/recorde.

- Dash, pausa, recorde e carteira em `localStorage`; 5 skins com armas próprias e 5 mapas; loja com vitrines animadas.

- Desktop + toque (joystick virtual, DASH, mira automática); `window.__NP` para testes; docs vivas: `AGENTS.md` e este arquivo (`README.md` removido).

## Última validação

- **Data:** 2026-12-31.

- **Co-op real (2 navegadores headless via CDP):** HiveMQ primário entregou 20 snapshots e 20 inputs/s; movimento predito respondeu na hora, dash previsto e confirmado no host, chefe 2p com HP 922,5, fim sincronizado para `over` sem créditos e retorno ao menu; 0 erros. Fallback EMQX em 10 Hz entregou 10 snapshots e 10 inputs/s com o mesmo fluxo validado.

- **Sondagem de brokers:** EMQX público entregou QoS 0 a 5–10 Hz e descartou acima de ~10 msg/s por cliente; HiveMQ entregou 100% entre 5 e 25 Hz.

- **Co-op headless:** HP do chefe 1x–4x, singleplayer inalterado, snapshot compacto/arredondado com `eid` estável, predição/suavização, dash, `over` sem créditos e cena cheia (46 inimigos) sem erro; screenshots de host e cliente revisados.

- **NÃO testado:** estresse longo (5 armas × 3.600 quadros) — pulado a pedido do usuário.

## Pendências e limitações conhecidas

- Co-op depende de broker público; HiveMQ é primário e EMQX fallback limitado a ~10 msg/s. Broker próprio pode ser usado via `?broker=wss://...`. Sem reconexão automática completa nem voz. Host morto encerra a partida; aliado morto vira espectador.

- Snapshots/inputs usam QoS 0; perdas são mitigadas por predição/suavização e reenvio de `start`, dash e `over`.

- Estresse longo não executado; rodar somente com pedido explícito e orçamento virtual baixo.

- Sem suíte de testes versionada: recriar as checagens conforme a receita do `AGENTS.md`.

- `README.md` removido a pedido do usuário; não recriá-lo sem pedido explícito.

## Histórico recente

- 2026-12-31 — Melhora co-op online: predição local, suavização, snapshot compacto, tópicos `/in`/`/out` e HiveMQ primário.

- 2026-12-31 — Adiciona co-op online MVP até 4 jogadores com salas e chefe escalado por jogadores.

- 2026-12-31 — Corrige chefe invisível no modo dev: `introT` decresce em `updateEnemies` (`5039239`).
