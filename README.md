# Teoria dos Grafos

Três trabalhos práticos de Daniel Barros e Pedro Cintra para a disciplina Teoria dos Grafos (2024.2). A biblioteca em C++ foi desenvolvida em três etapas, da análise de grafos sem pesos ao cálculo de fluxo máximo.

## [Trabalho 1 — Grafos sem pesos](Trabalho%201/README.md)

A primeira etapa implementa a leitura de grafos sem pesos e usa duas representações para estudar a estrutura do grafo e percorrer seus vértices.

- **Representação.** Leitura de arquivos de texto e armazenamento em vetor ou matriz de adjacência.
- **Estatísticas.** Contagem de vértices e arestas, cálculo dos graus mínimo, máximo, médio e mediano e identificação de componentes conexas.
- **Buscas e distâncias.** Geração de árvores BFS e DFS com o pai e o nível de cada vértice alcançado. A BFS também serve de base para calcular distâncias e o diâmetro.
- **Estudos de caso.** Seis programas aplicam as rotinas e medem tempos de execução das buscas.

## [Trabalho 2 — Caminhos mínimos em grafos ponderados](Trabalho%202/README.md)

A segunda etapa acrescenta pesos às arestas e usa Dijkstra para encontrar caminhos de menor custo. Uma das aplicações procura trajetos entre pessoas em uma rede de colaboração.

- **Quatro variantes de Dijkstra.** Vetor ou matriz de adjacência, cada um com seleção do próximo vértice por vetor ou heap.
- **Resultados.** Cálculo das distâncias a partir de uma origem e recuperação da sequência de vértices e do custo de um caminho mínimo até um destino.
- **Estudos de caso.** Cinco programas com grafos ponderados exercitam as rotinas de caminhos mínimos e medem tempos de execução. Um sexto programa usa um dicionário para consultar a rede de colaboração pelo nome das pessoas.

## [Trabalho 3 — Redes de fluxo e fluxo máximo](Trabalho%203/README.md)

A terceira etapa acrescenta grafos direcionados e redes com capacidades inteiras. O objetivo é descobrir quanto fluxo pode passar da fonte ao sumidouro respeitando a capacidade de cada aresta.

- **Representações.** Leitura e armazenamento da rede em vetor ou matriz de adjacência.
- **Ford–Fulkerson.** Busca de caminhos aumentantes no grafo residual, cálculo do gargalo de cada caminho e atualização do fluxo até atingir o máximo.
- **Resultados e estudos de caso.** Seis programas aplicam o algoritmo. A biblioteca pode registrar capacidade e fluxo por aresta em arquivo e medir o tempo de execução.

## Como explorar o projeto

O README de cada pasta descreve a organização do código, os arquivos de entrada esperados e a compilação dos estudos de caso com GCC. Alguns arquivos de entrada e os enunciados oficiais não acompanham o projeto.
