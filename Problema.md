Objetos são formados pela combinação de membros, ou seja, dados primitivos e objetos (referências). De forma genérica, dado um objeto o, M(o) = {m1, m2, ..., mk} define os membros do objeto o, nesse caso, k membros. 

O tipo de cada membro é definido pela função T. T(m) é PRIMITIVO se o membro m é definido por um tipo primitivo e REFERENCIA se o membro m é a referência para algum objeto. 

O empacotamento de um dado tipo é definido pela função E, E : T -> V, uma função que define para um tipo a sequência de bytes correspondente para armazenar um valor desse tipo.

Dada as definições acima, serialização de um objeto o é dada por S(o) = { v1, v2, ..., vn }, onde vi = E(mi) para i = 1..k e, adicionalmente, T(mi) = PRIMITIVO e |M(o)| = k. Nos casos onde T(mi) = REFERENCIA, E(mi) é definido como S(mi). 

S(o) não é suficiente para serializar o. Afinal, dada a sequência de bytes S(o), como saber quais os membros do objeto que está ali serializado? Também é necessário guardar metainformações sobre o objeto em questão. Definimos, finalmente, P(o) como a união de metainformações de o, I(o), com os dados propriamente ditos, S(o). Ou seja, P(o) = (I(o), S(o)). 

Tendo em vista o exposto acima, a presente biblioteca oferece serviços para serializar um objeto o, ou seja, produzir a sequência de bytes correspondente, P(o) e, no sentido inverso, dado P(o), desserializar essa sequência no objeto o. 
