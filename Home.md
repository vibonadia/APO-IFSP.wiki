# Sobre a disciplina

A disciplina permite o desenvolvimento do raciocínio lógico por meio do formalismo de linguagem de programação e abordando os princípios da representação e manipulação da informação.

# Conteúdo programático
* Representações de algoritmos em diagrama de bloco e português estruturado.
* Tipos de Dados Básicos.
* Identificadores.
* Operadores Aritméticos, Relacionais e Lógicos.
* Expressões Lógicas e Aritméticas.# 
* Programação sequencial. 
* Instruções de seleção (desvios).
* Instruções de repetição (laços).
* Variáveis Compostas Homogêneas (unidimensionais e bidimensionais).
* Introdução à programação modular (procedimentos, funções e passagem de parâmetros).

# O que é um algoritmo

Um algoritmo nada mais é que uma "receita" que permite resolver um dado problema. Podemos representar um algoritmo de diversas formas, como por exemplo:
* **Descrição Narrativa:** A solução é escrita em linguagem natural.
* **Fluxograma:** A solução é expressa por símbolos gráficos 
* **Pseudocódigo ou Portugol:** A solução é expressa por meio de regras pré-definidas.

Nesta disciplina iremos estudar conceitos de programação e representaremos os algoritmos através de **Pseudocódigo** (seguiremos a sintaxe apresentada no livro "_Lógica de Programação_" dos autores André Luiz Villar Forbellone e Henri Frederico Eberspacher) ou **fluxogramas**.

## Exemplo de algoritmo escrito em pseudocódigo

Suponha que desejamos receber dois números do usário, multiplicar os números e exibir o resultado. Podemos escrever um algoritmo em pseudocódigo para este problema da seguinte forma:

```
inicio
    inteiro: n1, n2, multiplicacao;
    escreva (“Digite dois números”)
    leia (n1, n2)
    multiplicacao ← n1 * n2
    escreva (“Multiplicação = ”, multiplicacao)
fim
```

## Exemplo de algoritmo representado por fluxogramas

Suponha que desejamos escrever um algoritmos para resolver o mesmo problema apresentado anteriormente, porém utilizando um fluxograma. Nosso algoritmo poderia ser representado da seguinte forma:

![Exemplo de algoritmo representado por fluxograma](https://github.com/vibonadia/APO-IFSP/blob/master/Imagens/exemplo-fluxograma.png)