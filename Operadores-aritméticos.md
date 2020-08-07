Os operadores aritméticos são aqueles que nos permitem realizar como soma e subtração dentro do nosso código. Eles podem ser utilizados para realizar operações entre variáveis que são do tipo numérico, isto é, variáveis do tipo inteiro ou real. Podemos utilizar os seguintes operadores aritméticos em nossos algoritmos:

Operador    | Função                      |  Exemplos
----------- | --------------------------- | ----------
`+`         | soma                        | 2 + 3, x + 5
`-`         | subtração                   | x - y, x - 2
`* `        | multiplicação               | x * y, x * 3
`/`         | divisão                     | x / y, x / 3
`pot(x, y)` | potenciação (x elevado a y) | pot(2, 3)
`rad(x)`    | raciação (raiz quadrada)    | rad(9)
`mod`       | resto da divisão            | 9 mod 4 (resulta em 1)
`div`       | quociente da divisão        | 9 div 4 (resulta em 2)



## Exemplo

O algoritmo a seguir recebe como entrada as notas de duas provas, calcula a média simples entre elas e exibe o resultado para o usuáio.

```
inicio
    real: nota1, nota2, media;
    leia (nota1, nota2);
    media = (nota1 + nota2) / 2;
    escreva ("A média do aluno é: ", media);
fim

```


