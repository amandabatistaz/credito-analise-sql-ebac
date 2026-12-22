# Análise de dados de crédito com SQL · Credit data analysis with SQL

Projeto final do curso **SQL para Análise de Dados (EBAC)**. Exploração e análise de uma base de **2.564 clientes** de um banco, feita inteiramente em **SQL no AWS Athena**, com os dados armazenados em um **bucket S3**. O notebook é **bilíngue (PT/EN)** e traz, para cada pergunta de negócio, a *query* utilizada, o resultado e a leitura do insight.

🔗 **Notebook no Kaggle:** <https://www.kaggle.com/code/amandadasilvabatista/credit-eda-and-analysis>

---

## 🇧🇷 Sobre o projeto

**Ferramentas:** AWS Athena · Amazon S3 · SQL · (relatório montado em Python/pandas/matplotlib)

**O que o projeto cobre:**
- Criação da tabela externa no Athena a partir do S3
- Exploração dos dados: `count`, amostra, `DESCRIBE`, valores distintos
- **Tratamento de valores ausentes** (`na`) com `CASE WHEN` e `VIEW` — etapa não coberta pelo curso
- 10 perguntas de negócio com `GROUP BY`, `AVG/MIN/MAX`, `HAVING`, `CASE WHEN` e `ORDER BY`

**Principais insights:**
- A **renda** é o fator que mais explica o limite de crédito (de ~R$ 4,1 mil a ~R$ 17,8 mil).
- Os **homens** têm limite médio quase o **dobro** do das mulheres, **mas gastam praticamente o mesmo**.
- Isso se explica porque **não há clientes mulheres nas faixas acima de $60K**.
- A **escolaridade** quase não influencia o limite; o **tipo de cartão** acompanha o limite.

## 🇬🇧 About the project

**Tools:** AWS Athena · Amazon S3 · SQL · (report built with Python/pandas/matplotlib)

**Highlights:**
- External table created in Athena from S3
- Data exploration: `count`, sample, `DESCRIBE`, distinct values
- **Missing-value handling** (`na`) with `CASE WHEN` and a `VIEW` — a step the course did not cover
- 10 business questions using `GROUP BY`, `AVG/MIN/MAX`, `HAVING`, `CASE WHEN` and `ORDER BY`

**Key insights:**
- **Income** is the strongest driver of the credit limit (~R$ 4.1K to ~R$ 17.8K).
- **Men** hold nearly **double** the average limit of women, **yet spend about the same**.
- This is explained by the absence of **female customers in bands above $60K**.
- **Education** barely affects the limit; **card type** tracks it.

---

## 📁 Arquivos
- `credito_portfolio_ebac.ipynb` — notebook completo (PT + EN)
- `credito.csv` — base de dados utilizada

## 👤 Autoria
**Amanda da Silva Batista**
Projeto desenvolvido como conclusão do curso SQL para Análise de Dados da EBAC.
