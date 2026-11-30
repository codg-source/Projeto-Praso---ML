# Projeto Praso — Previsão de Inadimplência de Crédito B2B

Projeto desenvolvido para a disciplina **CIN0144 — Aprendizado de Máquina e Ciência de Dados** do Centro de Informática da Universidade Federal de Pernambuco (**CIn-UFPE**).

**Equipe:** Caio Gouté (`codg@cin.ufpe.br`), Samuel Soares (`sss9@cin.ufpe.br`), Jonas Lima (`jmbl2@cin.ufpe.br`) e Leoncio Neto (`lafn@cin.ufpe.br`).

---

## 🎯 Contexto e Objetivo

O pequeno varejo brasileiro (padarias, mercearias, mercadinhos e lanchonetes) opera sob forte restrição de capital de giro, pois fornecedores tradicionais exigem compras à vista, pedidos mínimos elevados e longos prazos de análise de crédito. A startup B2B **Praso** resolve essa dor oferecendo atacado digital sem pedido mínimo e concessão de crédito instantânea no cadastro pelo CNPJ.

Este projeto desenvolve, compara e audita modelos supervisionados de *credit scoring* para estimar a **probabilidade de inadimplência** em dois cenários complementares do ciclo de vida do cliente:

1. **Modelo de Aplicação (*Cold Start* — Novos Clientes):** Decide a concessão inicial de crédito para **3.000 clientes** usando exclusivamente dados externos pré-cadastro (Receita Federal, birô Serasa, iFood e Google Maps).
2. **Modelo Comportamental (Clientes Recorrentes):** Refina o risco de **664 clientes ativos** combinando o perfil cadastral prévio com variáveis agregadas de **1.977 pedidos históricos** (pontualidade, severidade/tendência de atrasos, volume e ticket).

---

## 📊 Principais Resultados

Foram avaliados e otimizados quatro algoritmos de paradigmas distintos (**Regressão Logística, KNN, Random Forest e XGBoost**) sob *pipelines* Scikit-Learn livres de vazamento de dados (*data leakage*), com calibração pós-treino (*Platt Scaling*), esteiras operacionais em **4 Tiers** e explicabilidade via **SHAP**:

### Cenário de Aplicação (*Cold Start* — Teste Holdout, $N = 600$ | 45 features)
| Modelo | AUC-ROC Base | AUC-ROC Otim. | AUC-ROC (+Platt) | PR-AUC (+Platt) | Brier (+Platt) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **XGBoost (Campeão)** | 0,7894 | **0,7918** | **0,7923** | 0,6317 | **0,1651** |
| Random Forest | 0,7470 | 0,7879 | 0,7886 | **0,6408** | 0,1657 |
| Regressão Logística | 0,7625 | 0,7640 | 0,7644 | 0,6049 | 0,1805 |
| KNN | 0,7100 | 0,7357 | 0,7316 | 0,5653 | 0,1833 |

* **Esteira Operacional (KS = 45,52 p.p.):** Aprovação automática nos Tiers 1+2 cobre **58,3%** dos novos clientes com inadimplência de **14,86%** (vs. 31,33% da base geral); bloqueio no Tier 4 (21,2% da base) evita **45,7%** de todos os *defaults*.

### Cenário Comportamental (Clientes Recorrentes — Teste Holdout, $N = 133$ | 52 features)
| Modelo | AUC-ROC Base | AUC-ROC Otim. | AUC-ROC (+Platt) | PR-AUC (+Platt) | Brier (+Platt) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **XGBoost (Campeão)** | 0,7221 | **0,7980** | **0,7993** | 0,5245 | 0,1347 |
| Random Forest | 0,7803 | 0,7864 | 0,7912 | 0,5747 | **0,1311** |
| Regressão Logística | 0,7861 | 0,7660 | 0,7626 | 0,4940 | 0,1465 |
| KNN | 0,6959 | 0,7238 | 0,7313 | **0,5990** | 0,1340 |

* **Esteira Operacional (KS = 52,86 p.p.):** Tier 1 registra **0,00%** de inadimplência (0/21); Tiers 1+2 retêm **63,9%** da carteira ativa com apenas **8,24%** de *default* (vs. 21,05% da base ativa), enquanto o Tier 4 (12,8% da base) captura **39,3%** das perdas.
* **Explicabilidade (SHAP):** Enquanto no *Cold Start* a decisão depende de Maturidade/Porte (**35,2%**) e Birô Serasa (**28,6%**), nos clientes recorrentes o **Histórico de Pedidos na Praso assume 61,3%** do peso decisório e o Serasa cai para apenas **4,9%**.

---

## 💻 Quer executar este projeto no seu computador?

Para configurar o ambiente do zero (instalação do Python, criação de ambiente virtual, bibliotecas necessárias, download obrigatório dos datasets no Google Classroom e ordem de execução dos notebooks), siga o guia completo:

👉 **[Guia de Instalação e Execução (`COMO_EXECUTAR.md`)](COMO_EXECUTAR.md)**

---

## 📁 Estrutura do Repositório

```text
Projeto-Praso---ML/
├── README.md                                  # Visão geral do projeto
├── COMO_EXECUTAR.md                           # Guia completo de instalação e execução local
├── Clientes/                                  # Fluxo 1: Modelo de Aplicação (Cold Start)
│   ├── 4_Tratamento_Dados_Clientes.ipynb      # Pipeline Scikit-Learn (45 features, sem leakage)
│   ├── EDA/
│   │   ├── EDA_Clientes.ipynb                 # Notebook original de referência
│   │   ├── 1_EDA_Clientes_Univariada.ipynb    # Estrutural, nulos MNAR, target e univariada
│   │   ├── 2_EDA_Clientes_Bivariada.ipynb     # Qui-Quadrado, Mann-Whitney, Heatmap e correlações
│   │   └── 3_EDA_Clientes_Multivariada.ipynb  # Clustermap hierárquico e auditoria de birô
│   └── Modelos/
│       ├── 1_Regressao_Logistica.ipynb        # Base + GridSearchCV
│       ├── 2_KNN.ipynb                        # Base + GridSearchCV
│       ├── 3_Random_Forest.ipynb              # Base + RandomizedSearchCV
│       ├── 4_XGBoost.ipynb                    # Base + RandomizedSearchCV
│       ├── 5_Comparacao_e_Calibracao.ipynb    # Comparativo consolidado + Platt/Isotônica
│       └── 6_Esteira_4_Tiers_e_Explicabilidade_SHAP.ipynb
├── Pedidos/                                   # Fluxo 2: Modelo Comportamental (Recorrentes)
│   ├── 4_Tratamento_Dados_Pedidos.ipynb       # Agregação de pedidos + join cadastral (52 features)
│   ├── EDA/
│   │   ├── EDA_Pedidos.ipynb                  # Notebook original de referência
│   │   ├── 1_EDA_Pedidos_Univariada.ipynb     # Estrutural, cobertura, target pós-join e univariada
│   │   ├── 2_EDA_Pedidos_Bivariada.ipynb      # Qui-Quadrado, Mann-Whitney, Heatmap e correlações
│   │   └── 3_EDA_Pedidos_Multivariada.ipynb   # Clustermap, interação Birô × Praso e anomalias
│   └── Modelos/
│       ├── 1_Regressao_Logistica.ipynb        # Base + GridSearchCV
│       ├── 2_KNN.ipynb                        # Base + GridSearchCV
│       ├── 3_Random_Forest.ipynb              # Base + RandomizedSearchCV
│       ├── 4_XGBoost.ipynb                    # Base + RandomizedSearchCV
│       ├── 5_Comparacao_e_Calibracao.ipynb    # Comparativo consolidado + Platt/Isotônica
│       └── 6_Esteira_4_Tiers_e_Explicabilidade_SHAP.ipynb
└── producao/                                  # Relatório técnico final em LaTeX (IEEEtran)
    ├── texto_final.tex
    └── imagens/                               # Figuras exportadas para compilação no Overleaf
```

> **Nota:** A pasta `data/` (contendo `data/datasets/` com os CSVs brutos e `data/processed*` com os artefatos gerados pelos notebooks) é criada localmente conforme as instruções em [`COMO_EXECUTAR.md`](COMO_EXECUTAR.md).
