# O que é o P-Valor?

O **valor de p** representa a **probabilidade de a diferença detectada entre os grupos analisados ter ocorrido ao acaso**, assumindo que a hipótese nula (H₀) é verdadeira.

> **Referências:**
> - [estatisticafacil.org — valor de p](https://estatisticafacil.org/2020/10/06/valor_de_p/)
> - [estatisticafacil.org — retorno do valor de p](https://estatisticafacil.org/2022/02/18/valor_de_p_retorno/)

---

## Sumário

- [Interpretação Rápida](#interpretação-rápida)
- [Hipóteses Estatísticas](#hipóteses-estatísticas)
- [Nível de Significância e Valor de P](#nível-de-significância-e-valor-de-p)
- [Estatisticamente Significativo?](#estatisticamente-significativo)
- [Definição Técnica](#definição-técnica)
- [Importante: Limitações e Debates](#importante-limitações-e-debates)

---

## Interpretação Rápida

| P-Valor | Significado | Decisão |
|---|---|---|
| `p ≤ 0,05` | Baixa probabilidade de o resultado ser ao acaso | **Há diferença significativa** — Rejeitar H₀ |
| `p > 0,05` | Alta probabilidade de o resultado ser ao acaso | **Não há diferença significativa** — Não rejeitar H₀ |

> Na explicação acima, usamos *"diferença entre grupos"* como exemplo — aplicável a **teste t** e **ANOVA**. Para correlação de Pearson e regressão linear, substitua por *"relação entre variáveis"*.

---

## Hipóteses Estatísticas

Ao executar um **teste inferencial** de hipóteses (qui-quadrado, teste t, ANOVA, correlação, regressão, etc.), temos duas hipóteses:

| Hipótese | Símbolo | Definição |
|---|---|---|
| **Hipótese Nula** | H₀ | Estado padrão: *não há diferença entre grupos* ou *não há relação entre variáveis* |
| **Hipótese Alternativa** | H₁ | Estado alternativo: *há diferença entre grupos* ou *há relação entre variáveis* |

---

## Nível de Significância e Valor de P

O objetivo de qualquer teste de hipóteses é decidir se rejeitamos ou não a H₀. Essa decisão depende de dois fatores:

1. **Nível de Significância (α)** — Valor de corte definido *antes* do teste. Normalmente `1%` ou `5%`.
2. **Valor de P (p)** — Probabilidade calculada pelo teste. Obtida *após* executar o teste.

---

## Estatisticamente Significativo?

Após obter o p-valor, compare-o com o α definido:

Considerando `α = 0,05`:

```
p ≤ 0,05  →  REJEITAR H₀  →  Resultado estatisticamente SIGNIFICATIVO
p > 0,05  →  NÃO REJEITAR H₀  →  Resultado NÃO significativo
```

---

## Definição Técnica

> O valor de p representa a **probabilidade de obtermos um resultado igual (ou mais extremo) ao obtido a partir dos nossos dados, assumindo que a hipótese nula é verdadeira**.

**Exemplo:** Se meu teste retornou `p = 2%`, significa que:

> Assumindo H₀ verdadeira, a probabilidade de obtermos resultados iguais (ou mais extremos) que o nosso é de apenas **2%**.
>
> Como `2% < α (5%)` → **rejeitamos H₀**.

---

## Importante: Limitações e Debates

> As definições apresentadas aqui são as mais amplamente utilizadas em disciplinas básicas de estatística e bioestatística — tornam o entendimento mais acessível para quem não é da área de exatas.
>
> Este entendimento, no entanto, **vem sendo criticado** por parte da comunidade estatística. A *Associação Americana de Estatística (ASA)* publicou um editorial sobre **"significância estatística e o valor de p"** com perspectivas mais rigorosas e advertências sobre o uso inadequado do p-valor.
>
> O p-valor **não indica** a probabilidade de H₀ ser verdadeira, nem o tamanho do efeito, nem a importância prática do resultado.

---

**Navegação:**

- [← Estatística t e Distribuição t](02_t_statistics.md)
- [→ Notebooks de Aplicação](../../../notebooks/01_estatistica/01_testes_de_hipoteses/)
