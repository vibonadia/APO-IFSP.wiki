# Comando de entrada

A maioria dos nossos programas recebem dados, manipulam eles e devolvem uma resposta para o usuário. Para receber dados do usuário devemos utilizar o comando **leia**. Este comando deve ser sempre utilizado em conjunto com uma variável, uma vez que o valor recebido do usuário deve ser armazendo em algum lugar, isto é, em uma variável.

# Comando de saída

Para que nossos programas possa mostrar algo para o usuário, como por exemplo uma mensagem, uma informação que calculou ou o valor de alguma variável, devemos utilizar o o comando **escreva**. 

# Usando os comandos de entrada e saída

O algoritmo a seguir recebe o nome de uma pessoa, armazena na variável `nome` e, em seguida, imprime uma mensagem de boas vindas.

```
inicio
    caracter: nome;
    escreva("Olá! Informe seu nome:")
    leia(nome)
    escreva("Bem-vindo(a)", nome)
fim
```
 
Ao executarmos o algoritmo acima fornecendo como entrada o nome "Maria", será impresso na tela a mensagem "Bem-vindo(a), Maria".