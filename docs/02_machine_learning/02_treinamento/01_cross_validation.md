# Ferramentas de Cross-Validation no Scikit-learn

A **validação cruzada** (cross-validation) é uma técnica fundamental para avaliar modelos de Machine Learning de forma robusta, garantindo que os resultados generalizem bem para dados não vistos.

---

## Sumário

- [ShuffleSplit](#shufflesplit)
  - [Quando Usar ShuffleSplit](#quando-usar-shufflesplit)
  - [Comparação com Outras Técnicas](#comparação-com-outras-técnicas)
- [cross\_val\_score](#cross_val_score)
- [Aplicação Prática](#aplicação-prática)

---

## ShuffleSplit

A função **`ShuffleSplit`** do scikit-learn cria **divisões aleatórias** dos dados em conjuntos de treinamento e teste. Oferece controle flexível sobre o processo de divisão.

### Parâmetros Principais

| Parâmetro | Descrição | Padrão |
|---|---|---|
| `n_splits` | Número de reamostragens (divisões) | `10` |
| `test_size` | Proporção ou número absoluto de amostras no conjunto de teste | — |
| `train_size` | Proporção ou número absoluto de amostras no conjunto de treinamento | — |
| `random_state` | Seed para reprodutibilidade | — |

### Exemplo de Uso

```python
from sklearn.model_selection import ShuffleSplit, cross_val_score
from sklearn.ensemble import RandomForestClassifier
from sklearn.datasets import load_iris

data = load_iris()
X, y = data.data, data.target

model = RandomForestClassifier()
shuffle_split = ShuffleSplit(n_splits=5, test_size=0.2, random_state=42)

scores = cross_val_score(model, X, y, cv=shuffle_split)

print("Scores de validação cruzada:", scores)
print("Média dos scores:", scores.mean())
print("Desvio padrão dos scores:", scores.std())
```

### Quando Usar ShuffleSplit

| Situação | Motivo |
|---|---|
| **Controle fino** sobre tamanho de treino/teste | Flexibilidade nos parâmetros `test_size` e `train_size` |
| **Dados desbalanceados** | Garante proporção específica de classes por divisão |
| **Reprodutibilidade** | Uso do parâmetro `random_state` |

### Comparação com Outras Técnicas

| Técnica | Característica |
|---|---|
| **K-Fold** | Divide sequencialmente em K subconjuntos; cada fold é usado como teste uma vez |
| **StratifiedKFold** | Como K-Fold, mas preserva proporção das classes em cada fold |
| **ShuffleSplit** | Divisões aleatórias repetidas; não garante que cada amostra seja testada exatamente uma vez |

---

## cross_val_score

A função **`cross_val_score`** executa a validação cruzada e retorna os scores de cada fold.

### Funcionamento

1. Divide os dados em **K folds**
2. Treina o modelo em K-1 folds
3. Avalia no fold restante
4. Repete K vezes, usando cada fold como conjunto de teste

### Parâmetros Importantes

| Parâmetro | Descrição |
|---|---|
| `estimator` | Modelo a ser avaliado (ex: `RandomForestClassifier()`) |
| `X` | Features de entrada |
| `y` | Targets/rótulos |
| `cv` | Número de folds ou estratégia de CV (ex: `ShuffleSplit`) |
| `scoring` | Métrica de avaliação (`'accuracy'`, `'precision'`, `'f1'`, etc.) |

### Exemplo de Uso

```python
from sklearn.model_selection import cross_val_score
from sklearn.ensemble import RandomForestClassifier
from sklearn.datasets import load_iris

data = load_iris()
X, y = data.data, data.target

model = RandomForestClassifier()

scores = cross_val_score(model, X, y, cv=5)

print("Scores de validação cruzada:", scores)
print("Média dos scores:", scores.mean())
print("Desvio padrão dos scores:", scores.std())
```

### Benefícios

- **Reduz Overfitting:** Avalia o modelo em diferentes subconjuntos dos dados
- **Estimativa Realista:** Fornece uma medida mais confiável da performance real
- **Variabilidade:** O desvio padrão dos scores indica a estabilidade do modelo

---

## Aplicação Prática

> **Notebooks relacionados:**
> - [01 — Cross-Validation com ShuffleSplit](../../../notebooks/02_machine_learning/02_treinamento/01_cross_validation_shuffle.ipynb)
> - [02 — Cross-Validation com PySpark](../../../notebooks/02_machine_learning/02_treinamento/02_cross_validation_pyspark.ipynb)

---

**Navegação:**

- [← Transformações de Dados](../01_pre_treinamento/01_transformacoes.md)
- [→ Learning Curves](../03_pos_treinamento/01_learning_curves.md)
