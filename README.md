# Prova de Otimalidade do Algoritmo Guloso para Interval Scheduling

## Teorema

O algoritmo guloso que seleciona iterativamente a atividade com menor tempo de término produz uma solução ótima para o problema de Interval Scheduling, isto é, encontra um conjunto máximo de atividades mutuamente compatíveis.

## Definições

Considere um conjunto de atividades:


$$ A = {a_1, a_2, \ldots, a_n} $$


onde cada atividade $(a_i)$ possui:

* tempo de início $(s_i)$;
* tempo de término $(f_i)$.

Duas atividades $(a_i)$ e $(a_j)$ são compatíveis se:

$$
f_i \leq s_j
\quad \text{ou} \quad
f_j \leq s_i
$$

O objetivo é selecionar o maior número possível de atividades compatíveis.

O algoritmo guloso utilizado consiste em:

1. Ordenar as atividades em ordem crescente de tempo de término;
2. Selecionar a atividade que termina primeiro;
3. Remover todas as atividades incompatíveis com a atividade escolhida;
4. Repetir o processo para as atividades restantes.

## Lema (Escolha Gulosa Segura)

Seja $(g)$ a atividade que possui o menor tempo de término dentre todas as atividades disponíveis. Existe uma solução ótima que contém $(g)$.

### Demonstração

Considere uma solução ótima qualquer:

$$
O = {o_1, o_2, \ldots, o_k}
$$

onde as atividades estão ordenadas pelo tempo de término:

$$
f(o_1) \leq f(o_2) \leq \cdots \leq f(o_k)
$$

Como $(g)$ é a atividade que termina mais cedo dentre todas as atividades, temos:

$$
f(g) \leq f(o_1)
$$

Construamos uma nova solução:

$$
O' = {g, o_2, \ldots, o_k}
$$

Como $(o_1)$ e $(o_2)$ pertencem à solução ótima, elas são compatíveis. Portanto:

$$
s(o_2) \geq f(o_1)
$$

Além disso,

$$
f(g) \leq f(o_1)
$$

Logo,

$$
s(o_2) \geq f(g)
$$

o que implica que $(g)$ também é compatível com $(o_2)$.

Como as demais atividades permanecem inalteradas, $(O')$ continua sendo uma solução válida.

Além disso,

$$
|O'| = |O| = k
$$

portanto $(O')$ também é ótima.

Conclui-se que existe pelo menos uma solução ótima que contém a atividade escolhida pelo algoritmo guloso.

## Prova por Indução

### Caso Base

Para uma instância contendo apenas uma atividade, o algoritmo seleciona essa atividade.

Como não existe outra atividade disponível, a solução encontrada é evidentemente ótima.

### Hipótese de Indução

Suponha que o algoritmo guloso produza uma solução ótima para qualquer instância contendo menos de $(n)$ atividades.

### Passo Indutivo

Considere uma instância com $(n)$ atividades.

Pelo lema anterior, existe uma solução ótima que contém a atividade $(g)$ escolhida pelo algoritmo guloso.

Após selecionar $(g)$, todas as atividades incompatíveis são removidas. O problema restante consiste em encontrar uma solução ótima para o subconjunto:

$$
A' = {a_i \in A \mid s_i \geq f(g)}
$$

Observe que $(A')$ define uma nova instância do mesmo problema, porém com menos atividades.

Pela hipótese de indução, o algoritmo guloso encontra uma solução ótima para $(A')$.

Como a atividade $(g)$ pertence a alguma solução ótima da instância original e o algoritmo resolve otimamente o subproblema restante, a solução construída possui cardinalidade máxima.

Portanto, o algoritmo produz uma solução ótima para uma instância com $(n)$ atividades.

Logo, pelo princípio da indução matemática, o algoritmo é ótimo para qualquer quantidade de atividades. 

## Conclusão

A prova demonstra que a escolha da atividade com menor tempo de término é uma escolha gulosa segura, pois sempre pode ser incorporada a alguma solução ótima. Além disso, após essa escolha, o problema restante possui a mesma estrutura do problema original, permitindo a aplicação de indução matemática. Dessa forma, conclui-se que o algoritmo guloso baseado no menor tempo de término sempre encontra um conjunto máximo de atividades compatíveis.
