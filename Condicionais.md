# Condicional SE

> _**Se** eu estiver com bastante tempo livre no sábado, irei assistir "Senhor dos Anéis"_

Assim como no nosso cotidiano nós avaliamos uma **condição** e, com base na resposta da nossa avaliação tomamos decisões, muitas vezes nossos algoritmos também precisam tomar decisões e com base nelas decidir se um determinado trecho de código deve ou não ser executado. 

Por exemplo, suponha que desejamos criar uma algoritmo que calcula a média de uma aluno e imprime a mensagem "Aprovado",caso a média seja maior ou igual a 6, ou a mensagem "Reprovado", caso a média seja menor que 6. Para fazer isso, nosso algoritmo deverá calcular a média e verificar **se** a média calculada é maior ou igual a 6 ou menor para decidir qual mensagem imprimir.

Para escrever trechos de códigos que tomam decisões, iremos utilizar o comando **se**. Para usar escrever um trecho de código que toma uma decisão com base em uma condição, devemos escrever a palavra `se` seguida da condição que deve ser avaliada, juntamente com a palavra `então`. Ao executarmos nosso algoritmo, caso a condição analisada seja verdadeira, então as linhas que antecedem a palavra `fimse` serão executadas. Caso contrário, não serão executadas.

```
se <condição> então
    inicio
    <comando 1>
    ...
    fim
fimse;
```
No exemplo acima, `<condição>` é uma **expressão lógica** que, quando inspecionada, pode gerar um resultado falso ou verdadeiro. Uma expressão lógica, por sua vez, é aquela cujos operadores são **relacionais** ou **lógicos**.

## Operadores relacionais

Os operadores relacionais comparam dois valores do mesmo tipo e retornam verdadeiro ou falso.

Operador    | Função         |  Exemplos
----------- | ---------------| ----------
`=`         | igual a        | x = y, 2 = 3
`<>`        | diferente de   | x <> y, x <> 2
`>`         | maior          | x > y, x > 3
`>=`        |maior ou igual  | x >= y, x >= 3
`<`         | menor          | x < y, x < 3
`<=`        | menor ou igual | x <= y, x <= 3

## Operadores lógicos

Os operadores lógicos nos permitem tomar decisões sobre uma combinação de expressões lógicas. Por exemplo: para determinar se um aluno foi aprovado é preciso que o aluno tenha nota maior ou igual a 6 **e** frequência maior ou igual a 75%.
Existem três operadores lógicos básicos: **e**, **ou**, **não**.

Operador    | Função                                                              |  Exemplos
----------- | --------------------------------------------------------------------| -------------------------------------
`e`         | Retorna verdadeiro quando ambas expressões são verdadeiras.         | (media >= 6) **e** (frequencia >= 75)
`ou`        | Retorna verdadeiro quando ao menos uma das expressões é verdadeira. | (media < 6) **ou** (frequencia < 75)
`não`       | Retorna verdadeiro quando a expressão é falsa e vice-versa          | **não** (frequencia >= 75)


## Exemplo de uso do comando se

O algoritmo abaixo recebe como entrada a nota final e a frequência de um aluno e verifica se ele foi aprovado. Caso o aluno tenha sido aprovado, o algoritmo imprime a mensagem "Parabéns!!". Para um aluno ser aprovado sua nota final deve ser maior ou igual a 6 e sua frequência maior ou igual a 75%.

```
inicio
    real: nota;
    inteiro: frequencia;
    escreva(“informe a nota a porcentagem de frequência: ”);
    leia (nota, frequencia);
    se ( (nota >= 6) e (frequencia >= 75)) então
        escreva (“aluno aprovado!!”);
    fimse;
fim
```

# Condicional SE...SENÃO

> _**Se** eu estiver com bastante tempo livre no sábado, irei assistir "Senhor dos Anéis", **senão** irei assistir apenas um episódio de "Brooklyn 99"_

As vezes temos situações em que duas alternativas dependem de uma mesma condição. Se a condição for verdadeira fazemos uma coisa e, se a condição for falsa, fazemos outra coisa. Podemos espressar esse tipo de tomada de decisão em nossos algoritmos utilizando o comando **senão**:

```
se <condição> então
    //comandos que serão executados quando a condição for verdadeira.
    inicio
        <comando 1> 
    ...
    fim
senão
    //comandos que serão executados quando a condição for falsa.
    inicio
    <comando 1>
    ... 
    fim
fimse;
``` 


## Exemplo de uso do comando se...senão

O algoritmo abaixo recebe como entrada a nota de um aluno e verifica se ele foi aprovado. Caso o aluno tenha sido aprovado, o algoritmo imprime a mensagem "Parabéns!!", caso contrário, imprime a mensagem "Aluno reprovado!".

```
inicio
    real: nota;
    escreva(“informe a nota: ”);
    leia (nota);
    se ( nota >= 6 ) então
        escreva ("Parabéns!!");
    senão
        escreva ("Aluno reprovado!");
    fimse;
fim

```

# Seleção de múltipla escolha

> Se amanhã o tempo estiver chuvoso, vou ficar em casa. Se estiver ensolarado, irei dar uma volta no parque. Se estiver nublado, irei dar uma volta pelo bairro.

As vezes temos um conjunto de valores discretos que precisam ser testados e ações diferentes são associadas a esses valores. Por exemplo, como escrever um algoritmo que determina se uma letra do alfabeto é vogal ou consoante? Podemos escrever esse algoritmo usando se...senão? Sim. Porém o comando de múltipla escolha, representado pela palavra **escolha**, nos fornece uma sintaxe mais simples. Este comando avalia o conteúdo de uma variável e, caso o conteúdo corresponda a alguma opção listada após a palavra-chave `caso`, então os comandos correspondentes a esta opção são executados. Além de especificar possíveis valores que a variável pode assumir, também é possível especificar um conjunto de comandos que serão executados quando a variável não corresponde a nenhum dos valores fornecidos. Para isso usamos a palavra-chave `caso contrário`  .

```
escolha x
    caso <opção 1>: <comando 1>;
    caso <opção 2>: <comando 2>;
    caso <opção 3>: <comando 3>;
    caso contrário: <comando 4>;
fimescolha;
```

No exemplo acima, caso o conteúdo da variável `x` seja igual ao valor` <opção 1>`, então o `<comando 1>` será executado; caso contrário os outros casos serão inspecionados até que uma igualdade seja encontrada ou terminarem os casos. 

## Exemplo de uso do comando escolha

O algoritmo a seguir recebe como entrada um número e exibe o dia correspondente da semana (por exemplo: 1-Domingo, 2- Segunda, etc). Se o usuário informa um valor inválido o programa exibe a mensagem "valor inválido".

```
inicio
    inteiro: dia;
    escreva (“informe um número de 1 até 7”);
    leia(dia);
    escolha dia
        caso 1: escreva ("domingo");
        caso 2: escreva ("segunda-feira");
        caso 3: escreva ("terça-feira");
        caso 4: escreva ("quarta-feira");
        caso 5: escreva ("quinta-feira");
        caso 6: escreva ("sexta-feira");
        caso 7: escreva ("sábado");
        caso contrário: escreva ("valor inválido");
    fimescolha;
fim.
```

