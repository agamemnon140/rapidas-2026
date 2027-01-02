# Mundial de Rápidas 2026

Simulador ao vivo do Mundial de Xadrez Rápido 2026 (Open), em Istambul.

https://agamemnon140.github.io/rapidas-2026/

- Lê a transmissão pública do Lichess, uma consulta por vez, a cada 30 segundos nas 30 primeiras mesas e a cada minuto nas demais. Se o Lichess limitar o acesso, espera e usa os resultados do Maia nas 100 primeiras mesas.
- Emparceira as rodadas pelo sistema suíço FIDE (Dutch, C.04.3) e explica cada rodada, grupo por grupo, na aba Algoritmo.
- Na aba Jogador, mostra a chance de cada jogador enfrentar qualquer outro nas rodadas que faltam. Traz também a idade e a posição final nos Mundiais de rápidas de 2021 a 2025.
- Mostra a chance de cada partida em andamento. Nas 100 primeiras mesas ela vem do feed público do [Maia](https://www.maiachess.com/live/wrb-2026) (CSSLab, Universidade de Toronto). Nas demais, ou se o feed cair, vem do Stockfish no navegador, convertido com posição, relógio e rating (ajuste em 456 partidas das rodadas 1 a 4).
- Força dos jogadores e taxa de empates ajustadas em 6.282 partidas dos Mundiais de Rápidas de 2021 a 2025.
- Estima chances de título e pódio por Monte Carlo, no próprio navegador.

As probabilidades são estimativas de um modelo simples, sem vínculo com a FIDE ou o Lichess.

## Stockfish

Inclui o [stockfish.js](https://github.com/nmrugg/stockfish.js) 17.1 (build lite, uma thread), sob GPL-3.0. Licença em `STOCKFISH-LICENSE.txt`.

## Bandeiras

[Twemoji](https://github.com/jdecked/twemoji), CC BY 4.0.

## Ícone

Desenho próprio (torre e traços de velocidade), em `icon.svg`. Os PNGs de 180, 192 e 512 px saem dele. Cada página tem o seu `manifest.webmanifest`, para poder ir para a tela de início do celular.

## Agenda

Entre um dia e outro a página não consulta Lichess nem Maia. A leitura volta 5 minutos antes da 6ª rodada (27/12, 14h de Istambul) e da 10ª (28/12, 14h) e para quando a 13ª termina. As 13 rodadas oficiais estão gravadas. No blitz (`blitz/`), as 19 do suíço, as semifinais e a final também. Os dois torneios acabaram e as páginas não consultam mais nada. Quando uma rodada fecha, a seguinte aparece calculada pelo algoritmo até a oficial sair.

## Mundial de Blitz

A pasta `blitz/` tem o simulador do Mundial de Blitz 2026 (29 e 30 de dezembro): 19 rodadas no sistema suíço e mata-mata com os quatro primeiros. Usa o mesmo motor de emparceiramento, com modelo próprio, ajustado em 9.399 partidas dos Mundiais de Blitz de 2021 a 2025.
