
# Exercícios de Revisão de Python — 6 a 10

## EXERCÍCIO DE REVISÃO 6 — Menu de conversão de temperaturas

Criar um programa em Python que apresente um menu com as seguintes opções:

1. Introduzir uma temperatura em graus Celsius
2. Converter a temperatura para Fahrenheit
3. Converter a temperatura para Kelvin
4. Verificar se a temperatura é positiva, negativa ou igual a zero
5. Sair

O programa deve verificar se o utilizador já introduziu uma temperatura antes de efetuar qualquer operação.

O programa só termina quando o utilizador selecionar a opção 5 (Sair).

**Fórmulas:**

- Fahrenheit = Celsius × 1.8 + 32
- Kelvin = Celsius + 273.15

## EXERCÍCIO DE REVISÃO 7 — Sequência numérica

Criar um programa em Python que solicite ao utilizador um número real e apresente os **12 números seguintes**, utilizando incrementos de 0.25.

No final, o programa deve apresentar:

- A soma de todos os números apresentados.
- O maior valor da sequência.
- O menor valor da sequência.

**Exemplo de output para o valor introduzido 2:**

```text
OUTPUT

2.25
2.5
2.75
3
...
4.75
5

Soma total = 43.5
Maior valor = 5
Menor valor = 2.25
```

## EXERCÍCIO DE REVISÃO 8 — Código de acesso

Criar um programa em Python que solicite ao utilizador a introdução de um código PIN de 4 dígitos.

O programa deve permitir um máximo de **4 tentativas** para introduzir o código correto.

- Se o código estiver correto, apresentar uma mensagem de acesso autorizado.
- Se o código estiver incorreto, informar o utilizador do número de tentativas restantes.
- Se forem esgotadas as 4 tentativas, apresentar uma mensagem a indicar que o acesso foi bloqueado.

**Exemplos de output:**

```text
OUTPUT

PIN incorreto. Restam 3 tentativas.

PIN correto. Acesso autorizado.

Acesso bloqueado. Esgotou as 4 tentativas.
```

## EXERCÍCIO DE REVISÃO 9 — Números perfeitos

Criar um programa em Python que solicite ao utilizador dois números inteiros positivos, que definem um intervalo.

O programa deve listar todos os **números perfeitos** existentes nesse intervalo.

Um número é considerado perfeito quando a soma dos seus divisores positivos, excluindo o próprio número, é igual ao número.

Por exemplo, o número 6 é perfeito porque:

1 + 2 + 3 = 6

O programa deve verificar se o primeiro número introduzido é inferior ao segundo.

**Exemplo de output para o intervalo de 1 a 30:**

```text
OUTPUT

Números perfeitos no intervalo:
6
28
```

## EXERCÍCIO DE REVISÃO 10 — Registo de idades

Criar um programa em Python que solicite ao utilizador a introdução sucessiva de idades.

O programa deve continuar a pedir idades até que seja introduzido o valor **-1**, que indica o fim da introdução de dados.

No final, deve apresentar:

- O número total de idades introduzidas.
- A média das idades.
- A quantidade de pessoas menores de 18 anos.
- A quantidade de pessoas com 18 anos ou mais.

O programa deve validar as idades introduzidas, não aceitando valores negativos, exceto -1.

Se o utilizador não introduzir nenhuma idade válida, deve apresentar uma mensagem adequada.

**Exemplo de output:**

```text
OUTPUT

Introduza uma idade: 15
Introduza uma idade: 20
Introduza uma idade: 17
Introduza uma idade: 30
Introduza uma idade: -1

Total de idades: 4
Média das idades: 20.5
Menores de 18 anos: 2
Maiores ou iguais a 18 anos: 2
```
