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

### 📂 `Clientes/` (Análise Cadastral e Tratamento de Dados)
- `EDA_Clientes.ipynb`: Notebook completo original mantido integralmente para referência e validação cruzada.
- `1_EDA_Clientes_Univariada.ipynb`: Compreensão estrutural, mapeamento de valores faltantes (MNAR), análise da variável alvo e estatísticas descritivas univariadas (paramétricas, não-paramétricas e diversidade).
- `2_EDA_Clientes_Bivariada.ipynb`: Mapeamento relacional bivariado contra o target em 3 frentes (Qui-Quadrado/Cramér's V, Mann-Whitney U e matrizes de correlação Spearman/Pearson).
- `3_EDA_Clientes_Multivariada.ipynb`: Agrupamento hierárquico multivariado (*Clustermap* com dendrograma duplo) e auditoria de qualidade/inconsistências de birô.
- `4_Tratamento_Dados_Clientes.ipynb`: Pipeline de pré-processamento Scikit-Learn e engenharia de features orientada às evidências da EDA.

### 📂 `Pedidos/` (Análise Comportamental)
- `EDA_Pedidos.ipynb`: Análise exploratória e diagnóstico do conjunto transacional de histórico de pedidos e pontualidade de pagamentos (`credito_comportamental_pedidos_final.csv`).

### 📂 `data/` (Documentação e Relatórios Técnicos)
- `Relatorio_Analise_Univariada_Praso.pdf`: Relatório formal de 4 páginas da análise univariada.
- `Relatorio_Analise_Bivariada_Praso.pdf`: Relatório formal de 4 páginas da análise bivariada.
- `Relatorio_Analise_Multivariada_Praso.pdf`: Relatório formal de 4 páginas da análise multivariada e auditoria.
- `CONTEXT_PROJETO.md`: Documento vivo de contexto geral e histórico do projeto.
- `datasets/`: Diretório com as bases de dados brutas originais (inalteradas).
