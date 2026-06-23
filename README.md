# DataMaster - Engenharia de Dados (Pipeline B3)
> Case prático funcional end-to-end desenvolvido para a certificação **Data Advanced**.

Este projeto implementa um pipeline de dados em lote (Batch) focado em dados históricos de cotações diárias de ações da B3 (Bolsa de Valores do Brasil). O objetivo é demonstrar o domínio de boas práticas em ingestão, transformação, governança, segurança e observabilidade usando a plataforma Azure e o ecossistema Databricks Lakehouse.

## 🏗️ Arquitetura de Dados (Medallion Architecture)
O projeto segue o padrão de arquitetura medalhão estruturado no **Azure Data Lake Storage Gen2 (ADLS Gen2)** utilizando **Delta Lake**:

1. **Camada RAW:** Landing Zone imutável (append-only) contendo os dados brutos extraídos das planilhas Excel da B3 em formato colunar Parquet, particionados por data de ingestão.
2. **Camada BRONZE:** Dados lidos do Raw, limpos, com tipos primitivos corrigidos, deduplicação básica aplicados e salvos no formato Delta Lake.
3. **Camada SILVER:** Aplicação de regras de negócio e enriquecimento de dados por domínio. Aqui calculamos indicadores técnicos das ações (variação diária %, média móvel de 7 dias, média móvel de 30 dias e amplitude).
4. **Camada GOLD:** Agregações de negócio de alta performance prontas para o consumo de dashboards e analistas de negócio (ex: Resumo Diário do Mercado, Top 10 Ações por Volume e Performance Semanal).

## 🚀 Tecnologias Utilizadas
* **Orquestração e Extração:** Azure Data Factory (ADF) - responsável por capturar o arquivo de origem e disparar a esteira do Databricks.
* **Processamento:** Azure Databricks (Apache Spark / PySpark).
* **Armazenamento:** Azure Data Lake Storage Gen2 (ADLS Gen2) + Delta Lake (para garantir transações ACID).
* **Segurança e Segredos:** Azure Key Vault integrado via Secret Scope no Databricks.
* **Visualização e Observabilidade:** Databricks SQL Dashboards & Log de execução em tabelas Delta dedicadas.

## 🔐 Práticas de Segurança & Compliance (LGPD)
* **Zero Hardcode:** Gerenciamento de credenciais centralizado e seguro via Azure Key Vault Secret Scope.
* **Mascaramento de Dados:** Simulação de mascaramento de dados sensíveis usando a função Hash SHA-256 para campos restritos.
* **RBAC:** Controle granular de acesso baseado em funções, onde serviços possuem permissões de escrita (Data Contributor) e consumidores analíticos possuem apenas acesso de leitura à camada Gold.
