# Diferença entre LIFO e FIFO 

## LIFO: *último que entra, primeiro que sai. 

pode inserir objeto quando a gente quiser, mas	
somente o objeto inserido por último que pode ser removido

casa 5

casa 4

casa 3

casa 2

casa 1   

o topo vai ser a casa 5 se eu acresentar a casa 6 o topo passa a ser a casa 6
pra **adicionar uso o ()push** e pra **retirar um elemento usamos ()pop**

 *Alguns exemplos na vida real:*

 A gente usa muito o CTRL Z que é o ultimo comando q a gente faz e é o primeiro a ser desfeito, ele é usado pra desfazer ações.


 Quando um programa chama várias funções, a última função chamada é a primeira a terminar e sair da pilha.

---

 # Fifo: primeiro que entra, primeiro que sai.



os objetos podem ser inseridos a qualquer momento,
e o objeto a mais tempo vai ser removido, então seria o primeiro.


**exemplo de fifo:**

memória 5 *fim*

memória 4

memória 3

memória 2

memória 1 *início*


**o início é o dado mais antigo que é o dado que tem a memoria 1**

O fim é o ultimo dado aqui no exemplo é a memoria 5 e **pra inserir mais usamos ()insert**

**Para retirar um dado a gente usa o remove() que vai sair o dado mais antigo** então sera o dado memória 1.
 
 *Exemplo na vida real de fifo:*
Na fila de banco ou supermercado quem chega primeiro é atendido primeiro.


---
# Diferença entre lifo e fifo


A principal diferença entre LIFO e FIFO está na ordem em que os elementos são removidos.
No LIFO (Last In, First Out), o último elemento que entra é o primeiro a sair — como uma pilha de pratos, onde você tira sempre o de cima.
Já no FIFO (First In, First Out), o primeiro elemento que entra é o primeiro a sair — como uma fila de pessoas, onde quem chega primeiro é atendido primeiro.
