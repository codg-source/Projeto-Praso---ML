# Como Executar este Projeto no seu Computador

Este guia explica passo a passo como configurar o ambiente **do zero**, obter as bases de dados necessárias e executar todos os notebooks de análise exploratória, tratamento de dados e modelagem.

---

## 1. Pré-requisitos (Instalação do Zero)

Caso ainda não possua as ferramentas básicas de desenvolvimento Python instaladas:

1. **Python (versão 3.10 ou 3.11 recomendada):**
   * Baixe em [python.org/downloads](https://www.python.org/downloads/).
   * **Importante no Windows:** Na primeira tela do instalador, marque a opção **"Add python.exe to PATH"** antes de clicar em *Install Now*.
   * Para confirmar a instalação, abra o terminal (PowerShell no Windows ou Terminal no Linux/macOS) e execute:
     ```bash
     python --version
     ```
2. **Git** (para clonar o repositório):
   * Baixe em [git-scm.com/downloads](https://git-scm.com/downloads).
3. **Editor para rodar Notebooks (`.ipynb`):**
   * Recomendado: **VS Code** ([code.visualstudio.com](https://code.visualstudio.com/)) com as extensões oficiais **Python** e **Jupyter** instaladas; **ou** utilize o próprio **JupyterLab** no navegador (instalado no passo 3).

---

## 2. Clonar o Repositório e Criar o Ambiente Virtual

No terminal, clone o projeto e acesse a pasta raiz:

```bash
git clone <URL_DO_REPOSITORIO>
cd Projeto-Praso---ML
```

Crie e ative um ambiente virtual (`venv`) para isolar as bibliotecas do projeto:

* **Windows (PowerShell):**
  ```powershell
  python -m venv .venv
  .\.venv\Scripts\Activate.ps1
  ```
  > *Se o PowerShell bloquear a execução de scripts, rode uma vez:* `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

* **Linux / macOS:**
  ```bash
  python3 -m venv .venv
  source .venv/bin/activate
  ```

---

## 3. Instalar as Dependências Python

Com o ambiente virtual ativado, instale todas as bibliotecas utilizadas pelos notebooks:

```bash
pip install --upgrade pip
pip install numpy pandas scipy scikit-learn xgboost shap matplotlib seaborn joblib jupyter jupyterlab ipykernel
```

---

## 4. Baixar e Organizar as Bases de Dados (Obrigatório)

Por questões de confidencialidade acadêmica, os arquivos CSV originais **não estão versionados** neste repositório. Para que os notebooks funcionem, siga exatamente os passos abaixo:

1. Na **raiz do projeto** (`Projeto-Praso---ML/`), crie a pasta `data/` e, dentro dela, a subpasta `datasets/`:
   ```text
   Projeto-Praso---ML/
   └── data/
       └── datasets/
           ├── credito_aplicacao_clientes_final.csv
           └── credito_comportamental_pedidos_final.csv
   ```
   * No terminal (Windows PowerShell):
     ```powershell
     mkdir -p data/datasets
     ```
   * No Linux / macOS:
     ```bash
     mkdir -p data/datasets
     ```

2. Acesse o material oficial da disciplina no Google Classroom e faça o download dos dois arquivos `.csv`:
   * **Link do Google Classroom:** https://classroom.google.com/u/1/c/ODcyMDI5NjIyNzIx/m/ODY5NTE0NzQzNzA0/details
   * ⚠️ **Atenção:** É necessário **estar matriculado na turma e ter acesso autenticado ao Google Classroom da disciplina (CIN0144 — CIn-UFPE)** para visualizar e baixar as bases de dados.

3. Coloque ambos os arquivos dentro de `data/datasets/` mantendo exatamente os nomes originais:
   * `credito_aplicacao_clientes_final.csv`
   * `credito_comportamental_pedidos_final.csv`

---

## 5. Ordem Recomendada de Execução dos Notebooks

Abra o projeto no VS Code (selecionando o kernel `.venv`) ou inicie o JupyterLab com `jupyter lab` na raiz do repositório.

> **Importante:** Execute primeiro os notebooks de **Tratamento de Dados (`4_Tratamento_Dados_*.ipynb`)** antes dos notebooks da pasta `Modelos/`, pois eles geram automaticamente os arquivos processados em `data/processed/` e `data/processed_pedidos/`.

### Fluxo 1 — Modelo de Aplicação (`Clientes/`)
1. **Análise Exploratória (opcional, apenas leitura/diagnóstico):**
   * `Clientes/EDA/1_EDA_Clientes_Univariada.ipynb`
   * `Clientes/EDA/2_EDA_Clientes_Bivariada.ipynb`
   * `Clientes/EDA/3_EDA_Clientes_Multivariada.ipynb`
2. **Pré-processamento (obrigatório antes da modelagem):**
   * `Clientes/4_Tratamento_Dados_Clientes.ipynb` → gera `data/processed/`
3. **Modelos Base + Otimização:**
   * `Clientes/Modelos/1_Regressao_Logistica.ipynb`
   * `Clientes/Modelos/2_KNN.ipynb`
   * `Clientes/Modelos/3_Random_Forest.ipynb`
   * `Clientes/Modelos/4_XGBoost.ipynb`
4. **Comparação, Calibração, Esteira em 4 Tiers e SHAP:**
   * `Clientes/Modelos/5_Comparacao_e_Calibracao.ipynb` → exporta o XGBoost campeão e calibrado
   * `Clientes/Modelos/6_Esteira_4_Tiers_e_Explicabilidade_SHAP.ipynb`

### Fluxo 2 — Modelo Comportamental (`Pedidos/`)
1. **Análise Exploratória:**
   * `Pedidos/EDA/1_EDA_Pedidos_Univariada.ipynb`
   * `Pedidos/EDA/2_EDA_Pedidos_Bivariada.ipynb`
   * `Pedidos/EDA/3_EDA_Pedidos_Multivariada.ipynb`
2. **Pré-processamento (obrigatório antes da modelagem):**
   * `Pedidos/4_Tratamento_Dados_Pedidos.ipynb` → gera `data/processed_pedidos/`
3. **Modelos Base + Otimização:**
   * `Pedidos/Modelos/1_Regressao_Logistica.ipynb`
   * `Pedidos/Modelos/2_KNN.ipynb`
   * `Pedidos/Modelos/3_Random_Forest.ipynb`
   * `Pedidos/Modelos/4_XGBoost.ipynb`
4. **Comparação, Calibração, Esteira em 4 Tiers e SHAP:**
   * `Pedidos/Modelos/5_Comparacao_e_Calibracao.ipynb`
   * `Pedidos/Modelos/6_Esteira_4_Tiers_e_Explicabilidade_SHAP.ipynb`

---

## 6. Solução de Problemas Comuns

* **`FileNotFoundError` ao carregar os CSVs:** Verifique se os dois arquivos estão exatamente em `data/datasets/` com os nomes corretos e se você executou o notebook `4_Tratamento_Dados_*.ipynb` antes da pasta `Modelos/`.
* **Kernel do Jupyter não enxerga as bibliotecas instaladas:** No VS Code, clique no seletor de Kernel (canto superior direito do notebook) e escolha o interpretador dentro da pasta `.venv`.
* **Relatório em LaTeX (`producao/texto_final.tex`):** Pode ser compilado diretamente no [Overleaf](https://www.overleaf.com/) enviando `texto_final.tex` e a pasta `producao/imagens/` com as figuras geradas.
