# API → Databricks ETL Pipeline

Projeto de Engenharia de Dados desenvolvido utilizando **Databricks**, **Apache Spark** e **Delta Lake**, implementando uma arquitetura **Lakehouse (Bronze / Silver / Gold)**.

---

## Arquitetura do Projeto

```plaintext
API
 ↓
Extract (Requests)
 ↓
Spark DataFrame
 ↓
Transform
 ↓
Bronze Layer
 ↓
Silver Layer
 ↓
Gold Layer
 ↓
Delta Tables
```

---

## Tecnologias Utilizadas

- Python
- Requests
- Databricks
- Apache Spark
- Delta Lake
- SQL

---

## Pipeline ETL

### Extract

Consumo de dados via API REST.

Fonte utilizada:

https://jsonplaceholder.typicode.com/users

---

### Transform

Transformações realizadas utilizando Spark DataFrames:

- select()
- alias()
- withColumn()
- upper()
- groupBy()
- Nested JSON handling

---

### Load

Persistência dos dados em Delta Tables seguindo arquitetura Lakehouse:

### Bronze Layer

Dados brutos consumidos da API.

### Silver Layer

Dados tratados, organizados e padronizados.

### Gold Layer

Dados agregados para analytics e consultas SQL.

---

## Estrutura do Projeto

```plaintext
databricks-api-etl-project/

│── README.md
│── notebooks/
│     └── api_databricks_etl.ipynb
│
│── screenshots/
│     ├── bronze_table.png
│     ├── silver_table.png
│     ├── gold_table.png
```

---

## Resultados

### Bronze Table

Dados originais da API.

### Silver Table

Transformações aplicadas utilizando Spark.

### Gold Table

Camada analítica pronta para consumo.

---

## Principais Aprendizados

✔ Consumo de API REST

✔ Apache Spark DataFrames

✔ Nested JSON Processing

✔ Delta Lake

✔ Databricks SQL

✔ Arquitetura Bronze / Silver / Gold

✔ ETL Pipeline
