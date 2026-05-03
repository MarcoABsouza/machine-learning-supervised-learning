# 📈 Projetos de Regressão Linear - Machine Learning

Este repositório contém uma coleção de projetos práticos com foco em **Regressão Linear** (Simples e Múltipla), desenvolvidos como parte dos estudos de Aprendizado Supervisionado (Supervised Learning). O objetivo destes projetos é construir um entendimento sólido sobre análise exploratória de dados (EDA), pré-processamento, treinamento de modelos e métricas de avaliação.

## 🛠️ Tecnologias Utilizadas
* **Python 3**
* **Jupyter Notebook**
* **Pandas** (Manipulação e análise de dados)
* **Scikit-Learn** (Construção e avaliação dos modelos de Regressão Linear)
* **Matplotlib & Seaborn** (Visualização de dados e gráficos)

---

## 📁 Projetos Desenvolvidos

### 1. Previsão de Salário por Anos de Experiência (`predict_salary_by_work_exp`)
* **Descrição:** Este projeto implementa um modelo de **Regressão Linear Simples** para entender a correlação entre os anos de experiência de um profissional e o seu salário.
* **Dataset:** `Salary_Data.csv` (contém as colunas de anos de experiência e salário).
* **Notebook:** `predict_salary_by_exp.ipynb`
* **Análise do Projeto:**
  * **Objetivo:** Estabelecer uma baseline de aprendizado sobre regressão.
  * **Foco Técnico:** Compreensão da relação linear direta entre uma única variável independente (X) e a variável dependente (y). Envolve a interpretação dos coeficientes (intercepto e inclinação da reta) e a avaliação básica utilizando métricas como R² (Coeficiente de Determinação), MAE e RMSE.

### 2. Previsão de Vendas baseada em Marketing (`predict_sales_on_marketing`)
* **Descrição:** Um modelo voltado a prever o retorno em vendas gerado a partir de investimentos em diferentes canais de marketing (ex: TV, Rádio, Jornal).
* **Dataset:** `Advertising.csv`
* **Notebook:** `predit_sales.ipynb`
* **Análise do Projeto:**
  * **Objetivo:** Explorar o impacto de diferentes canais de aquisição nas vendas.
  * **Foco Técnico:** Introdução ao uso de múltiplas variáveis. A Análise Exploratória de Dados (EDA) foca em identificar qual canal de investimento possui maior correlação com a variável alvo (vendas). O projeto mostra como features com baixa correlação podem ser tratadas, além do treinamento e avaliação da capacidade preditiva.

### 3. Previsão de Preços de Imóveis na Califórnia (`predict_property_pricing`)
* **Descrição:** Este é um projeto mais avançado que utiliza **Regressão Linear Múltipla** para prever o valor médio de casas em bairros da Califórnia, com base em diversas características demográficas e imobiliárias.
* **Dataset:** Base de dados imobiliária da Califórnia (California Housing Dataset).
* **Notebook:** `predict_pricing_california.ipynb`
* **Análise do Projeto:**
  * **Objetivo:** Prever valores contínuos baseados em um conjunto de características e lidar com um cenário do mundo real.
  * **Foco Técnico:** Tratamento de datasets mais complexos com múltiplas variáveis (features). Aborda o escalonamento e normalização de dados, tratamento de eventuais valores inconsistentes, análise aprofundada de correlação multivariada, além do diagnóstico do modelo e identificação de padrões mais ocultos nos dados.

---

## 🚀 Como Executar

1. Clone o repositório ou faça o download da pasta.
2. Certifique-se de ter um ambiente Python configurado e com o gerenciador `uv` ou `pip` instalado. Cada projeto conta com a configuração e arquivos `.venv` e dependências já mapeadas (`pyproject.toml` / `uv.lock`).
3. Navegue até a pasta do projeto desejado:
   ```bash
   cd predict_salary_by_work_exp
   ```
4. Instale as dependências (utilize `uv sync` ou conforme a configuração do ambiente local).
5. Abra o Jupyter Notebook correspondente:
   ```bash
   jupyter notebook <nome_do_notebook>.ipynb
   ```
6. Execute as células sequencialmente para replicar a análise e o treinamento do modelo.

## 📝 Conclusões
Estes projetos servem como a base essencial em Machine Learning. Compreender o funcionamento interno da Regressão Linear, as métricas e premissas é o primeiro passo antes de avançar para algoritmos não lineares e redes neurais.
