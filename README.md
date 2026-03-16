# ⚙️ Behavior Score CMV - Painel de Observabilidade

[![Live Badge](https://img.shields.io/badge/-Live-2B5482?style=flat-square&logo=streamlit&logoColor=fff)](https://behavior-score-obs.streamlit.app/)
[![Projeto Badge](https://img.shields.io/badge/-project--core-2B5482?style=flat-square&logo=github&logoColor=fff)](https://github.com/rafa-trindade/hackathon-pod-squad3-core)
[![Projeto Badge](https://img.shields.io/badge/-project--ops-2B5482?style=flat-square&logo=github&logoColor=fff)](https://github.com/rafa-trindade/hackathon-pod-squad3-ops)


> Portfólio interativo do sistema de observabilidade desenvolvido no **Hackathon Empresa Telco + Oracle PoD Academy 2025–2026** (Squad 03).  
> Este repositório expõe apenas o painel Streamlit com uma amostra dos relatórios gerados em produção - o projeto completo vive nos repositórios de core e ops abaixo.
 
---
 
## 🔗 Ecossistema do Projeto
 
| Repositório | Descrição |
|---|---|
| [`hackathon-pod-squad3-core`](https://github.com/rafa-trindade/hackathon-pod-squad3-core) | Engine de processamento, arquitetura medalhão e gestão de performance com governança de dados nativa |
| [`hackathon-pod-squad3-ops`](https://github.com/rafa-trindade/hackathon-pod-squad3-ops) | Infraestrutura como código (IaC), orquestração de pipelines e estratégias de Cloud Readiness |
| **[`behavior-score-obs`](https://github.com/rafa-trindade/behavior-score-obs)** | **Painel de observabilidade de pipeline de dados: qualidade, integridade, profiling e FinOps** |
| [`behavior-score-app`](https://github.com/rafa-trindade/behavior-score-app) | Painel interativo de análise de risco de crédito, simulação de política e motor de decisão |
 
---
 
## 🎯 Contexto de Negócio
 
O **Behavior Score CMV v1.0** é executado sobre uma pipeline de dados Medallion (Raw → Bronze → Silver → Gold) orquestrada no Apache Airflow sobre OCI. Este painel de observabilidade expõe os relatórios gerados automaticamente a cada execução - garantindo rastreabilidade completa da qualidade dos dados, integridade das partições, performance do pipeline e custos de infraestrutura.
 
---
 
## 📊 O que este painel mostra
 
### ⚙️ Core Engine
- **Execução | Pipeline** - waterfall de tempo de execução por camada (RAW → BRONZE → SILVER → GOLD) com auditoria passo a passo de cada etapa
- **Análise | Profiling** - estatísticas descritivas, distribuições e metadados de cada tabela por camada
- **Validação | Data Quality** - testes automatizados de qualidade: contratos de dados, integridade de chave, conformidade de schema e eficiência de agregação
- **Estrutura | Integrity** - auditoria de partições por janela temporal com status OK/NOK por tabela
 
### ☁️ Compute & Storage
- Monitoramento do bucket OCI: volume total, cota utilizada, freshness e saúde do storage (fragmentação de arquivos)
- Detalhamento de partições por camada Medallion com tamanho e quantidade de objetos
- Recursos de Compute: status da instância, shape, OCPUs e memória RAM
 
### 📊 FinOps Governance
- Custo total acumulado (ITD) vs budget do squad com barra de progresso
- Breakdown de gastos por serviço OCI
- Trend de consumo diário (DoD) e distribuição percentual por serviço
- Alertas automáticos de orçamento e insights de otimização de custo
 
---
 
## 🏗️ Arquitetura do Projeto Original
 
\```
Apache Airflow (Orquestração)
    └── Pipeline Medallion: Raw → Bronze → Silver → Gold
            ↓
    Geração automática de relatórios JSON por run_id
            ↓
    OCI Object Storage (s3://lake/)
        ├── raw/{entidade}/
        ├── bronze/{entidade}/run_id=YYYYMMDD/ano_mes=YYYYMM/
        ├── silver/{entidade}/run_id=YYYYMMDD/ano_mes=YYYYMM/
        ├── gold/{entidade}/run_id=YYYYMMDD/ano_mes=YYYYMM/
        └── observability/reports/
                ├── run_id=YYYYMMDD/
                │       ├── pipeline_run_YYYYMMDD.log
                │       ├── integrity/
                │       ├── profiling/
                │       └── quality/
                ├── observability_reports_oci_costs.json
                ├── observability_reports_oci_status.json
                └── observability_reports_oci_buckets.json
            ↓
    Streamlit (Painel de Observabilidade)
\```
 
**Stack:** Python · Apache Airflow · DuckDB · OCI · Terraform · Streamlit · Plotly · Pandera
 
---
 
## 📁 Estrutura do Repositório
 
```
behavior-score-obs/
├── .streamlit/
│   └── config.toml                        # Tema e configurações do servidor
├── assets/
│   └── style.css                          # Estilos customizados
├── config/
│   └── data_connections.py                # Stub de conexão (S3 desativado: utiliza apenas amostra local)
├── data/
│   ├── oci_reports/
│   │   ├── observability_reports_oci_costs.json    # Relatório de custos OCI
│   │   ├── observability_reports_oci_status.json   # Status de compute e instâncias
│   │   └── observability_reports_oci_buckets.json  # Relatório de storage
│   └── run_id=YYYYMMDD/
│       ├── integrity/                     # Auditoria de partições por camada
│       ├── profiling/                     # Profiling estatístico por tabela
│       └── quality/                       # Testes de qualidade por camada
└── app.py                                 # Aplicação principal Streamlit
```
 
---
 
## 📝 Nota sobre os dados
 
Os relatórios exibidos neste painel são uma **amostra extraída de uma execução real** da pipeline de produção. Informações sensíveis de negócio foram removidas ou substituídas por valores representativos. A estrutura dos JSONs é idêntica à gerada automaticamente pelo Airflow em cada run.
 
---
 
## 👤 Autor
 
**Rafael Araujo Trindade**  
Data & Analytics Engineer Professional  
[rafa-trindade.github.io](https://rafa-trindade.github.io) · [GitHub](https://github.com/rafa-trindade)