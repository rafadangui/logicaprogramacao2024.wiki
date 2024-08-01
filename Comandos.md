## Sumário
- [Comandos](#comandos)
- [Comando de Saída](#comando-de-saída)
  - [Comando escreva no Portugol Studio](#comando-escreva-no-portugol-studio)
- [Comando de entrada](#comando-de-entrada)
  - [Comando leia no Portugol Studio](#Comando-leia-no-Portugol-Studio)
- [Estruturas Condicionais](#Estruturas-Condicionais)
  - [Tipos de Estruturas Condicionais](#Tipos-de-Estruturas-Condicionais)
  - [Comando se no Portugol Studio](#Comando-se-no-Portugol-Studio)

# Comandos
Comandos em **algoritmos** são instruções que dizem ao computador o que fazer. Eles formam a base da lógica de um programa e determinam a sequência de ações que o computador executa para alcançar um objetivo específico. Comandos podem incluir declarações de variáveis, atribuições, operações aritméticas, exibições de resultados, e controle de fluxo como loops e condicionais.

## Comando de saída
Comandos de saída em **algoritmos** são instruções que permitem exibir ou transmitir informações processadas pelo programa para o usuário ou outro sistema. Esses comandos são essenciais para fornecer feedback ao usuário, apresentando resultados de cálculos, mensagens de status, ou outros dados relevantes. As saídas podem ser exibidas na tela, gravadas em arquivos, ou enviadas a dispositivos externos.

### Comando ESCREVA no Portugol Studio
No Portugol Studio, o comando escreva é utilizado para exibir informações no console. Este comando pode imprimir textos, variáveis e resultados de expressões. A função escreva não adiciona automaticamente uma nova linha após a mensagem; para isso, é necessário incluir o caractere de nova linha (\n).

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

### Comando LEIA no Portugol Studio
No Portugol Studio, o comando leia é utilizado para ler dados fornecidos pelo usuário e armazená-los em variáveis. A função leia pausa a execução do programa até que o usuário digite o valor solicitado e pressione Enter. O valor digitado é então atribuído à variável especificada.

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

### Comando SE no Portugol Studio
No Portugol Studio, o comando se é usado para implementar estruturas condicionais. Ele permite executar um bloco de código apenas se uma condição especificada for verdadeira. Caso a condição seja falsa, o programa pode pular esse bloco de código ou executar um bloco alternativo usando o comando senao.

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