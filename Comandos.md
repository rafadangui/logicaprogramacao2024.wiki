## Sumário
- [Comandos](#comandos)
- [Comando de Saída](#comando-de-saída)
  - [Comando escreva em Portugol](#comando-escreva-em-Portugol)
- [Comando de entrada](#comando-de-entrada)
  - [Comando leia em Portugol](#Comando-leia-em-Portugol)
- [Estruturas Condicionais](#Estruturas-Condicionais)
  - [Tipos de Estruturas Condicionais](#Tipos-de-Estruturas-Condicionais)
  - [Comando SE em Portugol](#Comando-se-em-algoritmos)
  - [Comando SE-SENAO em Portugol](#Comando-SE-SENAO-em-Portugol)
  - [Comando SENAO-SE em Portugol](#Comando-SENAO-SE-em-Portugol)
- [Estruturas de Repetições](#Estruturas-de-Repetições)
  - [Comando PARA](#Comando-PARA)
  - [Comando FACA](#Comando-ENQUANTO)
  - [Comando FACA_ENQUANTO](#Comando-FACA_ENQUANTO)

# Comandos
Comandos em **algoritmos** são instruções que dizem ao computador o que fazer. Eles formam a base da lógica de um programa e determinam a sequência de ações que o computador executa para alcançar um objetivo específico. Comandos podem incluir declarações de variáveis, atribuições, operações aritméticas, exibições de resultados, e controle de fluxo como loops e condicionais.

## Comando de saída
Comandos de saída em **algoritmos** são instruções que permitem exibir ou transmitir informações processadas pelo programa para o usuário ou outro sistema. Esses comandos são essenciais para fornecer feedback ao usuário, apresentando resultados de cálculos, mensagens de status, ou outros dados relevantes. As saídas podem ser exibidas na tela, gravadas em arquivos, ou enviadas a dispositivos externos.

### Comando ESCREVA em Portugol
Em _Portugol_, o comando escreva é utilizado para exibir informações no console. Este comando pode imprimir textos, variáveis e resultados de expressões. A função escreva não adiciona automaticamente uma nova linha após a mensagem; para isso, é necessário incluir o caractere de nova linha (\n).

**Sintaxe do Comando escreva**
```portugol
escreva(valor1, valor2, ..., valorN)
```
**valor1, valor2, ..., valorN:** Valores que serão exibidos no console. Podem ser textos, variáveis, ou expressões.

**Exemplo Completo:**

A seguir, um exemplo completo que demonstra o uso do comando escreva no Portugol Studio:

```portugol
programa
{
    // Função principal do programa
    funcao inicio()
    {
        // Declaração de variáveis
        inteiro idade
        real salario
        cadeia nome
        logico ativo

        // Comando de entrada: leitura de valores fornecidos pelo usuário
        escreva("Digite a sua idade: ")
        leia(idade)  // Lê um valor inteiro e armazena na variável 'idade'
        
        escreva("Digite o seu salário: ")
        leia(salario)  // Lê um valor real e armazena na variável 'salario'
        
        escreva("Digite o seu nome: ")
        leia(nome)  // Lê uma cadeia de caracteres e armazena na variável 'nome'
        
        escreva("Digite o status ativo (verdadeiro ou falso): ")
        leia(ativo)  // Lê um valor lógico e armazena na variável 'ativo'

        // Comando de saída: exibição dos valores lidos
        escreva("A idade é: ", idade, "\n")
        escreva("O salário é: ", salario, "\n")
        escreva("O nome é: ", nome, "\n")
        escreva("O status ativo é: ", ativo, "\n")
    }
}
```
[:arrow_up: Voltar ao início](#sumário)

## Comando de entrada
Comandos de entrada em **algoritmos** são instruções que permitem ao usuário fornecer dados ao programa enquanto ele está em execução. Esses dados podem ser armazenados em variáveis para serem usados posteriormente no processamento do programa. Comandos de entrada são fundamentais para criar programas interativos que respondem às entradas dos usuários.

### Comando LEIA em Portugol
Em _Portugol_, o comando leia é utilizado para ler dados fornecidos pelo usuário e armazená-los em variáveis. A função leia pausa a execução do programa até que o usuário digite o valor solicitado e pressione Enter. O valor digitado é então atribuído à variável especificada.

**Sintaxe do Comando leia**
```portugol
leia(variavel)
```
**variavel:** Nome da variável onde o valor fornecido pelo usuário será armazenado. O tipo de dado digitado pelo usuário deve ser compatível com o tipo da variável.

**Exemplo Completo:**

A seguir, um exemplo completo que demonstra o uso do comando leia no Portugol Studio:

```portugol
programa
{
    // Função principal do programa
    funcao inicio()
    {
        // Declaração de variáveis
        inteiro idade
        real salario
        cadeia nome
        logico ativo

        // Comando de entrada: leitura de valores fornecidos pelo usuário
        escreva("Digite a sua idade: ")
        leia(idade)  // Lê um valor inteiro e armazena na variável 'idade'
        
        escreva("Digite o seu salário: ")
        leia(salario)  // Lê um valor real e armazena na variável 'salario'
        
        escreva("Digite o seu nome: ")
        leia(nome)  // Lê uma cadeia de caracteres e armazena na variável 'nome'
        
        escreva("Digite o status ativo (verdadeiro ou falso): ")
        leia(ativo)  // Lê um valor lógico e armazena na variável 'ativo'

        // Comando de saída: exibição dos valores lidos
        escreva("A idade é: ", idade, "\n")
        escreva("O salário é: ", salario, "\n")
        escreva("O nome é: ", nome, "\n")
        escreva("O status ativo é: ", ativo, "\n")
    }
}
```
[:arrow_up: Voltar ao início](#sumário)

## Estruturas Condicionais
Estruturas condicionais são construções em **algoritmos** que permitem a execução de diferentes blocos de código com base na avaliação de uma ou mais condições. Elas são fundamentais para a tomada de decisões nos programas, possibilitando que o fluxo de execução varie conforme valores específicos ou estados de variáveis. Em outras palavras, estruturas condicionais permitem que um programa responda de maneira adequada a diferentes situações.

Ilustração de algoritmo sem estrutura condicionais

![image](https://github.com/user-attachments/assets/ca5a4437-1bd0-45fc-8198-192090e1ef6f)

Ilustração de algoritmo com estrutura condicionais

![image](https://github.com/user-attachments/assets/5097d075-531e-4e11-bcce-bf06e5ea0242)


### Tipos de Estruturas Condicionais
As estruturas condicionais mais comuns incluem:

- **Se:** Executa um bloco de código se uma condição for verdadeira.
- **Se-Senao:** Executa um bloco de código se uma condição for verdadeira e outro bloco se for falsa.
- **Senao Se:** Permite testar múltiplas condições em sequência.
- **Escolha**: Seleciona um bloco de código para ser executado entre várias opções com base no valor de uma variável.

### Comando SE em Portugol
O comando se é usado para implementar estruturas condicionais. Ele permite executar um bloco de código apenas se uma condição especificada for verdadeira. Caso a condição seja falsa, o programa pode pular esse bloco de código ou executar um bloco alternativo usando o comando senao.

**Sintaxe do Comando se:**
```portugol
se (condicao) {
    // Bloco de código a ser executado se a condição for verdadeira
}
```
**condicao:** Uma expressão lógica que será avaliada. Se a expressão for verdadeira, o bloco de código dentro do se será executado. Se for falsa, o bloco de código dentro do senao (se existir) será executado.

**Exemplo Completo:**

```portugol
programa
{
    // Função principal do programa
    funcao inicio()
    {
        // Declaração de variáveis
        inteiro idade

        // Comando de entrada: leitura de valores fornecidos pelo usuário
        escreva("Digite a sua idade: ")
        leia(idade)  // Lê um valor inteiro e armazena na variável 'idade'

        // Comando condicional: verifica se a pessoa é maior de idade
        se (idade >= 18) {
            escreva("Você é maior de idade.\n")
        }
    }
}
```

[:arrow_up: Voltar ao início](#sumário)

### Comando SE-SENAO em Portugol
O comando ```se-senao``` em **algoritmos** é uma estrutura de controle de fluxo condicional. Ele permite que o programa execute diferentes blocos de código com base na avaliação de uma condição. O comando ```se``` verifica se uma condição é **verdadeira** e, se for, executa um bloco de código. Se a condição for **falsa**, o comando ```senao``` pode ser usado para executar um bloco de código alternativo.

**Sintaxe do Comando se-senao:**
```portugol
se (condicao) {
    // Bloco de código executado se a condição for verdadeira
} senao {
    // Bloco de código executado se a condição for falsa
}
```

**Explicação:**
- **se (condicao):** Avalia uma expressão condicional. Se a condição for verdadeira (verdadeiro), o bloco de código dentro das chaves {} será executado.
- **senao:** É opcional e define um bloco de código alternativo que será executado se a condição for falsa (falso).

**Exemplo:**

```portugol
programa
{
    funcao inicio()
    {
        inteiro numero
        
        escreva("Digite um número inteiro: ")
        leia(numero)
        
        se ((numero % 2) == 0) {
            escreva("O número ", numero, " é par.\n")
        } senao {
            escreva("O número ", numero, " é ímpar.\n")
        }
    }
}
```

[:arrow_up: Voltar ao início](#sumário)

### Comando SENAO-SE em Portugol
O comando ```senao se``` em **algoritmos** é uma extensão da estrutura condicional ```se-senao```, que permite avaliar múltiplas condições em sequência. É usado para verificar diversas condições de forma ordenada e executar o bloco de código correspondente à primeira condição **verdadeira** encontrada.

**Sintaxe do Comando senao-se:**
```portugol
se (condicao1) {
    // Bloco de código executado se a condição 1 for verdadeira
} senao se (condicao2) {
    // Bloco de código executado se a condição 2 for verdadeira
} senao {
    // Bloco de código executado se todas as condições anteriores forem falsas
}
```

**Explicação:**
- **se (condicao1):** Avalia a primeira expressão condicional. Se a condição for verdadeira, executa o bloco de código associado.
- **senao se (condicao2):** Se a primeira condição for falsa, avalia a segunda expressão condicional. Se a segunda condição for verdadeira, executa o bloco de código associado.
- **senao:** Opcional, define um bloco de código que será executado se todas as condições anteriores forem falsas.

**Exemplo:**
```portugol
programa
{
    funcao inicio()
    {
        real temperatura
        
        escreva("Digite a temperatura em graus Celsius: ")
        leia(temperatura)
        
        se (temperatura >= 37.5) {
            escreva("A pessoa está com febre.\n")
        } senao se (temperatura >= 36.0) {
            escreva("A temperatura está normal.\n")
        } senao {
            escreva("A pessoa está com hipotermia.\n")
        }
    }
}
```
[:arrow_up: Voltar ao início](#sumário)

# Estruturas de Repetições

**Estrutura de Repetição** é um bloco de código que permite a execução contínua de uma sequência de comandos, repetidamente, até que uma condição específica de término seja atendida.

Independentemente do tipo de estrutura de repetição utilizada, quatro elementos fundamentais estão sempre presentes:

- **Inicialização:** Define o valor inicial das variáveis envolvidas na repetição, preparando o ambiente para a primeira execução.
- **Condição:** Uma expressão lógica que é avaliada a cada iteração. Se verdadeira, o bloco de instruções continua a ser executado; caso contrário, o ciclo é interrompido.
- **Corpo:** Conjunto de comandos que será executado a cada repetição.
- **Iteração/Atualização:** Ação executada ao final de cada ciclo, responsável por modificar o estado da repetição, geralmente atualizando uma variável, permitindo que o ciclo avance.

## Comando PARA
**Estrutura de Repetição - PARA:** É utilizada quando o número de repetições é conhecido previamente, durante a elaboração do algoritmo, ou quando pode ser determinado de forma clara no momento da execução.
exemplo no portugol

Sintaxe no Portugol:
```portugol
   para ( <inicialização>  ;  <condição>  ;  <atualização> )
   {
	Bloco de comandos
   }
```
- **Inicialização:** Executado somente uma vez, na entrada do bloco.
- **Condição:** Testado a cada repetição, se a condição for verdadeira executa o bloco de comandos, se for falsa, o bloco não é executado.
- **Atualização:** executado ao final do bloco de comandos.

Exemplo de algoritmo que escreve uma lista de três números na tela. 
```portugol 
programa 
{
	funcao inicio() 
	{
		inteiro contador
		para (contador = 1; contador <= 3; contador++) 
		{
			escreva (contador, "\n")
		}
	}
}
```

[:arrow_up: Voltar ao início](#sumário)

## Comando ENQUANTO
* A estrutura de repetição **ENQUANTO** é recomendada quando o número de repetições é desconhecido e depende de uma condição específica para ser interrompida. Essa condição funciona como uma "chave" (um teste ou flag) que controla o fim da repetição.  
* Na estrutura **ENQUANTO**, a condição é avaliada no início de cada ciclo, e o bloco de comandos só é executado se a condição for **verdadeira**.

Exemplo em Portugol:

```portugol
programa
{
	
	funcao inicio()
	{
		
	inteiro contador= 1
	
	enquanto (contador <= 5){
	 escreva("Contagem: ", contador, "\n")
    		contador = contador + 1	
    		
	}
   
   }
}
```

Explicação para entender o Exemplo:  
* Neste exemplo, o programa usa a estrutura **ENQUANTO** para imprimir uma contagem de 1 a 5.
* A variável `contador` inicia com o valor 1, e a cada repetição o valor é incrementado em 1.
* Quando `contador` chega a 6, a condição `(contador <= 5)` se torna falsa e a repetição é interrompida.


[:arrow_up: Voltar ao início](#sumário)
## Comando FACA_ENQUANTO