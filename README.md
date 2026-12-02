# Teoria dos Grafos

Três trabalhos práticos de Daniel Barros e Pedro Cintra para a disciplina Teoria dos Grafos (2024.2). A biblioteca em C++ evolui em três etapas, da representação de grafos até o cálculo de fluxo máximo.

## [Trabalho 1 — Grafos sem pesos](Trabalho%201/README.md)

Carrega grafos de arquivos de texto e compara vetor e matriz de adjacência. A biblioteca calcula estatísticas de grau e componentes conexas, gera árvores de busca em largura (BFS) e profundidade (DFS) e calcula distâncias e diâmetro. Os estudos de caso aplicam essas operações e medem tempos de execução. [Repositório original](https://github.com/PedroCintra67/Bib-Grafos)

## [Trabalho 2 — Caminhos mínimos em grafos ponderados](Trabalho%202/README.md)

Estende a biblioteca para arestas com pesos e implementa quatro variantes de Dijkstra, combinando vetor ou matriz de adjacência com uma estrutura auxiliar baseada em vetor ou heap. Os estudos comparam tempos, recuperam trajetos entre vértices e aplicam a busca a uma rede de colaboração em que as pessoas são identificadas pelo nome. [Repositório original](https://github.com/PedroCintra67/Bib-Grafos-TP2)

## [Trabalho 3 — Redes de fluxo e fluxo máximo](Trabalho%203/README.md)

Acrescenta grafos direcionados e redes com capacidades inteiras. Implementa Ford–Fulkerson para calcular o fluxo máximo entre uma fonte e um sumidouro. Os estudos registram o fluxo por aresta e medem o tempo de execução. [Repositório original](https://github.com/PedroCintra67/Bib-Grafos-TP3)

## Como explorar o projeto

Abra o README de um trabalho para ver a organização do código, o que o estudo de caso mede e como compilá-lo com GCC. Alguns arquivos de entrada usados nos estudos e os enunciados oficiais não acompanham os repositórios originais. Os READMEs descrevem o escopo observado no código e nos estudos disponíveis.
