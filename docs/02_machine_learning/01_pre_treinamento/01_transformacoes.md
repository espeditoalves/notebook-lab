# Transformações de Dados para Machine Learning

A **transformação de dados** é uma etapa essencial no pré-processamento para Machine Learning. Dados brutos raramente estão em um formato ideal para os algoritmos — transformações adequadas melhoram a performance, a estabilidade e a interpretabilidade dos modelos.

> **Referências:**
> - [Normalizar ou Padronizar as Variáveis?](https://medium.com/data-hackers/normalizar-ou-padronizar-as-vari%C3%A1veis-3b619876ccc9)
> - [Normalização x Padronização: Qual a Diferença?](https://medium.com/@ingoreichertjr/normaliza%C3%A7%C3%A3o-x-padroniza%C3%A7%C3%A3o-qual-a-diferen%C3%A7a-fa14352df501)

---

## Sumário

- [Transformações Logarítmicas](#transformações-logarítmicas)
- [Outras Transformações](#outras-transformações)
- [Binning (Discretização)](#binning-discretização)
- [Encoding de Variáveis Categóricas](#encoding-de-variáveis-categóricas)
- [Feature Engineering](#feature-engineering)
- [Importância para Regressão Logística](#importância-para-regressão-logística)
- [Aplicação Prática](#aplicação-prática)

---

## Transformações Logarítmicas

As transformações logarítmicas são uma das mais utilizadas em Data Science. São úteis para:

| Benefício | Descrição |
|---|---|
| **Redução de Variação** | Reduz a dispersão em dados com ampla gama de valores |
| **Linearização** | Torna relações não lineares mais lineares (ex: crescimento exponencial) |
| **Estabilização de Variância** | Especialmente útil em séries temporais e dados financeiros |
| **Modelos Multiplicativos** | Converte modelos multiplicativos em aditivos |

---

## Outras Transformações

| Transformação | Descrição |
|---|---|
| **Box-Cox** | Estabiliza a variância e aproxima os dados à distribuição normal |
| **Raiz Quadrada** | Reduz a assimetria em dados com cauda longa à direita |
| **Potência** | Inclui raiz cúbica, quadrada, etc. — melhora a linearidade em regressão |

---

## Binning (Discretização)

O **binning** agrupa valores contínuos em **intervalos discretos**, transformando variáveis contínuas em categóricas.

**Quando usar:**
- Quando a relação entre a variável e o target não é linear
- Para lidar com outliers de forma robusta
- Para simplificar a interpretação de modelos

---

## Encoding de Variáveis Categóricas

Algoritmos de machine learning requerem entradas numéricas. As técnicas de encoding convertem variáveis categóricas:

| Técnica | Quando Usar |
|---|---|
| **One-Hot Encoding** | Variáveis nominais sem ordem (ex: cor, país) |
| **Label Encoding** | Variáveis ordinais com ordem (ex: baixo/médio/alto) |
| **Target Encoding** | Alta cardinalidade, quando há risco de overfitting com one-hot |

---

## Feature Engineering

A **engenharia de features** cria novas variáveis a partir das existentes para aumentar o poder preditivo do modelo:

- **Combinações** de variáveis existentes
- **Derivadas** temporais (ex: diferenças entre datas)
- **Interações** entre features
- **Agregações** estatísticas (média, desvio, min, max por grupo)

---

## Importância para Regressão Logística

Transformações são especialmente críticas para **regressão logística**:

| # | Benefício | Detalhe |
|---|---|---|
| 1 | **Linearidade** | Torna a relação entre variáveis mais linear |
| 2 | **Normalização de Escala** | Garante que todas as variáveis tenham mesma ordem de grandeza |
| 3 | **Redução de Assimetria** | Reduz distorção nos dados |
| 4 | **Estabilização da Variância** | Garante variância constante |
| 5 | **Melhoria da Separabilidade** | Aumenta a separação entre classes |
| 6 | **Tratamento de Outliers** | Mitiga o impacto de valores extremos |
| 7 | **Convergência do Algoritmo** | Acelera a convergência dos otimizadores |
| 8 | **Interpretação dos Coeficientes** | Facilita a leitura dos coeficientes do modelo |

> Aplicar transformações antes da regressão logística melhora a **performance**, a **estabilidade** e a **interpretabilidade** dos resultados.

---

## Aplicação Prática

> **Notebook relacionado:**
> - [01 — Transformações: Logarítmicas e Outras](../../../notebooks/02_machine_learning/01_pre_treinamento/01_transformacoes.ipynb)

---

**Navegação:**

- [← Visão Geral do Módulo](../README.md)
- [→ Cross-Validation com ShuffleSplit](../02_treinamento/01_cross_validation.md)
