# Módulo 02 — Machine Learning

Este módulo segue uma abordagem estruturada para o desenvolvimento de modelos de Machine Learning, utilizando a metodologia **CRISP-DM** dentro de três grandes grupos:

---

## Etapas do Desenvolvimento

| Etapa | Descrição |
|---|---|
| **Pré-Treinamento** | Preparação dos dados: limpeza, transformações, encoding, feature engineering |
| **Treinamento** | Seleção e ajuste de modelos, validação cruzada |
| **Pós-Treinamento** | Avaliação de performance, learning curves, diagnóstico |

---

## Conteúdo

### Pré-Treinamento

| Documento | Descrição |
|---|---|
| [01 — Transformações de Dados](01_pre_treinamento/01_transformacoes.md) | Log, Box-Cox, binning, encoding, feature engineering |

### Treinamento

| Documento | Descrição |
|---|---|
| [01 — Cross-Validation com ShuffleSplit](02_treinamento/01_cross_validation.md) | ShuffleSplit, cross_val_score, comparação de estratégias |

### Pós-Treinamento

| Documento | Descrição |
|---|---|
| [01 — Learning Curves](03_pos_treinamento/01_learning_curves.md) | Curva de validação, curva de aprendizado, diagnóstico de overfitting |

---

## Notebooks de Aplicação

| Notebook | Etapa | Descrição |
|---|---|---|
| [01 — Transformações](../../notebooks/02_machine_learning/01_pre_treinamento/01_transformacoes.ipynb) | Pré-Treinamento | Transformações logarítmicas com dataset diamonds |
| [01 — Cross-Validation ShuffleSplit](../../notebooks/02_machine_learning/02_treinamento/01_cross_validation_shuffle.ipynb) | Treinamento | Implementação prática do ShuffleSplit |
| [02 — Cross-Validation PySpark](../../notebooks/02_machine_learning/02_treinamento/02_cross_validation_pyspark.ipynb) | Treinamento | Regressão linear com CV no Spark MLlib |
| [01 — LC: Preparação dos Dados](../../notebooks/02_machine_learning/03_pos_treinamento/01_learning_curve_preparacao_dados.ipynb) | Pós-Treinamento | EDA e feature engineering no dataset Titanic |
| [02 — LC: Treinamento de Modelos](../../notebooks/02_machine_learning/03_pos_treinamento/02_learning_curve_treinamento_modelos.ipynb) | Pós-Treinamento | 10 algoritmos, grid search e comparação de modelos |
| [03 — LC: Avaliação Final](../../notebooks/02_machine_learning/03_pos_treinamento/03_learning_curve_avaliacao.ipynb) | Pós-Treinamento | Learning curves com cross-validation |

---

## Metodologia CRISP-DM

A metodologia **CRISP-DM** (*Cross-Industry Standard Process for Data Mining*) é composta por seis fases interativas:

| Fase | Nome | Descrição |
|---|---|---|
| 1 | **Compreensão do Negócio** | Definir metas e alinhá-las aos objetivos da organização |
| 2 | **Compreensão dos Dados** | Explorar, identificar lacunas e avaliar qualidade dos dados |
| 3 | **Preparação dos Dados** | Limpeza, tratamento de valores ausentes, integração de fontes |
| 4 | **Modelagem** | Aplicar algoritmos: regressão, classificação, agrupamento |
| 5 | **Avaliação** | Validação cruzada, métricas, ajuste dos modelos |
| 6 | **Implantação** | Integração em produção e monitoramento contínuo |
