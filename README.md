# 📊 Projeto de Análise de Dados – CGE/CE (Módulo 1)

> **Monitoramento, Tratamento e Visualização do Banco de Dados Financeiro da Controladoria e Ouvidoria Geral do Estado (CGE) — Governo do Ceará**  
> *Curso técnico em Análise de Dados | Digital College – Fortaleza*

---

## 🎯 Objetivo
Realizar o processo completo de análise de dados sobre despesas e receitas públicas do Estado do Ceará com base nos dados disponibilizados pela CGE, visando:
- Garantir **transparência e rastreabilidade** das informações financeiras;
- Identificar padrões e anomalias nos gastos públicos;
- Produzir insights acionáveis para apoio à tomada de decisão.

---

## 🛠️ Tecnologias Utilizadas
| Ferramenta        | Finalidade |
|-------------------|------------|
| **PostgreSQL**    | Extração, limpeza, transformação e modelagem relacional dos dados (ETL) |
| **Power BI**      | Criação de dashboards interativos com KPIs financeiros |
| **SQL (ANSI)**    | Consultas avançadas, *joins*, agregações e validação de consistência |

---

## 📁 Estrutura do Projeto

modulo1-cge-ce/
├── dados/ # Dados brutos (ex.: CSVs exportados da CGE)
├── sql/ # Scripts SQL
│ ├── 01_criacao_tabelas.sql
│ ├── 02_limpeza_tratamento.sql
│ └── 03_analise_exploratoria.sql
├── powerbi/ # Arquivo .pbix e especificações de dashboard
│ └── dashboard_cge_ce.pbix
├── README.md # Este arquivo
└── docs/ # (Opcional) Relatório final, prints do dashboard, glossário de variáveis
---

## 🔍 Principais Etapas

1. **Coleta & Documentação**  
   - Fonte oficial: [Portal da Transparência – CGE/CE](https://www.cge.ce.gov.br/)
   - Verificação da licença de uso e periodicidade de atualização.

2. **Tratamento em SQL**  
   - Padronização de colunas (ex: `valor` → `NUMERIC`, `data_empenho` → `DATE`);
   - Tratamento de valores nulos, duplicatas e inconsistências (ex: empenhos com valor negativo);
   - Criação de dimensões (ex: `dim_tempo`, `dim_orgao`) e fato (`fato_despesa`).

3. **Análise & Visualização (Power BI)**  
   - KPIs principais:  
     - Total de empenhos vs. liquidações vs. pagamentos  
     - Gastos por órgão, função e natureza da despesa  
     - Evolução mensal/anual  
   - Filtros interativos: período, órgão, elemento de despesa  
   - Destaque para *outliers* (ex: gastos atípicos em determinado mês/órgão)

---

## 📈 Resultados & Lições Aprendidas
- Capacidade de transformar dados governamentais brutos em **insights claros e visualmente acessíveis**;
- Entendimento prático do ciclo de despesa pública (empenho → liquidação → pagamento);
- Aplicação de boas práticas de modelagem de dados (*star schema*), limpeza robusta e storytelling com dados.

> ✅ *Este projeto reforça meu compromisso com a transparência pública e a análise orientada a impacto — valores essenciais para minha atuação futura em dados e gestão.*

---

## 📬 Contato
Desenvolvido por **Rennê Alpoim**
📧 rennedcastro@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/rennealpoim) *(recomendo incluir!)*  
🎓 Aluno de Análise de Dados — Digital College | Fortaleza

