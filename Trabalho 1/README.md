# Trabalho 1 — Representação e análise de grafos sem pesos

Daniel Barros e Pedro Cintra · Teoria dos Grafos (2024.2).

## Escopo

A biblioteca lê grafos sem pesos em texto e os representa por vetor ou matriz de adjacência. Calcula estatísticas de grau e componentes conexas, gera árvores de busca em largura (BFS) e profundidade (DFS) com pai e nível por vértice e calcula distâncias e diâmetro. Os estudos de caso usam as rotinas de busca e medem tempos de execução.

## Organização e estudos de caso

- `trabalho_grafos/` contém a implementação e o cabeçalho da biblioteca. A representação por vetor lista os vizinhos de cada vértice. A matriz indica a existência de aresta para cada par de vértices.
- `estudos_de_caso/` reúne seis programas. O primeiro consulta distâncias entre pares de vértices, calcula o diâmetro e gera arquivos das árvores BFS e DFS, com o pai e o nível de cada vértice.

## Compilar um estudo de caso

Na pasta deste trabalho, com GCC, execute o comando abaixo. Para rodar o estudo, coloque `grafo_1.txt` no diretório de execução e use `./estudo1.exe`. Essa entrada não acompanha o clone.

```powershell
g++ -std=c++17 -I trabalho_grafos estudos_de_caso/estudo_de_caso1.cpp trabalho_grafos/graph_lib.cpp -o estudo1.exe
```

# Como utilizar a biblioteca?

Para utilizar a biblioteca, é necessário ter os arquivos `graph_lib.cpp` e `graph_lib.h` no mesmo repositório do arquivo que usará a biblioteca. Então, basta colocar 

```
#include "graph_lib.h"
```

no começo do arquivo para que o compilador reconheça de onde estão vindo as funções que serão utilizadas.

Para compilar, precisamos também explicitar o nome do arquivo ".cpp" que contém as funções da biblioteca.

Todos os arquivos ".txt" de saída serão criados na mesma pasta em que se encontram os dois arquivos necessários para a utilização da biblioteca.

```
g++ arquivo.cpp graph_lib.cpp
```

# Funções para receber entradas

Foram criadas 2 funções diferentes que recebem a string correspondente ao nome do arquivo de texto de entrada (ex.: `"grafo_teste.txt"`) e retornam o grafo em uma das duas representações pedidas (vetor de adjacência ou matriz de adjacência).

Quando qualquer uma das funções é chamada, é retornado um arquivo contendo algumas informações básicas sobre o grafo: número de vértices e arestas, grau máximo, grau mínimo, grau médio, mediana de grau e informações sobre componentes conexas.

1. `txt_to_adjacency_vector`
2. `txt_to_adjacency_matrix`

Ex.:

```
vector<vector<int>> grafo_teste = txt_to_adjacency_vector(nome_arquivo);
vector<vector<bool>> grafo_teste2 = txt_to_adjacency_matrix(nome_arquivo);
```

# Funções que geram árvores (BFS e DFS):

As funções a seguir percorrem o grafo através de uma Busca em Largura ou Busca em Profundidade a partir de um vértice escolhido pelo usuário e retornam um arquivo ".txt" contendo informações de nível e pai, representando a árvore relacionada à busca.

Por padrão (caso o usuário omita esse parâmetro), o nome do arquivo é "arvoreDFS.txt" ou "arvoreBFS.txt", mas o usuário pode passar a string correspondente ao nome do arquivo de saída como parâmetro para essas funções.

1. `BFS_tree_vector`
2. `DFS_tree_vector`
3. `BFS_tree_matrix`
4. `DFS_tree_matrix`

Ex.:

```
DFS_tree_vector(grafo_teste, 1, "arvoreDFS_grafo_teste.txt");
```

Ou, usando uma BFS para matriz de adjacência:

```
BFS_tree_matrix(grafo_teste2, 3, "arvoreBFS_grafo_teste.txt");
```

# Distância e Diâmetro:

Usando a Busca em Largura (BFS) como base, criamos a função Distancia, que calcula o comprimento do menor caminho entre dois vértices, e a função Diametro, que calcula a maior das menores distâncias entre dois vértices quaisquer de um grafo.

Novamente, implementamos essas duas funções para cada uma das representações possíveis.

Ex.:

```
Diameter_vector(grafo_teste);
Distance_matrix(grafo_teste2, 1, 3);
```

# Funções para cálculo de tempo de execução:

Por fim, modificamos um pouco as nossas funções de busca para retornarem o valor do tempo de execução do algoritmo. Essa parte está mais relacionada aos estudos de caso feitos no relatório.

Ex.:
```
`DFS_tree_vector_with_execution_time(grafo_teste, 1, "arvoreDFS_grafo_teste.txt")`;
`BFS_tree_matrix_with_execution_time(grafo_teste2, 3, "arvoreBFS_grafo_teste.txt")`;
```
