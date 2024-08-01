## Sumário
- [Variáveis](#variáveis)
- [Tipos Básicos de Dados no Portugol](#Tipos-Básicos-de-Dados-no-Portugol)
- [Inteiro](#Inteiro)
- [Real](#Real)
- [Cadeia](#Cadeia)
- [Lógico](#Lógico)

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