## Sumário
- [Variáveis](#variáveis)
  - [Tipos Básicos de Dados no Portugol](#Tipos-Básicos-de-Dados-no-Portugol)
  - [Inteiro](#Inteiro)
  - [Real](#Real)
  - [Cadeia](#Cadeia)
  - [Lógico](#Lógico)
- [Atribuição](#atribuição)
- [Entrada](#entrada)
- [Saída](#saída)
- [Operadores Comparativos](#Operadores-Comparativos)
  - [Principais Operadores Comparativos](#Principais-Operadores-Comparativos)
- [Operadores Lógicos](#Operadores-Lógicos)
  - [Principais Operadores Lógicos](#Principais-Operadores-Lógicos)
  - [Tabela Verdade dos Operadores Lógicos](#Tabela-Verdade-dos-Operadores-Lógicos)


# Variáveis
Variáveis são espaços na memória do computador destinados a armazenar valores que podem ser alterados durante a execução de um programa. Elas possuem um nome que serve para identificá-las e um tipo que define o tipo de dado que a variável pode armazenar. No Portugol temos os tipos: inteiro, real, cadeia e lógico.

[:arrow_up: Voltar ao início](#sumário)

## Tipos Básicos de Dados no Portugol

### Inteiro
O tipo inteiro é utilizado para armazenar números inteiros, ou seja, números sem parte decimal. Exemplos: -10, 0, 5, 100.

Exemplo de código:

```portugol
programa
{
    funcao inicio()
    {
        inteiro idade
        idade = 25
        escreva("A idade é: ", idade)
    }
}
````
[:arrow_up: Voltar ao início](#sumário)

### Real
O tipo real é utilizado para armazenar números com parte decimal. Exemplos: -10.5, 0.0, 3.14, 100.25.

Exemplo de código:

```portugol
programa
{
    funcao inicio()
    {
        real salario
        salario = 1500.75
        escreva("O salário é: ", salario)
    }
}
```
[:arrow_up: Voltar ao início](#sumário)

### Cadeia
O tipo cadeia é utilizado para armazenar sequências de caracteres, como palavras e frases. Exemplos: "Olá, Mundo!", "Portugol", "1234".

Exemplo de código:

```portugol
programa
{
    funcao inicio()
    {
        cadeia nome
        nome = "João"
        escreva("O nome é: ", nome)
    }
}
```
[:arrow_up: Voltar ao início](#sumário)

### Lógico
O tipo lógico é utilizado para armazenar valores booleanos, que podem ser verdadeiro ou falso. Este tipo é utilizado principalmente em estruturas de controle de fluxo, como condições e laços.

Exemplo de código:

```portugol
programa
{
    funcao inicio()
    {
        logico ativo
        ativo = verdadeiro
        escreva("O status ativo é: ", ativo)
    }
}
```
[:arrow_up: Voltar ao início](#sumário)

# Atribuição
A atribuição de valores é um dos conceitos fundamentais em programação. A atribuição é o processo pelo qual um valor é armazenado em uma variável. Em um algoritmo, isso é feito usando um operador de atribuição, que no Portugol Studio é o símbolo =. A atribuição de valores permite que variáveis sejam inicializadas ou atualizadas durante a execução do programa.

## Atribuição no Portugol Studio
No Portugol Studio, a atribuição é feita utilizando o operador = para definir ou alterar o valor de uma variável. A sintaxe básica para a atribuição é:

```portugol
variavel = valor
```
Aqui, variável é o nome da variável que receberá o valor, e valor é o valor que será atribuído a ela. O tipo do valor deve ser compatível com o tipo da variável.

Exemplos de Atribuição

**Inteiro**
```portugol
inteiro idade
idade = 25
```
Neste exemplo, uma variável do tipo inteiro chamada idade é declarada e recebe o valor 25.

**Real**
```portugol
real salario
salario = 1500.75
```
Aqui, uma variável do tipo real chamada salario é declarada e recebe o valor 1500.75.

**Cadeia**
```portugol
cadeia nome
nome = "João"
````
Neste exemplo, uma variável do tipo cadeia chamada nome é declarada e recebe o valor "João".

**Lógico**
```portugol
logico ativo
ativo = verdadeiro
```
Aqui, uma variável do tipo lógico chamada ativo é declarada e recebe o valor verdadeiro.

[:arrow_up: Voltar ao início](#sumário)

# Entrada
Entrada em **algoritmos** refere-se ao processo de fornecer dados ao programa para que ele possa processá-los e produzir resultados. As entradas podem vir de várias fontes, como o teclado, arquivos, sensores, ou outros dispositivos de entrada. Em programação, a entrada é crucial porque permite que os algoritmos sejam dinâmicos e interajam com o usuário ou outros sistemas.

[:arrow_up: Voltar ao início](#sumário)

# Saída
Saída em **algoritmos** refere-se ao processo de apresentar os resultados do processamento de dados para o usuário ou outro sistema. Em outras palavras, é como o programa comunica os resultados das operações realizadas com as entradas fornecidas. As saídas podem ser exibidas na tela, escritas em arquivos, enviadas para impressoras, ou transmitidas a outros dispositivos ou sistemas.

[:arrow_up: Voltar ao início](#sumário)

# Operadores Comparativos
Operadores comparativos são utilizados em programação para comparar dois valores e determinar a relação entre eles. Eles são essenciais em expressões lógicas, que são frequentemente usadas em estruturas condicionais e loops para controlar o fluxo do programa com base nos resultados das comparações. Os operadores comparativos retornam valores booleanos: verdadeiro ou falso.

## Principais Operadores Comparativos
1. **Igual a (==):** Verifica se dois valores são iguais.
2. **Diferente de (!=):** Verifica se dois valores são diferentes.
3. **Maior que (>):** Verifica se um valor é maior que o outro.
4. **Menor que (<):** Verifica se um valor é menor que o outro.
5. **Maior ou igual a (>=):** Verifica se um valor é maior ou igual ao outro.
6. **Menor ou igual a (<=):** Verifica se um valor é menor ou igual ao outro.

Os operadores comparativos são usados da seguinte forma:

- **==** para igual a
- **!=** para diferente de
- **\>** para maior que
- **<** para menor que
- **\>=** para maior ou igual a
- **<=** para menor ou igual a

[:arrow_up: Voltar ao início](#sumário)

# Operadores Lógicos
Operadores lógicos são usados em programação para realizar operações lógicas em valores booleanos (verdadeiro ou falso). Eles são fundamentais para a construção de expressões lógicas complexas, que podem ser usadas em estruturas condicionais e loops para controlar o fluxo do programa com base em múltiplas condições.

## Principais Operadores Lógicos
Os principais operadores lógicos incluem:

- **E (AND):** Retorna verdadeiro se ambas as condições forem verdadeiras.
- **OU (OR):** Retorna verdadeiro se pelo menos uma das condições for verdadeira.
- **NÃO (NOT):** Inverte o valor lógico, transformando verdadeiro em falso e vice-versa.

Os operadores lógicos são representados pelos seguintes símbolos:

- **e** para o operador lógico E.
- **ou** para o operador lógico OU.
- **nao** para o operador lógico NÃO.

[:arrow_up: Voltar ao início](#sumário)

## Tabela Verdade dos Operadores Lógicos

**Operador E (`e`)**

| A (verdadeiro) | B (verdadeiro) | A e B |
|----------------|----------------|-------|
| verdadeiro     | verdadeiro     | verdadeiro |
| verdadeiro     | falso          | falso      |
| falso          | verdadeiro     | falso      |
| falso          | falso          | falso      |

**Operador OU (`ou`)**

| A (verdadeiro) | B (verdadeiro) | A ou B |
|----------------|----------------|--------|
| verdadeiro     | verdadeiro     | verdadeiro |
| verdadeiro     | falso          | verdadeiro |
| falso          | verdadeiro     | verdadeiro |
| falso          | falso          | falso      |

**Operador NÃO (`nao`)**

| A (verdadeiro) | nao A |
|----------------|-------|
| verdadeiro     | falso |
| falso          | verdadeiro |

[:arrow_up: Voltar ao início](#sumário)