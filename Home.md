# AOCII - Arquitetura e Organização de Computadores 2
## Primeiro Trabalho Prático - 2019.1

1. Implemente um simulador de cache (em qualquer linguagem, exceto linguagens esotéricas) que permita
testar diferentes configurações dos seguintes parâmetros:
   * **Quantidade de palavras** (tamanho da cache): 16, 32, 64, 128, 256 e 512 palavras.
   * **Tamanho de bloco**: 1, 2, 4, 8, 16 e 32 palavras por bloco.
   * **Mapeamento**: direto, associativo por conjunto e totalmente associativo.
   * **Associatividade**: por conjunto de 2 vias, 4 vias e 8 vias.
   * **Política de substituição**: LRU, LFU e FIFO.
   * **Política de escrita**: write-through e write-back.

1. No simulador, teremos uma memória de 16 kiB, também simulada, endereçada por palavra. Cada
palavra tem 32 bits. Determine o tamanho apropriado dos endereços de memória, em bits.

1. Implemente os algoritmos _quicksort_, _selection sort_, _bubblesort_ para ordenar um vetor que tenha
exatamente o tamanho da memória simulada, além do _algoritmo de soma de vetores_ visto em sala de
aula. Use este último algoritmo para somar dois vetores que caibam na memória simulada, junto com
o vetor resultado. Os índices dos vetores serão considerados como os endereços de memória acessados.

1. Teste os algoritmos com pelo menos 10 combinações de parâmetros da cache e faça um relatório dos
resultados. O relatório deve incluir:
   * Especificações de cada cache simulada;
   * Descrição dos campos de endereço (offset de bloco, número da linha na cache, tag) utilizados para
o mapeamento;
   * Taxa de falhas de leitura para cada algoritmo;
   * Taxa de falhas de escrita para cada algoritmo (lembre-se: para escrever em um bloco, este deve
ser carregado da memória para a cache, caso já não esteja lá).

1. Faça uma análise sobre a pior e a melhor configuração de cache para cada algoritmo analisado.

1. Inclua gráficos no seu relatório.
