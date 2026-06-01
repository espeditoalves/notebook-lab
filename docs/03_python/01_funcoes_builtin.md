# Funções Built-in do Python

O Python possui um conjunto de **funções built-in** que estão sempre disponíveis — sem necessidade de importação. Este documento lista as principais com uma breve descrição.

---

## Sumário

- [Referência Completa (A–Z)](#referência-completa-az)
- [Funções de Alta Ordem](#funções-de-alta-ordem)
- [Aplicação Prática](#aplicação-prática)

---

## Referência Completa (A–Z)

| Função | Descrição |
|---|---|
| `abs(x)` | Retorna o valor absoluto de um número |
| `all(iterable)` | `True` se **todos** os elementos forem verdadeiros (ou iterável vazio) |
| `any(iterable)` | `True` se **algum** elemento for verdadeiro |
| `ascii(object)` | Representação imprimível do objeto, escapando caracteres não-ASCII |
| `bin(x)` | Converte inteiro para string binária (prefixo `0b`) |
| `bool(x)` | Retorna um valor booleano (`True` ou `False`) |
| `bytearray(source)` | Retorna um vetor de bytes **mutável** |
| `bytes(source)` | Retorna um objeto de bytes **imutável** |
| `callable(object)` | Verifica se o objeto pode ser chamado como função |
| `chr(i)` | Retorna o caractere Unicode cujo código é `i` |
| `complex(real, imag)` | Retorna um número complexo |
| `delattr(object, name)` | Remove um atributo de um objeto |
| `dict(iterable)` | Retorna um dicionário |
| `divmod(a, b)` | Retorna `(quociente, resto)` da divisão de `a` por `b` |
| `enumerate(iterable, start=0)` | Retorna pares `(índice, valor)` |
| `filter(function, iterable)` | Filtra elementos com base em uma função |
| `float(x)` | Converte para ponto flutuante |
| `format(value, format_spec)` | Formata um valor conforme especificação |
| `frozenset(iterable)` | Retorna um conjunto **imutável** |
| `getattr(object, name)` | Retorna o valor de um atributo de um objeto |
| `globals()` | Dicionário com as variáveis globais do escopo atual |
| `hasattr(object, name)` | Verifica se um objeto possui um atributo |
| `hash(object)` | Retorna o valor hash de um objeto |
| `hex(x)` | Converte inteiro para string hexadecimal |
| `id(object)` | Retorna o identificador único do objeto |
| `input(prompt)` | Lê uma linha da entrada padrão |
| `int(x, base)` | Converte para inteiro |
| `isinstance(object, classinfo)` | Verifica se um objeto é instância de uma classe |
| `issubclass(class, classinfo)` | Verifica se uma classe é subclasse de outra |
| `iter(iterable)` | Retorna um iterador para o iterável |
| `len(s)` | Retorna o número de elementos de uma sequência |
| `list(iterable)` | Retorna uma lista |
| `locals()` | Dicionário com as variáveis locais do escopo atual |
| `map(function, iterable)` | Aplica uma função a cada elemento do iterável |
| `max(iterable)` | Retorna o maior elemento |
| `memoryview(obj)` | Retorna uma visão de memória do objeto |
| `min(iterable)` | Retorna o menor elemento |
| `next(iterator)` | Retorna o próximo elemento do iterador |
| `object()` | Retorna um novo objeto vazio |
| `oct(x)` | Converte inteiro para string octal |
| `open(file, mode)` | Abre um arquivo |
| `ord(c)` | Retorna o valor Unicode do caractere |
| `pow(x, y)` | Calcula `x` elevado à potência `y` (opcionalmente módulo `z`) |
| `print(*objects)` | Imprime objetos na saída padrão |
| `property(fget, fset)` | Retorna uma propriedade de classe |
| `range(stop)` | Retorna uma sequência de valores inteiros |
| `repr(object)` | Representação "oficial" (para depuração) do objeto |
| `reversed(seq)` | Retorna um iterador reverso |
| `round(number, ndigits)` | Arredonda um número |
| `set(iterable)` | Retorna um conjunto |
| `setattr(object, name, value)` | Define o valor de um atributo |
| `slice(stop)` | Retorna um objeto de fatiamento |
| `sorted(iterable, key, reverse)` | Retorna uma lista ordenada |
| `staticmethod(function)` | Transforma um método em método estático |
| `str(object)` | Retorna a representação em string |
| `sum(iterable, start)` | Soma os elementos do iterável |
| `super()` | Retorna um objeto proxy da classe pai |
| `tuple(iterable)` | Retorna uma tupla |
| `type(object)` | Retorna o tipo do objeto |
| `vars(object)` | Retorna o `__dict__` do objeto |
| `zip(*iterables)` | Combina múltiplos iteráveis em pares |

---

## Funções de Alta Ordem

As funções abaixo são muito utilizadas em programação funcional e pipelines de dados:

### `map(function, iterable)`

Aplica uma função a cada elemento sem criar um loop explícito:

```python
numeros = [1, 2, 3, 4, 5]
quadrados = list(map(lambda x: x**2, numeros))
# [1, 4, 9, 16, 25]
```

### `filter(function, iterable)`

Filtra elementos que satisfazem uma condição:

```python
numeros = [1, 2, 3, 4, 5, 6]
pares = list(filter(lambda x: x % 2 == 0, numeros))
# [2, 4, 6]
```

### `zip(*iterables)`

Combina múltiplos iteráveis em pares (ou tuplas):

```python
nomes = ["Alice", "Bob", "Carol"]
idades = [30, 25, 28]
combinado = list(zip(nomes, idades))
# [("Alice", 30), ("Bob", 25), ("Carol", 28)]
```

### List Comprehension (alternativa a `map`/`filter`)

```python
# Equivalente ao map acima
quadrados = [x**2 for x in numeros]

# Equivalente ao filter acima
pares = [x for x in numeros if x % 2 == 0]
```

---

## Aplicação Prática

> **Notebook relacionado:**
> - [01 — Funções Built-in na Prática](../../notebooks/03_python/01_funcoes_builtin.ipynb)
> - [02 — loc e iloc com Pandas](../../notebooks/03_python/02_loc_iloc.ipynb)
> - [03 — Formatos de Data no Spark](../../notebooks/03_python/03_datas_spark.ipynb)

---

**Navegação:**

- [← Módulo Python](README.md)
