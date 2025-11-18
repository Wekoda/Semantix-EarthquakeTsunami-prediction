# Semantix: Predição de Terremotos e Tsunamis

## 📝 Descrição do Projeto

Este projeto de **Análise de Dados** e **Machine Learning** tem como objetivo principal prever a ocorrência de **Tsunamis** com base em dados de terremotos. A base de dados utilizada é proveniente do Kaggle. O foco é desenvolver um modelo robusto, avaliando a relação entre diversas variáveis sísmicas (magnitude, profundidade, etc.) e a probabilidade de geração de um tsunami.

***

## ⚙️ Tecnologias e Dependências

O projeto foi desenvolvido em **Python** e utiliza as seguintes bibliotecas:

* **Manipulação e Análise de Dados:** `pandas`, `numpy`
* **Visualização:** `matplotlib.pyplot`, `seaborn`, `plotly.express`, `folium` (para mapas interativos), `mpl_toolkits.mplot3d`
* **Machine Learning (Scikit-learn):** `LabelEncoder`, `train_test_split`, `Pipeline`, `GridSearchCV`, `StandardScaler`
* **Modelagem:** `RandomForestClassifier`, `XGBClassifier`

***

## 📊 Etapas da Análise

O notebook segue o fluxo padrão de um projeto de Machine Learning:

### 1. Carregamento e Inspeção dos Dados
* Carregamento dos dados do arquivo `earthquake_data_tsunami.csv`.
* Inspeção inicial da estrutura (`df.info()`) e tipos de dados.
* Verificação de valores nulos, confirmando que o dataset está **completo** (0.0% de valores nulos).

### 2. Análise Exploratória de Dados (EDA)
Foram realizadas diversas visualizações para entender a distribuição e correlação das variáveis:
* **Mapa Interativo:** Utilização do `folium` para mapear as localizações dos terremotos (latitude e longitude).
* **Gráfico de Violino:** Distribuição da variável `magnitude` em relação à ocorrência de `tsunami`.
* **Mapa de Calor (Heatmap):** Visualização das correlações entre as colunas.
* **Gráfico de Dispersão:** Análise da relação entre `depth` (profundidade) e a ocorrência de `tsunami`.

### 3. Pré-processamento e Feature Engineering
* **Codificação:** Colunas categóricas são codificadas usando **`LabelEncoder`**.
* **Padronização:** Um **`ColumnTransformer`** é utilizado para aplicar o **`StandardScaler`** às features numéricas.
* **Divisão:** Os dados são separados em conjuntos de treino e teste.

### 4. Modelagem e Otimização
* O processo de modelagem é gerenciado por um **`Pipeline`**.
* Otimização de hiperparâmetros através da técnica **Grid Search Cross-Validation (`GridSearchCV`)** para os modelos **Random Forest** e **XGBoost**.

***

## 🏆 Resultados e Avaliação

O modelo final de classificação escolhido, após otimização com `GridSearchCV`, foi o **Random Forest Otimizado**.

### Métrica de Avaliação (AUC)

A performance do modelo foi avaliada utilizando a métrica **Area Under the Curve (AUC)**.

| Métrica | Resultado |
| :---: | :---: |
| **AUC Score (Teste)** | **0.9669** |

A **Curva ROC** associada demonstrou uma alta capacidade de distinção entre terremotos que geram e não geram tsunamis.
