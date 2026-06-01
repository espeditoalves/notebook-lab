# Curvas de Aprendizado e Validação

As **curvas de aprendizado** são ferramentas visuais poderosas para diagnosticar o comportamento de modelos de Machine Learning — identificando problemas de underfitting, overfitting e a necessidade de mais dados.

---

## Sumário

- [Curva de Validação](#curva-de-validação)
- [Curva de Desempenho (Learning Curve)](#curva-de-desempenho-learning-curve)
- [Diferenças no Scikit-learn](#diferenças-no-scikit-learn)
- [Curvas Adicionais](#curvas-adicionais)
- [Aplicação Prática](#aplicação-prática)

---

## Curva de Validação

A **curva de validação** avalia o desempenho do modelo variando **um único hiperparâmetro**, mantendo os demais constantes.

**Para que serve:**
- Selecionar o valor ideal de um hiperparâmetro
- Identificar underfitting e overfitting em função do hiperparâmetro
- Entender o impacto de cada configuração no desempenho

**Exemplo visual:** O eixo X representa os valores do hiperparâmetro; o eixo Y representa a métrica de performance (ex: acurácia).

---

## Curva de Desempenho (Learning Curve)

A **curva de desempenho** (também chamada de *curva de aprendizado*) mostra como o desempenho do modelo varia com a **quantidade de dados de treinamento**.

**Para que serve:**

| Diagnóstico | Como Identificar |
|---|---|
| **Underfitting** | Performance permanece baixa mesmo com mais dados de treinamento |
| **Overfitting** | Performance no treino muito superior à performance na validação |
| **Necessidade de mais dados** | Curvas de treino e validação ainda divergindo com volume máximo de dados |

**Conclusões possíveis:**
- Coletar mais dados
- Ajustar a complexidade do modelo
- Aplicar técnicas de regularização

---

## Diferenças no Scikit-learn

As funções `validation_curve` e `learning_curve` têm propósitos distintos:

| Aspecto | `validation_curve` | `learning_curve` |
|---|---|---|
| **Objetivo** | Avaliar o impacto de **um hiperparâmetro** | Avaliar o impacto do **tamanho do dataset** |
| **Eixo X** | Valores do hiperparâmetro | Tamanho do conjunto de treinamento |
| **Parâmetros necessários** | Modelo, dados, nome do hiperparâmetro | Modelo, dados, métrica de avaliação |
| **Uso típico** | Tuning de hiperparâmetros | Diagnóstico de underfitting/overfitting |

> Em resumo: **`validation_curve`** otimiza hiperparâmetros; **`learning_curve`** avalia capacidade de generalização.

---

## Curvas Adicionais

Além das funções principais do scikit-learn, outras curvas fornecem insights complementares:

### Curva de Aprendizado Incremental

Mostra como o desempenho evolui à medida que **novos exemplos de treinamento são adicionados incrementalmente**. Útil para entender o comportamento do modelo com aumento progressivo do dataset.

### Curva de Convergência

Avalia como as medidas de desempenho (erro ou acurácia) mudam ao longo do **número de iterações** do algoritmo de treinamento. Determina se o modelo está convergindo ou precisa de mais iterações.

### Curva de Regularização

Mostra como **diferentes valores de regularização** afetam o desempenho. Útil para encontrar o melhor valor de regularização e evitar overfitting.

### Curva de Aprendizado Ativo

Demonstra como o desempenho melhora à medida que o algoritmo **seleciona ativamente os exemplos mais informativos** para treinamento — comparando estratégias ativas versus passivas.

---

## Aplicação Prática

> **Notebooks relacionados:**
> - [01 — Learning Curve: Preparação dos Dados (Titanic)](../../../notebooks/02_machine_learning/03_pos_treinamento/01_learning_curve_preparacao_dados.ipynb)
> - [02 — Learning Curve: Treinamento de Modelos (Titanic)](../../../notebooks/02_machine_learning/03_pos_treinamento/02_learning_curve_treinamento_modelos.ipynb)
> - [03 — Learning Curve: Avaliação Final](../../../notebooks/02_machine_learning/03_pos_treinamento/03_learning_curve_avaliacao.ipynb)

---

**Navegação:**

- [← Cross-Validation com ShuffleSplit](../02_treinamento/01_cross_validation.md)
- [← Voltar ao Módulo](../README.md)
