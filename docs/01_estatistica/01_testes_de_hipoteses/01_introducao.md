# Introdução aos Testes de Hipóteses

Testes de hipóteses são procedimentos estatísticos usados para tomar decisões ou inferências sobre populações com base em amostras de dados. A ideia central é formular duas hipóteses mutuamente exclusivas — a **hipótese nula (H₀)** e a **hipótese alternativa (Hₐ)** — e decidir qual delas os dados apoiam.

---

## Sumário

- [Hipóteses](#hipóteses)
- [Passos para Realizar um Teste de Hipóteses](#passos-para-realizar-um-teste-de-hipóteses)
- [Tipos de Teste de Hipóteses](#tipos-de-teste-de-hipóteses)
- [Aplicação Prática](#aplicação-prática)

---

## Hipóteses

| Hipótese | Símbolo | Definição |
|---|---|---|
| **Hipótese Nula** | H₀ | Assume que **não há efeito ou diferença significativa**. É a hipótese que se tenta refutar. |
| **Hipótese Alternativa** | Hₐ | Assume que **há um efeito ou diferença significativa**. É a hipótese que se tenta provar. |

---

## Passos para Realizar um Teste de Hipóteses

1. **Formular as Hipóteses** — Definir H₀ e Hₐ com clareza.
2. **Escolher o Nível de Significância (α)** — Geralmente `0,05` ou `0,01`.
3. **Coletar Dados** — Obter uma amostra representativa da população.
4. **Calcular a Estatística de Teste** — Usar a fórmula adequada (t-teste, teste z, etc.).
5. **Tomar a Decisão** — Comparar a estatística de teste com o valor crítico ou calcular o p-valor e comparar com α.
6. **Conclusão** — Se `p-valor < α`, rejeite H₀ em favor de Hₐ. Caso contrário, não rejeite H₀.

---

## Tipos de Teste de Hipóteses

| Tipo | Quando Usar |
|---|---|
| **t-Teste** | Comparar médias de uma ou duas amostras com distribuição normal |
| **Teste Z** | Amostras grandes (n > 30) com variância conhecida |
| **ANOVA** | Comparar médias de três ou mais grupos |
| **Qui-quadrado** | Variáveis categóricas / tabelas de contingência |
| **Teste de Permutação** | Alternativa não-paramétrica, sem suposição de distribuição |

---

## Aplicação Prática

> **Notebooks relacionados:**
> - [01 — Aplicação: Teste de Hipótese com t-Estatística](../../../notebooks/01_estatistica/01_testes_de_hipoteses/01_aplicacao_teste_hipotese.ipynb)
> - [02 — Aplicação: Intervalos de Confiança](../../../notebooks/01_estatistica/01_testes_de_hipoteses/02_aplicacao_intervalos_confianca.ipynb)
> - [03 — Aplicação: Teste de Permutação](../../../notebooks/01_estatistica/01_testes_de_hipoteses/03_aplicacao_permutation_test.ipynb)

---

**Próximos tópicos:**

- [Estatística t e Distribuição t](02_t_statistics.md)
- [O que é o P-Valor?](03_p_valor.md)
