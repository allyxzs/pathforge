# Changelog — PathForge

## Não lançado

### Acessibilidade

- O canvas da grade (`#grade`) ganhou `role="img"` e `aria-label` descrevendo
  a grade editável e o que a busca desenha nela; antes não tinha nome acessível.

## 1.0.0

Versão atual descrita no README: editor e visualizador de pathfinding para
jogos em pt-BR, em arquivo único (`index.html`), sem dependências.

### Adicionado

- Grade editável de 8×6 até 48×32, pintando com mouse ou dedo: parede, grama
  (custo 1), areia (2), lama (4), água (8) e borracha, com início e destino
  arrastáveis na grade.
- Três algoritmos na mesma grade: A* (heurística de Manhattan, ou octile com
  diagonais), Dijkstra e BFS (que ignora o custo do terreno, por design).
- Movimento diagonal opcional com custo √2, sem cortar quina de parede.
- Animação passo a passo da busca com velocidade ajustável, ou resultado
  instantâneo; métricas ao vivo de custo, passos, nós visitados e tempo.
- Comparação dos 3 algoritmos no mesmo mapa, em tabela lado a lado.
- Labirinto por seed determinística, sempre com caminho do início ao destino,
  e terrenos sorteados pela seed; aviso claro quando não há caminho.
- Conjuntos de mapas com biblioteca e autosave no navegador, export/import em
  JSON próprio validado.
- Exemplo genérico "Trilhas de Aurel", com três mapas.
- Verificação automatizada em `verify.py` (Playwright headless, 34 checks),
  conforme o README.
