Projeto de Inteligência Artificial para planejamento de rotas de um drone agrícola em uma fazenda inteligente modelada como um grid 2D.

O objetivo é encontrar o melhor caminho entre duas regiões do terreno considerando obstáculos e restrições de energia.

## Ambiente

A fazenda é representada como um grid bidimensional contendo:

- Região retangular (área de cultivo)
- Região circular (área de inspeção)
- Obstáculos distribuídos no terreno

O drone inicia sua missão em uma região e deve alcançar a outra evitando obstáculos.

## Algoritmos Implementados

Foram implementados três algoritmos clássicos de busca heurística:

- **A\*** (A-Star)
- **IDA\*** (Iterative Deepening A*)
- **RBFS** (Recursive Best-First Search)

Esses algoritmos utilizam funções heurísticas para encontrar caminhos eficientes no ambiente.

## Restrição de Energia

O drone possui um limite máximo de energia (`E_max`).

Cada movimento no grid consome uma unidade de energia. Caminhos que excedem esse limite são descartados durante a busca.

## Métricas Avaliadas

Os algoritmos foram comparados utilizando:

- Tempo de execução
- Consumo de memória
- Energia utilizada no trajeto

## Visualização

O projeto inclui visualização gráfica do ambiente da fazenda e do caminho encontrado pelo drone.

A visualização mostra:

- Regiões do terreno
- Obstáculos
- Caminho planejado
- Ponto inicial e destino

## Tecnologias Utilizadas

- Python
- NumPy
- Matplotlib
- Jupyter Notebook

## Estrutura do Projeto
