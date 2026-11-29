# Projeto-Praso---ML: Previsão de Inadimplência (Praso & CIn-UFPE)

Projeto desenvolvido para a disciplina **CIN0144 - Aprendizado de Máquina e Ciência de Dados** do Centro de Informática da UFPE (CIn - UFPE).

## 🎯 Objetivo
Previsão de inadimplência de varejistas clientes da startup **Praso**, auxiliando na concessão instantânea de crédito e otimização do ciclo de caixa dos pequenos empreendedores.

O projeto avalia dois cenários de concessão:
1. **Modelo de Aplicação (Novos Clientes / Cold Start)**: Previsão com base em dados prévios de cadastro, Receita Federal, birô de crédito (Serasa) e presença digital (iFood e Google Maps).
2. **Modelo Comportamental (Clientes Recorrentes)**: Refinamento de score incorporando o histórico agregado de pedidos, pontualidade de pagamentos e tickets médios.

## 🤖 Algoritmos de Aprendizado de Máquina
Conforme especificação do projeto, serão implementados, tunados e comparados 4 algoritmos:
1. **Regressão Logística** (Baseline linear/probabilístico interpretável)
2. **K-Nearest Neighbors (KNN)** (Modelo baseado em distância)
3. **Random Forest** (Ensemble por Bagging de árvores de decisão)
4. **XGBoost** (Gradient Boosting state-of-the-art para dados tabulares)

## Explicabilidade:
Conforme os ensinamentos da cadeira, é preciso fazer a explicabilidade dos modelos. Destacando a Importância das variáveis e valores SHAP (Feature Importance e Impacto Individual).

## 📁 Estrutura de Diretórios e Notebooks

### 📂 `Clientes/` (Análise Cadastral, Tratamento de Dados e Modelagem)
- `4_Tratamento_Dados_Clientes.ipynb`: Pipeline Scikit-Learn de pré-processamento e engenharia de features oficial.
- **📁 `Clientes/EDA/` (Cadernos de Diagnóstico Exploratório):**
  - `EDA_Clientes.ipynb`: Notebook completo original mantido integralmente para referência e validação cruzada.
  - `1_EDA_Clientes_Univariada.ipynb`: Compreensão estrutural, nulos (MNAR), target e distribuições univariadas.
  - `2_EDA_Clientes_Bivariada.ipynb`: Mapeamento relacional bivariado (Qui-Quadrado, Mann-Whitney U e correlações).
  - `3_EDA_Clientes_Multivariada.ipynb`: Agrupamento hierárquico multivariado (*Clustermap*) e auditoria de qualidade/birô.
- **📁 `Clientes/Modelos/` (Modelagem Preditiva Supervisionada):**
  - `1_Regressao_Logistica.ipynb`: Baseline linear/probabilístico interpretável (ROC-AUC Teste: 0.7625).
  - `2_KNN.ipynb`: Modelo baseado em distância geométrica (ROC-AUC Teste: 0.7100).
  - `3_Random_Forest.ipynb`: Ensemble por Bagging de árvores de decisão (ROC-AUC Teste: 0.7470).
  - `4_XGBoost.ipynb`: Gradient Boosting de alta performance (ROC-AUC Teste: 0.7894).

### 📂 `Pedidos/` (Análise Comportamental)
- `EDA_Pedidos.ipynb`: Análise exploratória e diagnóstico do conjunto transacional de histórico de pedidos e pontualidade de pagamentos (`credito_comportamental_pedidos_final.csv`).

### 📂 `data/` (Documentação e Relatórios Técnicos)
- `Relatorio_Analise_Univariada_Praso.pdf`: Relatório formal de 4 páginas da análise univariada.
- `Relatorio_Analise_Bivariada_Praso.pdf`: Relatório formal de 4 páginas da análise bivariada.
- `Relatorio_Analise_Multivariada_Praso.pdf`: Relatório formal de 4 páginas da análise multivariada e auditoria.
- `CONTEXT_PROJETO.md`: Documento vivo de contexto geral e histórico do projeto.
- `datasets/`: Diretório com as bases de dados brutas originais (inalteradas).
