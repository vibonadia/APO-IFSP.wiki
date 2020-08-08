Imagine que você precisa escrever um algoritmo que imprima a tabuada de um determinado número. Uma forma de realizar esta tarefa seria escrever 10 linhas de código imprimindo os valores da tabuada:

```
início
	inteiro: numero;
	leia(numero);
	escreva(numero * 1) 
	escreva(numero * 2)
	escreva(numero * 3)
	escreva(numero * 4)
	escreva(numero * 5)
	escreva(numero * 6)
	escreva(numero * 7)
	escreva(numero * 8)
	escreva(numero * 9)
	escreva(numero * 10)
fim.
```
O exemplo anterior funciona, porém não é muito prático. Podemos resolver este problema da tabuada em poucas linhas de código usando **comandos de repetição**, também são conhecidos por _loops_. Os loops permitem que um certo trecho do código seja repetido um certo número de vezes.  

# Repetição com teste no início

> A estrutura de repetição com teste no início permite que um trecho de código seja executado diversas vezes, porém, **antes de cada execução** a estrutura verifica se é "permitido" executar o mesmo trecho de código. [1]

Esta estrutura possui a seguinte sintaxe:

```
enquanto <condição> faça
    comando1;
    comando2;
    … 
fimenquanto;
```
No exemplo acima, enquanto a `<condição>` for verdadeira os comandos 1, 2, ... serão executados. É importante lembrar que todo laço de repetição deve ter um ponto de parada​, caso contrário, ele será executado eternamente. Para que o laço não execute eternamente, o bloco de sentenças precisa modificar o estado do sistema de forma a afetar justamente as características testadas na condição. Por exemplo, se eu vou executar um trecho de código cuja condição é: `enquanto contador <= 10 faça`, o valor da variável `contador` deve ser alterado dentro do trecho que é repetido.

Podemos reescrever nosso algoritmo da tabuada usando comandos de repetição da seguinte forma:

```
início
    inteiro: numero, contador;
    contador = 1;
    leia(numero);
    enquanto contador <= 10 faça:
        escreva(numero * contador)
        contador = contador + 1;
    fimpara.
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
No exemplo acima, os comandos 1, 2, ... serão executados até que `<condição>` se torne **verdadeira**.

Podemos reescrever nosso algoritmo da tabuada usando este comando da seguinte forma:

```
início
    inteiro: numero, contador;
    contador = 1;

    leia(numero);
    repita
    escreva(numero * contador)
        contador = contador + 1;
    até (contador > 10); 
fim.
```



# Repetição com variável de controle

# Referências
1. Lógica de programação.  FORBELLONE, A. L.  3. ed. São Paulo: Prentice Hall, 2005.



