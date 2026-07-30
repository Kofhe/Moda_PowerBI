# 📊 Encontrando a Moda com DAX no Power BI

<p align="left">

<img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>

<img src="https://img.shields.io/badge/DAX-1F4E79?style=for-the-badge"/>

<img src="https://img.shields.io/badge/Power_Query-217346?style=for-the-badge"/>

<img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white"/>

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>

</p>



> [!TIP]
> Embora DAX, SQL e Python possuam sintaxes diferentes, todos seguem a mesma lógica para resolver este problema: agrupar os dados, contar as ocorrências, encontrar a maior frequência e retornar o resultado.


## 📖 Sobre o projeto

Este projeto foi desenvolvido durante meus estudos de **Limpeza e Manipulação de Dados com Power BI**, com foco na limpeza de dados e na aplicação de medidas estatísticas utilizando DAX.

O principal objetivo foi compreender como conceitos da Estatística Descritiva podem ser aplicados na prática para analisar um conjunto de dados fictício de pacientes, utilizando recursos do Power BI e comparando a lógica das soluções com SQL e Python.

Mais do que obter os resultados, este projeto teve como foco entender o raciocínio por trás das medidas DAX e como essa lógica pode ser aplicada em diferentes tecnologias.

---

# 🎯 Objetivos

- Realizar a limpeza e organização dos dados.
- Aplicar conceitos de Estatística Descritiva.
- Desenvolver medidas utilizando DAX.
- Comparar a lógica entre DAX, SQL e Python.
- Construir um dashboard para validar os resultados.


---
# 🛠 Tecnologias utilizadas

| Tecnologia | Finalidade |
|------------|------------|
| 🟨 **Power BI** | Construção do dashboard |
| 🔵 **DAX** | Criação das medidas estatísticas |
| 🟢 **Power Query** | Limpeza e transformação dos dados |
| 🗄️ **SQL** | Comparação da lógica utilizando `GROUP BY`, `COUNT` e `HAVING` |
| 🐍 **Python** | Comparação da lógica utilizando dicionários e listas |


# 📈 Dashboard

Após a limpeza e transformação dos dados, foi desenvolvido um dashboard para validar visualmente os resultados obtidos pelas medidas estatísticas implementadas em DAX.

O painel reúne medidas de média, mediana e moda, além da distribuição das variáveis categóricas utilizadas durante o estudo.

<p align="center">
    <img src="imagem/dashboard.png" width="900">
</p>

---

# 📊 Resultados

| Variável | Média | Mediana | Moda |
|----------|-------:|--------:|------|
| Idade | 56,77 | 56 | 79 |
| Peso | 94,80 | 95 | 47, 48, 62, 72, 112, 125, 145 e 146 |
| Altura | 180,01 | 180 | 202 |

### Variáveis categóricas

| Variável | Moda |
|----------|------|
| Estado Civil | Viúvo |
| Tipo Sanguíneo | A+ |

> **Observação:** O peso apresentou múltiplas modas, indicando que diferentes valores possuem a mesma frequência máxima dentro do conjunto de dados.

---

# 🧠 Entendendo a lógica da Medida DAX

O desafio deste projeto foi encontrar a **Moda**, ou seja, o valor que aparece com maior frequência.

Em vez de apenas apresentar a medida, abaixo está todo o raciocínio utilizado.

---

## 1️⃣ Agrupando os dados

O primeiro passo consiste em agrupar os registros por Estado Civil e contar quantas vezes cada categoria aparece.

### DAX

```DAX
VAR TabelaFrequencia =
SUMMARIZE(
    dados_pacientes,
    dados_pacientes[estado_civil],
    "Frequencia",
    COUNT(dados_pacientes[estado_civil])
)
```

### SQL

```sql
SELECT
    estado_civil,
    COUNT(*) AS Frequencia
FROM dados_pacientes
GROUP BY estado_civil;
```

### Python

```python
frequencias = {}

for estado in estados:
    frequencias[estado] = frequencias.get(estado, 0) + 1
```

Resultado esperado:

| Estado Civil | Frequência |
|--------------|-----------:|
| Solteiro | 230 |
| Casado | 241 |
| Divorciado | 256 |
| Viúvo | 273 |

> 💡 Apesar das diferenças de sintaxe, DAX, SQL e Python seguem exatamente a mesma lógica para resolver este problema: agrupar os dados, contar as ocorrências, encontrar a maior frequência e retornar o resultado.

---

## 2️⃣ Encontrando a maior frequência

Depois de contar as ocorrências, é necessário descobrir qual frequência é a maior.

### DAX

```DAX
VAR MaiorFrequencia =
MAXX(
    TabelaFrequencia,
    [Frequencia]
)
```

### SQL

```sql
SELECT
    MAX(Frequencia)
FROM (
    SELECT
        estado_civil,
        COUNT(*) AS Frequencia
    FROM dados_pacientes
    GROUP BY estado_civil
) AS Frequencias;
```

### Python

```python
maior = max(frequencias.values())
```

Resultado:

```
Maior frequência = 273
```

---

## 3️⃣ Filtrando o resultado

Agora mantemos apenas os registros cuja frequência seja igual à maior encontrada.

### DAX

```DAX
FILTER(
    TabelaFrequencia,
    [Frequencia] = MaiorFrequencia
)
```

### SQL

```sql
SELECT
    estado_civil,
    COUNT(*) AS Frequencia
FROM dados_pacientes
GROUP BY estado_civil
HAVING COUNT(*) = (
    SELECT MAX(Frequencia)
    FROM (
        SELECT COUNT(*) AS Frequencia
        FROM dados_pacientes
        GROUP BY estado_civil
    ) AS Frequencias
);
```

### Python

```python
moda = [
    estado
    for estado, qtd in frequencias.items()
    if qtd == maior
]
```

Resultado:

| Estado Civil | Frequência |
|--------------|-----------:|
| Viúvo | 273 |

---

## 4️⃣ Retornando o resultado

### DAX

```DAX
CONCATENATEX(
    FILTER(
        TabelaFrequencia,
        [Frequencia] = MaiorFrequencia
    ),
    dados_pacientes[estado_civil],
    ", "
)
```

Caso exista apenas uma moda:

```
Viúvo
```

Caso exista empate:

```
Casado, Solteiro
```

O uso do `CONCATENATEX` permite retornar todos os valores que possuem a mesma frequência máxima.

---

# 📷 Medida DAX

Abaixo está a implementação completa da medida criada no Power BI.

<p align="center">
    <img src="imagem/medida_dax.png" alt = "Medida DAX" width="900">
</p>

---

# 🔄 A mesma lógica em três linguagens

Apesar das diferenças de sintaxe, DAX, SQL e Python seguem exatamente a mesma lógica.

| Objetivo | DAX | SQL | Python |
|----------|-----|-----|--------|
| Agrupar dados | `SUMMARIZE` | `GROUP BY` | `for` + dicionário |
| Contar registros | `COUNT` | `COUNT(*)` | Incremento em dicionário |
| Encontrar maior frequência | `MAXX` | `MAX()` | `max()` |
| Filtrar resultados | `FILTER` | `HAVING` | `if` |
| Retornar resultado | `CONCATENATEX` | `SELECT` | `print()` |

Essa comparação mostra que aprender uma nova linguagem não significa aprender uma lógica completamente diferente. O que muda é principalmente a sintaxe.

---

# 📌 Conclusão

Este projeto demonstrou como conceitos de Estatística Descritiva podem ser aplicados no Power BI utilizando DAX.

Ao comparar cada etapa da solução com SQL e Python, foi possível perceber que, embora as linguagens possuam sintaxes diferentes, todas seguem o mesmo raciocínio lógico para resolver o problema.

Esse estudo reforçou não apenas o uso de funções como `SUMMARIZE`, `MAXX`, `FILTER`, `CONCATENATEX` e `VAR`, mas também a importância de compreender a lógica antes da implementação em qualquer linguagem.
