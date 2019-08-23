# Introdução
[Wiki](https://www.notion.so/reisnobre/Wiki-0140e9c31b694a27ae8dd1386d157170)
> _Um compilador é um programa de sistema que traduz um programa descrito em uma linguagem de alto nível para um programa equivalente em código de máquina para um processador. Em geral, um compilador não produz diretamente o código de máquina mas sim um programa em linguagem simbólica (assembly) semanticamente equivalente ao programa em linguagem de alto nível. O programa em linguagem simbólica é então traduzido para o programa em linguagem de máquina através de montadores._

# Linguagem
A linguagem utilizada para a construção desse [projeto](https://github.com/raispbizerra/compiladores/wiki#projeto) é **Python3**, uma linguagem de programação de alto nível, interpretada, de script, imperativa, orientada a objetos, funcional, de tipagem dinâmica e forte. Como requisitado, apresentaremos [definições](https://github.com/raispbizerra/compiladores/wiki#definições) da sintaxe como: 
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

# Projeto
A proposta desse projeto é construir um compilador com base na [linguagem](https://github.com/raispbizerra/compiladores/wiki#linguagem) previamente escolhida. O [projeto](https://github.com/cet058/2019.1/wiki#detalhes-do-projeto) se subdividirá em 3 partes:
1. [Análisador Léxico](https://github.com/raispbizerra/compiladores/wiki#analisador-léxico)
2. [Análisador Sintático](https://github.com/raispbizerra/compiladores/wiki#analisador-sintático)
3. [Análisador Semântico](https://github.com/raispbizerra/compiladores/wiki#analisador-semântico)

## **Analisador Léxico**

Conforme descrito na *[Wiki](https://github.com/cet058/2019.1/wiki#analisador-l%C3%A9xico-entrega-2404)* do da disciplina, o nosso [arquivo flex](https://github.com/raispbizerra/compiladores/blob/rai/parte1/src/flex.l) define os lexemas e extrai os tokens de um [arquivo de entrada](https://github.com/raispbizerra/compiladores/blob/rai/parte1/experimentos/in2.py) *".py"*.

A analise léxica realiza a leitura do código inserido e cria símbolos léxicos `lexical tokens` que podem ser manipulados por um parser. Também chamado de scanner ele realiza a varredura caractere a caractere e cria os tokens.

Esses tokens, com o uso do flex, são criados através de uma expressão regular, conforme exemplo abaixo: 
```flex
CHARACTER       [a-zA-Z]
NUMBERS         [0-9]
ID              ({CHARACTER}|_)+({CHARACTER}|{NUMBERS}|_)*
```
Para o exemplo acima, temos a definição de um `CHARACTER`, um `NUMBER` e a partir desses blocos base, podemos criar elementos mais complexos como um identificador, definido pelo token `ID`.

O token `ID` diz que um identificador deve ter seu inicio como um `CHARACTER` no mínimo e após isso o `ID` pode conter qualquer número de `CHARACTER` ou `NUMBER`.

## **Analisador Sintático**

Temos como nosso analisador sintático a ferramenta `BISON`, que em junto ao `FLEX` realiza esse processo através do método `Look-Ahead-Left-Right`.

Outras opções utilizadas, principalmente por linguages ais antigas são as ferramentas `Lex` e `Yacc`.

O trabalho do `BISON` é realizar a analise de um conjunto de tokens gerados pelo `FLEX` e verificar se sua estrutura gramatical está de acordo com uma determinada **gramática formal**.

Essa analise, gera uma estrutura de dados, normalmente uma árvore, que captura a hierarquia implícita dessa entrada.
```
3+5*8
```
```
<Integer , 3 > 
<Mathematical operator , + > 
<Integer , 5 > 
<Mathematical operator , * > 
<Integer , 8 >

```
```
[exp[3][+][factor[5][*][8]
```

![Arvore](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/3c293478-eb37-4906-a331-e142a5ad8108/tree.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=ASIAT73L2G45GKKCGMLE%2F20190823%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20190823T143111Z&X-Amz-Expires=86400&X-Amz-Security-Token=AgoJb3JpZ2luX2VjEFQaCXVzLXdlc3QtMiJHMEUCIQD6DyxvmI0I3Yc5DWZVEbVfPZ5jFChWJ2gt0oUl4mXa%2FQIgLrFaFPojpTKl9LbjoPOrAOGSD0hhoUnNez%2B9lCM9kgQq4wMI7f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgwyNzQ1NjcxNDkzNzAiDC0HPdfb9iIgXvKRvyq3A%2B9ErB7OA4Z0KcBRHMEJGGs9kFCLTJx3mu6NcZ5lkciGq4JmYZ2mlNDceUEWK4ShB%2BWNUTHYOAyyGTFwWmgv0MnLi%2BJWpIgNW8tifPSrnw6THMioK3uri1odgWWc2fHjByAGy9Y9mvT0tg7aqF%2Bgb4LqhuUqxZKWVOPWJ1kuekKUkMeZZilLJ9nPKMAOJvHYkQ32qnr7KlPTYaUTL2X0zSN457EwBc8hNzdAlF1ABvgeBhk35SjL75wLScA3d%2BkflLEJq8b0WaKlUdD8yG%2FBl7jfki5N1shV79VEDCiWA2F5ysXypcm2heAwfUxjjXIFGwBM0HSmPj24Yi%2FSUaZ3oBjydvgsjKY43gFHiO81K1N%2FGC65c1Y%2FAP5qTklJzHuGkL13z4w2%2BxUbPdzo4TIn240mWf6rSngu6SM474rMCOc0zk%2B%2FfAYPDIhVUwppjv8WyBH74yoItJ67FtfGgTZthvw8Wiw0eLhA610gESjz5gg0cKGyppxox%2ByoEOGxlqSBQkRdwD%2FjGmRPv8sZxcBJPZXwVOVFZSJx1FvJrXsRoTPbMdjFM4m%2F5dWr51MHCOpVu4mQo9OoDhQw7Z7%2F6gU6tAGjPbzqAkLAY6%2F%2Bmqu6%2BJNrrgGen9Tsz5FO8bN%2FWW6WaOIYLXGSspbqQq6qs8LYJChkf%2B%2BIIPKekmV1uJu9TEqUjb61%2BHSp%2BR0h6lA7RkP93mmhIYIUTVbLndWO6rSwAmmvhqPfngcshpEcn%2BtOFmfT2Lrp029qH7T9aorK%2B4muhPvSA9Hf2l3CP%2BKN1Vdqibb4ZvbBNCyymDYvgexIxSBSPgFh%2FoeFYSpsAilp9u%2Fuh81suuo%3D&X-Amz-Signature=3ecb72b73d09a74008e16278eaee0a841d688cf4e26eb9512fbafa02d611148c&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D"tree.png")

