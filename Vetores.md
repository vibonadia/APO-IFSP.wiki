# Introdução

Até agora estudamos 4 tipos básicos de dados:

* Inteiro (... -1, 0, 1, ...)
* Real (-1.25, 2.55, ... )
* Caracter (por exemplo: @, #, *, "Algoritmos")
* Lógico (verdadeiro ou falso)

Embora seja possível resolvermos muitos problemas utilizando apenas esses tipos dados (que chamamos de **tipos primitivos**), podemos nos deparar com problemas em que apenas esses tipos não são suficientes para representar a informação que precisamos. 

Muitas vezes, podemos precisar utilizar uma **estrutura de dados**. Uma estrutura de dados é formada a partir da composição de tipos primitivos. Alguns exemplos de estruturas de dados que iremos estudar são: vetores, matrizes e registros.

Nesta aula, iremos estudar os vetores, também conhecidos como **estruturas compostas unidimensionais**.

# O que é um vetor

Assim como as variáveis que estudamos anteriormente, um vetor também é um tipo de variável. Isso significa que ele possui um **nome** e é armazenado em um **espaço de memória**. A principal diferença em relação a um tipo primitivo de dado é que, ao invés de armazenarmos uma única informação em um vetor, podemos armazenar muitas informações que são do **mesmo tipo** na mesma estrutura.

Imagine o seguinte problema: você precisa criar um algoritmo que irá ajudar na organização de uma festa. A festa é para 50 convidados. Seu algoritmo deve ler o nome dos 50 convidados, armazenar os nomes e, posteriormente verificar se um determinado nome está na lista de convidados. Criar 50 variáveis do tipo caracter para resolver este problema não parece algo muito prático. Ao invés disso, podemos usar um vetor!

Como dito anteriormente, um vetor é uma estrutura unidimensional, ou seja, de uma única dimensão. Podemos fazer uma analogia de um vetor coma tabela que possui um única linha, cada célula dessa tabela armazena uma informação do conjunto de informações que o vetor armaznea. A Figura a seguir ilustra a diferença entre uma única variável de um tipo primitivo e um vetor:

![Imagem comparativa entre uma variável primitiva e um vetor.](https://github.com/vibonadia/APO-IFSP/blob/master/Imagens/tipo-primitivo-vs-vetor.png)


# Como criar um vetor

A sintaxe para criar um vetor é a seguinte:

```
tipo <identificador> = vetor[LI ... LF] de <tipo primitivo>;

```
Em que:

* `<identificador>` representa o nome que desejamos dar para a nossa estrutura;
* `LI` representa o limite inicial o vetor (deve ser um número inteiro);
* `LF` representa o limite final o vetor (deve ser um número inteiro);
* `<tipo primitivo>` representa o tipo de informação que o vetor irá armazenar (inteiro, real, caractere ou lógico).

Por exemplo, se desejarmos criar um vetor com 4 posições para armazenar o nome de 4 convidados devemos escrever o seguinte:

```
inicio
	tipo Convidados = vetor[1 ... 4] de caracteres; // definição do tipo vetor
	
	Convidados vetor_convidados; // declaração da variável vetor
fim.
```

# Manipulação de vetores

As posições de um vetor são identificadas a partir de `LI` com incrementos unitários até `LF`, por exemplo, no vetor que criamos acima a primeira posição é a posição 1 (`LI`), a segunda é a posição 2 (`LI + 1`), a terceira a posição 3 (`LI + 2`) e a quarta a posição 4 (`LI+3 = LF`). 

Cada posição do vetor pode armazenar uma informação. Desta forma, se desejamos acessar uma posição específica do vetor devemos escrever o nome do vetor e entre colchetes a posição (também denominado **índice** do vetor) que queremos acessar. Por exemplo, `vetor_convidados[1]` acessa a primeira posição do vetor de convidados. O exemplo abaixo, armazena em cada uma das posições do vetor o nome de um convidado.

```
inicio
	tipo Convidados = vetor[1 ... 4] de caracteres; // definição do tipo vetor
	
	Convidados vetor_convidados; // declaração da variável vetor
	
	vetor_convidados[1] <- "Asdrubal";
	vetor_convidados[2] <- "Ana";
	vetor_convidados[3] <- "Joana";
	vetor_convidados[4] <- "João";
	
fim.
```

Além da operação de atribuição, também podemos manipular um único elemento do vetor através dos comandos de entrada e saída, por exemplo: 

```
leia(vetor_convidados[1]); // lê um valor e armazena na primeira posição do vetor
escreva(vetor_convidados[1]); // imprime na tela o conteúdo armazenado na primeira posição do vetor
```

**IMPORTANTE:** tentar acessar uma posição do vetor que não existe pode causar um comportamento anômalo no programa. Fique sempre atento aos índices do vetor!!!


![Ilustração dos índices de um vetor.](https://github.com/vibonadia/APO-IFSP/blob/master/Imagens/vetor-generico.png)

# Percorrendo todos os elementos de um vetor

Quando trabalhamos com vetores, é comum utilizarmos laços de repetição para percorrer todas as posições de um vetor. No exemplo anterior, para armazenarmos os nomes dos convidados na estrutura `vetor_convidados` escrevemos 4 linhas de código. E se desejássemos armazenar os nomes de 50 convidados informados pelo usuário em um vetor? Podemos resolver este problema em poucas linhas de código usando laços de repetição, veja o exemplo:


```
inicio
	tipo Convidados = vetor[1 ... 50] de caracteres; // definição do tipo vetor
	Convidados vetor_convidados; // declaração da variável vetor
	
	inteiro i;
	
	// Lê 50 nomes informados pelo usuário e armazena cada um deles em uma posição do vetor.
	para i de 1 até 50 passo 1 faça:
            leia(vetor_convidados[i]);
        fimpara.
	
fim.
```









