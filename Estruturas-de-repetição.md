Imagine que você precisa escrever um algoritmo que imprima a tabuada de um determinado número. Uma forma de realizar esta tarefa seria escrever 10 linhas de código imprimindo os valores da tabuada:

```
início
	inteiro: numero;
	leia(numero);
	escreva(numero * 1);
	escreva(numero * 2);
	escreva(numero * 3);
	escreva(numero * 4);
	escreva(numero * 5);
	escreva(numero * 6);
	escreva(numero * 7);
	escreva(numero * 8);
	escreva(numero * 9);
	escreva(numero * 10);
fim.
```
O exemplo anterior funciona, porém não é muito prático. Podemos resolver este problema da tabuada em poucas linhas de código usando **comandos de repetição**, também conhecidos por _loops_. Os loops permitem que um trecho do código seja repetido um certo número de vezes. Iremos estudas as seguintes estruturas de repetição: 

1. [Repetição com teste no início ](#repetição-com-teste-no-início)
2. [Repetição com teste no final](#repetição-com-teste-no-final)
3. [Repetição com variável de controle](#repetição-com-variável-de-controle)

# Repetição com teste no início 

> A estrutura de repetição com teste no início permite que um trecho de código seja executado diversas vezes, porém, **antes de cada execução** a estrutura verifica se é "permitido" executar o mesmo trecho de código. [1]

Esta estrutura possui a seguinte sintaxe:

```
enquanto <condição> faça:
    comando1;
    comando2;
    ...
fimenquanto;
```
No exemplo acima, enquanto a `<condição>` for verdadeira os comandos 1, 2, ... serão executados. É importante lembrar que todo laço de repetição deve ter um **ponto de parada​**, caso contrário, ele será executado eternamente! Para que o laço não execute eternamente, o bloco de sentenças precisa modificar o estado do sistema de forma a afetar justamente as características testadas na condição. Por exemplo, se eu vou executar um trecho de código cuja condição é: `enquanto contador <= 10 faça`, o valor da variável `contador` deve ser alterado dentro do trecho de código que é repetido.


## Exemplo de uso da estrutura de repetição com teste no início

Podemos reescrever nosso algoritmo da tabuada usando o comando de repetição com teste no início da seguinte forma:

```
início
    inteiro: numero, contador;
    contador = 1;
    leia(numero);
    enquanto contador <= 10 faça:
        escreva(numero * contador);
        contador = contador + 1;
    fimenquanto.
fim.
```


# Repetição com teste no final

A estrutura de repetição com teste no final é muito parecida com a estrutura vista anteriormente, porém ela sempre executa um trecho de código **ao menos uma vez**, e após a primeira execução avalia se o trecho de código deve ou não continuar a ser executado. Esta estrutura possui a seguinte sintaxe:

```
repita
    comando 1;
    comando 2;
    ...
até <condição>;
```
No exemplo acima, os comandos 1, 2, ... serão executados até que a `<condição>` se torne **verdadeira**.


## Exemplo de uso da estrutura de repetição com teste no final

Podemos reescrever nosso algoritmo da tabuada usando o comando com de repetição teste no final da seguinte forma:

```
início
    inteiro: numero, contador;
    contador = 1;

    leia(numero);
    repita
        escreva(numero * contador);
        contador = contador + 1;
    até (contador > 10); 
fim.
```


# Repetição com variável de controle

Nas estruturas de repetições anteriores, ocorrem casos em que é difícil determinar o número de vezes em que o bloco será executado. Sabemos que ele será executado **enquanto uma condição é satisfeita** ou **até que uma condição seja satisfeita**. Por exemplo, podemos executar um bloco que solicita a senha do usuário até que ele digite a senha corretamente. Quantas vezes esse bloco será executado? Não sabemos.

Ao contrário dessas estrututras a estrutura com variável de controle sempre **repete a execução um determinado bloco por um número de vezes predeterminado.** Esta estrutura possui a seguinte sintaxe:

```
para v de inicio até final passo p faça
   comando 1;
   comando 2;
   ...
fimpara;
```

No exemplo acima, `v` é a variável de controle, `inicio` é o valor inicial da variável v, `final` é o valor final da variável v e `p` é o passo de incremento da variável v.


## Exemplo de uso da estrutura de repetição com variável de controle

Podemos reescrever nosso algoritmo da tabuada usando este o comando de repetição com variável de controle da seguinte forma:

```
início
    inteiro: numero, i;
    leia(numero);
    para i de 1 até 10 passo 1 faça:
        escreva(numero * i);
    fimpara.
fim.
```


# Referências
1. Lógica de programação.  FORBELLONE, A. L.  3. ed. São Paulo: Prentice Hall, 2005.



