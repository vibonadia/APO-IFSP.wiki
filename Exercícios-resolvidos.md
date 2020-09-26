### Exercício
Faça um programa que leia uma quantidade indeterminada de pares de valores **[m, n]**, todos inteiros e positivos, um par de cada vez. Para cada par lido, o programa deve calcular e mostrar a soma de todos os números inteiros entre m e n (inclusive). O programa deve ser encerrado quando m for maior ou igual a n.


```
inicio 
	inteiro: m, n, i, soma;
	
	escreva("Informe os valores de M e N:");
	leia(m, n);
	
	enquanto m < n faça:
	
		soma <- 0;
		
		para i de m até n passo 1 faça:
			soma <- soma + i;
		fimpara;
		
		escreva("A soma dos valores no intervalo M e N é:", soma);
		
		escreva("Informe os valores de M e N:")
		leia(m, n);	
	
	fimenquanto;
fim.
```

### Exercício
Faça um programa que preencha dois vetores com cinco elementos numéricos cada um. Mostre o vetor resultante da intercalação dos dois vetores.

Versão 1:
```
inicio
	tipo V = vetor[0 ... 4] de inteiros; // definição do tipo vetor com 5 posições
	V: vetor1, vetor2; // declaração dos vetores 1 e 2
	
	tipo VR = vetor[0 ... 9] de inteiros; // definição do tipo vetor com 10 posições
	VR: vetorR; // declaração do vetor resultante	

	inteiro: i, j;

	// preencher o vetor 1
	para i de 0 até 4 passo 1 faça:
		leia(vetor1[i]);
	fimpara.
	
	
	// preencher o vetor 2
	para i de 0 até 4 passo 1 faça:
		leia(vetor2[i]);
	fimpara.	
	
	// intercalação
	j <- 0;
	para i de 0 até 4 passo 1 faça:
		vetorR[j] <- vetor1[i];
		j <- j + 1;
		
		vetorR[j] <- vetor2[i];
		j <- j + 1;
	fimpara.
	
	para i de 0 até 9 passo 1 faça:
		escreva(vetorR[i])
	fimpara;
fim.
```


Versão 2:

```
inicio
	tipo V = vetor[0 ... 4] de inteiros; // definição do tipo vetor com 5 posições
	V: vetor1, vetor2; // declaração dos vetores 1 e 2
	
	tipo VR = vetor[0 ... 9] de inteiros; // definição do tipo vetor com 10 posições
	VR: vetorR; // declaração do vetor resultante	

	inteiro: i, j;

	j <- 0;
	para i de 0 até 4 passo 1 faça:
		escreva("Informe um elemento para o vetor 1:")
		leia(vetor1[i]);
		
		escreva("Informe um elemento para o vetor 2:")
		leia(vetor2[i]);
		
		// faz a intercalação
		vetorR[j] <- vetor1[i];
		j <- j + 1;
		
		vetorR[j] <- vetor2[i];
		j <- j + 1;
	fimpara.
	
	para i de 0 até 9 passo 1 faça:
		escreva(vetorR[i])
	fimpara;
fim.
```