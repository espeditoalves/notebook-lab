# Estatística t, Teste t e Distribuição t

A **estatística t** é um dos pilares fundamentais da análise estatística. Ela desempenha papel vital em testes de hipóteses — especialmente os **testes t** — e é a chave para entender como certas conclusões são extraídas de conjuntos de dados com amostras pequenas.

> **Referência:** [estatisticafacil.org/estatistica-t](https://estatisticafacil.org/estatistica-t/)

---

## Sumário

- [Pontos-chave](#pontos-chave)
- [Estatística t](#estatística-t)
- [Distribuição t (Student)](#distribuição-t-student)
- [Teste t](#teste-t)
- [Premissas do Teste t](#premissas-do-teste-t)
- [Graus de Liberdade](#graus-de-liberdade)
- [Estatística t, P-Valor e Intervalos de Confiança](#estatística-t-p-valor-e-intervalos-de-confiança)
- [Aplicação Prática](#aplicação-prática)

---

## Pontos-chave

- Testes t avaliam **diferenças entre médias amostrais**.
- A estatística t considera **desvio padrão** e **tamanho da amostra**.
- Testes t requerem verificação de premissas como **normalidade**.
- **P-valores baixos** (< 0,05) sugerem diferenças estatisticamente significativas.
- Erros comuns: assumir normalidade sem verificar e ignorar premissas.

---

## Estatística t

A **estatística t** (também chamada de *valor t* ou *t de Student*) é uma medida que determina **quão grande é a diferença entre as médias de duas amostras**, considerando a variabilidade nos dados.

Em outras palavras, ela compara a diferença **observada** entre as médias com o que seria esperado **por acaso**. Se essa diferença for significativamente grande, conclui-se que as médias populacionais das quais as amostras foram retiradas provavelmente são diferentes.

---

## Distribuição t (Student)

A **distribuição t**, também conhecida como *distribuição de Student*, é uma das distribuições de probabilidade mais importantes para inferir sobre uma população a partir de uma **amostra pequena**.

**Origem:** Introduzida por *William Sealy Gosset* sob o pseudônimo "Student" em 1908, enquanto trabalhava na cervejaria Guinness.

![Distribuição t vs Normal](../../../1_estatistica/image/Distri_t_normal.png)

> A distribuição t tem caudas mais pesadas que a normal — quanto menor a amostra, mais dispersa ela fica. À medida que o tamanho amostral cresce, ela se aproxima da distribuição normal.

---

## Teste t

O **teste t** utiliza a estatística t para comparar médias de conjuntos de dados e determinar se a variação observada é **genuinamente significativa** ou pode ser atribuída ao acaso.

### Tipos de Teste t

| Tipo | Quando Usar |
|---|---|
| **Teste t de Uma Amostra** | Compara a média de uma amostra com uma média populacional conhecida |
| **Teste t para Amostras Independentes** | Compara as médias de dois grupos independentes |
| **Teste t para Amostras Emparelhadas** | Compara medições do mesmo grupo em dois momentos (ex: antes e depois) |

#### Teste t de Uma Amostra
Confronta a média amostral com uma média populacional hipotética. A estatística t é calculada comparando a média da amostra com a média da população, levando em conta o tamanho da amostra e seu desvio padrão.

#### Teste t para Amostras Independentes
Também chamado de *teste t de duas amostras*. Verifica se existe diferença significativa entre as médias de duas populações independentes.

#### Teste t para Amostras Emparelhadas
Indicado quando as observações são feitas em pares: medições *antes e depois* de um tratamento, ou sujeitos pareados em experimentos controlados.

---

## Premissas do Teste t

Para que os resultados sejam válidos e confiáveis, as seguintes premissas devem ser verificadas:

| Premissa | Descrição |
|---|---|
| **Escala de Intervalo ou Razão** | Dados contínuos com intervalos iguais e ponto zero significativo |
| **Independência das Observações** | Uma observação não influencia a probabilidade de outra |
| **Normalidade** | Dados com distribuição aproximadamente normal (especialmente em amostras pequenas) |
| **Homogeneidade das Variâncias** | Variâncias das duas populações aproximadamente iguais (para amostras independentes) |

> Se a homogeneidade das variâncias for violada, use o **Teste t de Welch**, que não exige variâncias iguais.

---

## Graus de Liberdade

**Graus de liberdade (gl)** representam o número de valores em uma análise que têm liberdade de variar sem infringir restrições estabelecidas.

> **Exemplo intuitivo:** Se você tem 5 amigos com média de idade 25 anos, e conhece a idade de 4 deles, a idade do 5º está determinada. Portanto, gl = 4 — você tem "liberdade" para variar apenas 4 das 5 idades.

### Fórmulas

| Tipo de Teste | Graus de Liberdade |
|---|---|
| Teste t de Uma Amostra | `gl = n – 1` |
| Teste t para Amostras Independentes | `gl = n₁ + n₂ – 2` |
| Teste t para Amostras Emparelhadas | `gl = n – 1` |

Os graus de liberdade determinam a **forma específica da distribuição t**, essencial para calcular os p-valores e tomar decisões estatísticas.

---

## Estatística t, P-Valor e Intervalos de Confiança

Estes três componentes formam a espinha dorsal da inferência estatística:

### Estatística t
Quantifica a diferença entre médias amostrais, levando em conta o desvio padrão e o tamanho da amostra. Serve como índice para avaliar quão longe nossa amostra está da hipótese nula.

### P-Valor
Probabilidade de observar um resultado tão extremo quanto o obtido, **assumindo que H₀ é verdadeira**.

| P-Valor | Interpretação |
|---|---|
| `p ≤ 0,05` | Resultado **estatisticamente significativo** → Rejeitar H₀ |
| `p > 0,05` | Resultado **não significativo** → Não rejeitar H₀ |

### Intervalos de Confiança
Faixa de valores dentro da qual esperamos que o **verdadeiro valor populacional** esteja, com uma certa confiança (ex: 95%). Sua amplitude é influenciada pela estatística t, pelo tamanho da amostra e pela variabilidade dos dados.

### Relação entre os Três
> A estatística t gera uma métrica de diferença → avaliada em termos de probabilidade sob H₀ → daí surge o p-valor.
> Ao mesmo tempo, a estatística t alimenta os intervalos de confiança, fornecendo uma visão da diferença em termos de **magnitude** e **relevância prática**.

---

## Aplicação Prática

> **Notebooks relacionados:**
> - [01 — Aplicação: Teste de Hipótese com t-Estatística](../../../notebooks/01_estatistica/01_testes_de_hipoteses/01_aplicacao_teste_hipotese.ipynb)
> - [02 — Aplicação: Intervalos de Confiança](../../../notebooks/01_estatistica/01_testes_de_hipoteses/02_aplicacao_intervalos_confianca.ipynb)

---

**Navegação:**

- [← Introdução aos Testes de Hipóteses](01_introducao.md)
- [→ O que é o P-Valor?](03_p_valor.md)
