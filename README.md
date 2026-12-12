# 🧭 PathForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/pathforge/actions/workflows/ci.yml/badge.svg)

**Editor e visualizador de pathfinding para jogos**, direto no navegador: arquivo único, zero dependências, em pt-BR. É a peça que faltava na família Forge — o TileForge desenha o mapa e o DungeonForge gera a masmorra, e o PathForge mostra **como o personagem acha o caminho**: A*, Dijkstra e BFS rodando na mesma grade, com terrenos que custam, animação passo a passo da busca e comparação lado a lado.

👉 **Use agora:** https://allyxzs.github.io/pathforge/

![Demonstração da busca se espalhando pelo labirinto](assets/demo.gif)

## Capturas

![Editor: Pântano de Aurel com o caminho do A* contornando a lama](assets/print-editor.png)

![Comparação: A* e Dijkstra no custo ótimo, BFS mais caro](assets/print-comparacao.png)

![Labirinto gerado por seed com o caminho encontrado](assets/print-labirinto.png)

## O que dá para fazer

- **Grade editável** de 8×6 até 48×32: pinte arrastando com o mouse ou o dedo — parede, grama (custo 1), areia (2), lama (4), água (8, dá para atravessar nadando, devagar) e borracha. Início 🚩 e destino ⭐ se arrastam direto na grade.
- **Três algoritmos**: **A\*** (heurística de Manhattan, ou octile com diagonais), **Dijkstra** (custo ótimo garantido) e **BFS** (ignora o custo do terreno — acha o caminho com menos passos, que pode sair mais caro).
- **Movimento diagonal** opcional, com custo √2 e **sem cortar quina de parede** (os dois vizinhos ortogonais precisam ser transitáveis).
- **Animação da busca**: veja os nós visitados se espalhando pela grade, com velocidade ajustável, ou o resultado instantâneo.
- **Métricas ao vivo**: custo total, passos, nós visitados e tempo de cálculo.
- **Comparar os 3** no mesmo mapa, em tabela lado a lado, com o melhor custo e o menor número de visitas destacados.
- **Labirinto por seed determinística**: a mesma seed gera o mesmo labirinto, e sempre há caminho do início ao destino. Também dá para sortear terrenos pela seed.
- **Sem caminho?** A busca avisa claramente, sem travar.
- **Conjuntos de mapas** com biblioteca e autosave no navegador, export/import em JSON próprio validado.

## O exemplo: Trilhas de Aurel

O preset genérico (não é cânone de nenhum jogo) abre com três mapas:

1. **Pântano de Aurel** — uma faixa de lama e água corta o mapa. O BFS atravessa reto (21 passos, custo **43**); A* e Dijkstra contornam por baixo (31 passos, custo **32**). E o A* visita 175 nós contra 339 do Dijkstra, porque a heurística aponta para o destino. É a diferença entre os três algoritmos numa tela só.
2. **Labirinto (seed 42)** — gerado por backtracking recursivo; troque a seed e gere outro.
3. **Campo aberto** — terrenos espalhados para brincar com diagonais.

## Como usar

Abra o link acima (ou o `index.html` direto) e pinte. Escolha o algoritmo, clique em **Buscar caminho** para o resultado na hora, **Animar a busca** para ver a exploração, ou **Comparar os 3** para a tabela completa. Tudo salva sozinho no navegador; use **Exportar JSON** para guardar ou compartilhar um conjunto de mapas.

## Formato do JSON

```json
{ "app": "pathforge", "version": 1, "name": "Meu conjunto",
  "maps": [ { "nome": "Mapa 1", "w": 24, "h": 16,
              "cells": [0, 0, -1, "..."],
              "inicio": [1, 8], "destino": [22, 8] } ] }
```

Terrenos em `cells`: `-1` parede, `0` grama, `1` areia, `2` lama, `3` água.

## Limites honestos

- O JSON é formato próprio do PathForge — não é Godot, Unity nem RPG Maker.
- Os dados vivem só no `localStorage` daquele navegador; exporte para não perder.
- A grade é 2D e retangular, com custo por célula de destino; não há navmesh, altura nem agentes se movendo ao mesmo tempo.
- O BFS ignora o custo do terreno **por design** — é justamente para mostrar a diferença.
- O tempo de cálculo é medido no seu aparelho e varia; serve para comparar os algoritmos entre si, não como benchmark absoluto.
- O exemplo "Trilhas de Aurel" é genérico, criado para demonstração.

## Desenvolvimento

Arquivo único `index.html`, sem build e sem dependências. Verificação automatizada em `verify.py` (Playwright headless, 34 checks: custos ótimos calculados à mão, BFS perdendo no pântano, diagonal sem cortar quina, labirinto determinístico, export/import, autosave, mobile sem overflow).
