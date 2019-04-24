# Introdução
> _Um compilador é um programa de sistema que traduz um programa descrito em uma linguagem de alto nível para um programa equivalente em código de máquina para um processador. Em geral, um compilador não produz diretamente o código de máquina mas sim um programa em linguagem simbólica (assembly) semanticamente equivalente ao programa em linguagem de alto nível. O programa em linguagem simbólica é então traduzido para o programa em linguagem de máquina através de montadores._

A proposta desse projeto é construir um compilador com base em uma [linguagem](https://github.com/raispbizerra/compiladores/wiki#linguagem)
 previamente escolhida.

# Linguagem
A linguagem utilizada para a construção desse projeto é **Python3**, uma linguagem de programação de alto nível, interpretada, de script, imperativa, orientada a objetos, funcional, de tipagem dinâmica e forte. Como requisitado, apresentaremos [definições](https://github.com/raispbizerra/compiladores/wiki#definições) da sintaxe como: 
* [Tipos de dados](https://github.com/raispbizerra/compiladores/wiki#tipos-de-dados);
* [Atribuição](https://github.com/raispbizerra/compiladores/wiki#atribuição);
* [Operadores aritméticos](https://github.com/raispbizerra/compiladores/wiki#operadores-aritméticos);
* [Operadores relacionais e lógicos](https://github.com/raispbizerra/compiladores/wiki#operadores-relacionais-e-lógicos);
* [Estruturas condicionais](https://github.com/raispbizerra/compiladores/wiki#estruturas-condicionais);
* [Estruturas de repetição](https://github.com/raispbizerra/compiladores/wiki#estruturas-de-repetição);
* [Métodos](https://github.com/raispbizerra/compiladores/wiki#métodos).

## Definições
### Tipos de dados

```python
1                    # int
1.2 ou 1. ou .1      # float
'python' ou "python" # str
[1, 2, 3]            # list
(1, 2, 3)            # tuple
{'key' : value}      # dict
```
### Atribuição
```python
a = 1                   # Atribuição de valor a uma variável
a, b, c = 1, '2', -3.75 # Atribuição de valores a várias variáveis
```
### Operadores aritméticos
```python
a = 1 + 2   # Soma
b = 1 - 2   # Subtração
c = 1 * 2   # Multiplicação
d = 1 / 2   # Divisão
e = 1 ** 2  # Potenciação
f = 1 // 2  # Divisão inteira
g = 1 % 2   # Resto
```
### Operadores relacionais e lógicos
```python
a  == b  # Igualdade
a  != b  # Diferença
a  >  b  # Maior que
a  <  b  # Menor que
a  >= b  # Maior ou igual
a  <= b  # Menor ou igual
a  or b  # Ou
a and b  # E
not   a  # Negação
```
### Estruturas condicionais
```python
if a > b:      # Se
   print("Do this if a > b")
elif a == b:   # Senão se
   print("Do this if a == b")
else:          # Senão
   print("Do this if a < b")
```
### Estruturas de repetição
```python
nums = [1, 2, 3, 4, 5]

# for
for n in nums:
   print(n)

for i, n in enumerate(nums):
   print(i, n)

for i in range(len(nums)):
   print(nums[i])

# while
i = 0
while i < len(nums):
   print(num[i])
   i = i + 1
```
### Métodos
```python
def method(arg1, arg2): # Definição de método
   print("TO-DO")
   return
```