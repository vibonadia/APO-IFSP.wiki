# O que são variáveis?

A maioria dos programas recebe dados que devem ser armazenados e manipulados em seu processamento. Por exemplo, um programa que calcula a nota final de um aluno precisa receber e **armazenar** as notas intermediárias do aluno para computar a nota final. Esse armazenamento pode ser feito em uma **variável**. Uma variável representa uma posição (parte) de memória do computador. Uma variável só pode armazenar um valor a cada instante, porém seu conteúdo pode variar ao longo do tempo, durante a execução do programa.

## Como criar uma variável?

Para criar uma variável, precisamos especificar o **tipo** de dado que a variável irá armazenar e seu **nome**. Os principais tipos de dados que uma variável pode armazenar são:

* **Inteiro** (... -1, 0, 1, ...)
* **Real** (-1.25, 2.55, ... )
* **Caracter** (por exemplo: @, #, *, "Algoritmos")
* **Lógico** (verdadeiro ou falso)

Podemos escolher qualquer nome para as nossas variáveis, porém os nomes precisam respeitar algumas regrinhas:
* O primeiro caractere deve ser sempre uma **letra** ou o caractere **_**
* Não são permitidos espaços em branco ou caracteres especiais (por exemplo @, #, %)
* Não podemos usar palavras reservadas como nomes de variávies, isto é, palavras que representam comandos.

:+1: Uma boa prática é sempre escolhermos nomes para as nossas variáveis que representem a informação que elas irão armazenar. 

## Exemplos de criação de variáveis

```
inicio
    inteiro: n1, n2;
    caracter: nome, cidade;
    real: peso, dolar;
    logico: resposta; 
fim
```
## Como armazenar uma informação em uma variável?

Para armazenar (atribuir/guardar) um valor em uma variável, devemos utilizar o **operador de atribuição**, representado pelo símbolo &#8592; Por exemplo, se desejamos armazenar o valor 10 em uma variável do tipo inteiro chamada dia, devemos escrever: **dia &#8592; 10**.   

```
inicio
    inteiro: dia;
    dia <- 10
fim

```

# O que são constantes?

Assim como as variáveis, uma constante representa uma posição (parte) de memória do computador. Porém, ao contrário de uma variável, uma constate não pode armazenar diferentes valores ao longo da execução do programa, isto é, seu valor é constante desde o início até o fim da execução do algoritmo.

## Como criar uma constante?

Para criar uma constante devemos utilizar a palavra **const**, seguida do nome da constante. Quando uma constante é criada ela já deve ter um valor atribuído a ela e este valor, como dito anteriormente, **não pode ser alterado**. Veja no exemplo, como criar uma constante:

 ```
const pi <- 3.14
```


