#  Data Pipeline - Análise de Clientes e Pedidos

##  Objetivo

Este projeto tem como objetivo construir um pipeline de dados completo, estruturado em múltiplas camadas, para ingestão, tratamento e modelagem de dados de clientes e pedidos, garantindo qualidade, consistência e usabilidade para análises de negócio.

---

##  Arquitetura do Projeto

O pipeline foi estruturado seguindo o conceito de camadas:

* Bronze → Dados brutos, sem tratamento
* Silver → Dados tratados, limpos e padronizados
* Gold → Dados modelados para análise

```bash
data/
├── raw/
├── bronze/
├── silver/
└── gold/

notebooks/
├── 01_ingestion.ipynb
├── 02_transformation.ipynb
└── 03_modeling.ipynb
```

---

## Etapas do Pipeline

###  1. Ingestão (Bronze)

* Leitura dos arquivos de clientes e pedidos
* Armazenamento dos dados sem modificação
* Garantia de rastreabilidade

---

###  2. Transformação (Silver)

Nesta etapa foram aplicadas diversas técnicas de tratamento de dados:

#### Limpeza e padronização

* Padronização de nomes de colunas
* Conversão de tipos (datas e valores numéricos)
* Tratamento de formatos inconsistentes (ex: datas e valores monetários)

#### Tratamento de inconsistências

* Correção de valores monetários com diferentes padrões (`.` e `,`)
* Padronização de datas com múltiplos formatos

#### Tratamento de duplicidades

Clientes:

* Identificação de duplicidades por `customer_id`
* Aplicação de regra de negócio priorizando registros com `status = active`

Pedidos:

* Remoção de duplicidades técnicas
* Tratamento de conflitos de valores para o mesmo pedido
* Adoção de abordagem conservadora, mantendo o menor valor em casos de inconsistência

#### Privacidade (LGPD)

* CPF já anonimizado na origem
* Email anonimizado via hash
* Telefone parcialmente mascarado
* Nome anonimizado

As decisões buscaram equilibrar privacidade e utilidade analítica dos dados.

---

###  3. Modelagem (Gold)

Os dados foram estruturados seguindo uma abordagem dimensional:

####  Dimensão de Clientes (`dim_customers`)

Contém informações descritivas dos clientes:

* localização (cidade, estado)
* data de criação
* status

####  Fato de Pedidos (`fact_orders`)

Contém os eventos transacionais:

* pedidos realizados
* valores
* métodos de pagamento
* status

####  Tabela Analítica

* Junção entre clientes e pedidos para facilitar análises

---

##  Principais Métricas

Foram gerados indicadores de negócio relevantes:

*  Receita total
*  Número de clientes únicos
*  Ticket médio
*  Receita por período
*  Distribuição por método de pagamento

---

##  Decisões de Negócio

Algumas decisões importantes foram tomadas durante o processo:

* Priorização de registros ativos em casos de conflito de clientes
* Remoção de registros com valores críticos nulos
* Tratamento conservador de inconsistências financeiras
* Padronização para garantir consistência analítica

---

##  Tecnologias Utilizadas

* Python
* Pandas
* Jupyter Notebook

---

##  Possíveis Evoluções

* Criação de dashboards (Power BI / Tableau)
* Implementação de testes automatizados de qualidade de dados
* Orquestração do pipeline (Airflow)
* Armazenamento em banco de dados relacional ou data warehouse

---

##  Conclusão

O pipeline desenvolvido garante dados confiáveis e prontos para análise, permitindo geração de insights e suporte à tomada de decisão.

Além disso, foram aplicadas boas práticas de engenharia de dados e preocupação com privacidade, qualidade e consistência das informações.
