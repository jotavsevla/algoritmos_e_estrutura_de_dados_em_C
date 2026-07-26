# Algoritmos e Estruturas de Dados em C

Este repositório contém implementações de estruturas de dados fundamentais e algoritmos desenvolvidos durante o curso de Ciências da Computação no IFNMG, sob orientação do Prof. Alberto Miranda.

## Estruturas Implementadas

### Listas Encadeadas
- **Lab01**: Implementação de lista encadeada simples sem nó cabeça
  - Operações: inserção, remoção, busca, manipulação por posição
  
### Listas Circulares
- **Lab02**: Implementação de lista circular duplamente ligada com nó cabeça
  - Estrutura: grau e coeficiente para representação de dados
  - Operações: inserção, remoção, busca específica por grau

### Polinômios
- **Lab03**: TAD (Tipo Abstrato de Dados) para manipulação de polinômios
  - Operações: definição de coeficientes, soma, subtração
  - Implementação baseada em lista circular duplamente ligada

### Algoritmos de Backtracking
- **Lab04**: Problema de subconjuntos (Exact Cover)
  - Utilização de bitmasks para representação eficiente de conjuntos
  - Implementação com threads para solução paralela

### Problema da Mochila
- **Lab05**: Implementação do algoritmo para o problema da mochila (Knapsack Problem)
  - Abordagem recursiva com otimização
  - Uso de bitmasks para rastreamento de itens selecionados

### Tabelas Hash
- Implementações de diferentes estratégias de hash:
  - Hash com endereçamento interno
  - Hash com desvio sucessivo (tratamento de colisões)
  - Hash com vetor de listas (encadeamento separado)

## Conceitos Aplicados
- Alocação dinâmica de memória
- Ponteiros e estruturas de dados encadeadas
- Recursão e backtracking
- Manipulação de bits (bitmasks)
- Programação paralela (threads)
- Algoritmos de hashing
- Complexidade de tempo e espaço

## Habilidades Demonstradas
- Implementação de estruturas de dados eficientes
- Resolução de problemas algorítmicos clássicos
- Gerenciamento de memória em C
- Aplicação de conceitos teóricos em implementações práticas

## Como Compilar e Executar
Cada laboratório pode ser compilado individualmente:

```bash
gcc -o lab01 lab01.c
./lab01
```

## Tecnologias Utilizadas
- Linguagem C
- Bibliotecas padrão (stdio.h, stdlib.h, stdbool.h)
- Ponteiros e alocação dinâmica
- Threads (pthread.h)

## Mapa de complexidade

| Tema | Tempo típico | Memória |
| --- | --- | --- |
| lista encadeada | inserção no início `O(1)`; busca `O(n)` | `O(n)` dinâmica |
| lista circular dupla | busca `O(n)`; remoção conhecida `O(1)` | `O(n)` dinâmica |
| polinômio por lista | depende dos graus/termos percorridos | `O(k)` termos |
| Exact Cover por subconjuntos | exponencial, até `O(2^m)` | pilha + estado de busca |
| mochila por enumeração | exponencial na versão recursiva | pilha/bitmask |
| tabela hash | `O(1)` médio; `O(n)` pior caso | vetor + colisões |

## Auditoria de memória e comportamento

Este é um conjunto de exercícios acadêmicos, não uma biblioteca C unificada. Cada laboratório deve ser compilado e analisado separadamente.

- o código usa `malloc`/`calloc`/`free` extensivamente, mas as alocações não são verificadas de forma consistente;
- cada remoção precisa atualizar todos os links **antes** de liberar o nó; qualquer acesso posterior a `free` é comportamento indefinido;
- listas circulares exigem casos específicos para vazia, único elemento e remoção da cabeça;
- bitmasks baseados em `int` só representam com segurança uma quantidade limitada de itens; shifts iguais ou maiores que a largura do tipo são indefinidos;
- Exact Cover e mochila têm crescimento exponencial. Threads dividem trabalho, mas não mudam a complexidade assintótica;
- versões paralelas precisam provar que estado compartilhado e resultados não têm data races;
- hash depende de distribuição, capacidade, fator de carga e estratégia de colisão; `O(1)` é uma expectativa média;
- recursão profunda pode esgotar a pilha em entradas grandes.

Não foi encontrada uma suíte automatizada que prove ausência de vazamentos ou compare resultados com implementações de referência. Por isso, “gerenciamento de memória” é um tema exercitado pelo repositório, não uma garantia de que todos os caminhos estejam livres de erro.

## Estado de compilação observado

Uma compilação individual com C11, warnings e pedantic encontrou:

| Módulo | Estado |
| --- | --- |
| Lab01/Lab02 | headers incluem o próprio arquivo de programa; ao compilar fontes normalmente, `main` é redefinido |
| Lab03 | a `struct` anônima usa ponteiros para um `struct No` diferente/incompleto; não compila |
| Lab04 `bitmask.c`/`subconjunto.c` | compilam isoladamente com warnings; `teste.c` inclui outro `main` e falha por redefinição |
| Lab05 | compila com warnings |
| Lab07 | não compila: declaração e definição de `pop` têm tipos de retorno conflitantes, além de ponteiros de pilha não inicializados |
| hash interno | compila |
| desvio sucessivo | compila com caminho sem retorno e variável potencialmente não inicializada |
| vetor de listas | rascunho com erros de sintaxe, tipos e chamadas; não compila |

Esse inventário evita apresentar todo o repositório como buildável. Os arquivos que compilam ainda precisam de testes e sanitizers.

## Compilação de diagnóstico

Depois de remover o `#include` do programa dentro do header e organizar cada unidade de tradução, um build de diagnóstico pode seguir este formato:

```bash
cc -std=c11 -Wall -Wextra -Wpedantic \
  -fsanitize=address,undefined \
  lab01/lab01.c lab01/lista.c -o lab01_app
./lab01_app
```

Para código com pthreads, acrescente `-pthread`. Compile cada programa com seus próprios fontes; o comando antigo `gcc -o lab01 lab01.c` não corresponde à estrutura atual de diretórios.

## Higiene do repositório

Há dezenas de executáveis `.out`, builds do CMake e arquivos de IDE versionados. Eles não documentam o algoritmo e dificultam auditoria. A limpeza deve acontecer em commit separado, acompanhada de `.gitignore`, sem apagar datasets ou resultados que façam parte do enunciado.

## Próximos passos

1. separar declarações, implementações e programas de exemplo para restaurar builds normais;
2. corrigir o tipo recursivo de `No`, a assinatura de `pop` e o rascunho de hash por listas;
3. testar falha de alocação e todos os casos de borda das listas;
4. executar ASan/UBSan e Valgrind quando disponível;
5. validar largura de bitmask antes de deslocar bits;
6. documentar propriedade de cada ponteiro nos headers dos TADs;
7. comparar hash e algoritmos combinatórios com oráculos simples;
8. adicionar Makefiles/testes por laboratório e remover artefatos gerados.
