![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Debian](https://img.shields.io/badge/Debian-D70A53?style=for-the-badge&logo=debian&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![Neovim](https://img.shields.io/badge/NeoVim-%2357A143.svg?&style=for-the-badge&logo=neovim&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)

# challenge_telecon_x_2
Challenge Telecon X as part of the program Oracle ONE

### Sobre

Este projeto foi realizado como parte do programa Oracle ONE 2025 de Data Science.

### Estrutura do projeto
o codigo "main" se encontra no diretorio `src`, os arquivos gerados, `outputs`, foram colocados no diretorio `/assets/charts`.

Este projeto utiliza um ambiente virtual python `venv` para compartimentalizar a instalacao e esecucao de bibliotecas relacionas a este projeto.

# Instrucoes de como executar o projeto localmente:

### Create a python Environment
On the root dir of the project open the terminal and run the following command:

```
python3 -m venv venv
```

### Activate the venv

```
source venv/bin/activate
```

### Install jupyter kernel for the virtual environment using the following command:

```
ipython kernel install --user --name=venv
```

### Select the installed kernel when you want to use jupyter notebook in this virtual environment:

![venv_example](/assets/img/venv_kernel_example.png)

---

### Análise Preditiva de Churn: Telecom X – Parte 2

### Descrição do Projeto

Este notebook, [`TelecomX_BR_2.ipynb`](src/TelecomX_BR_2.ipynb), apresenta a segunda etapa do desafio Telecom X, focada na **previsão de churn** (evasão de clientes) utilizando técnicas de ciência de dados e machine learning. O objetivo é construir modelos preditivos capazes de identificar clientes com maior probabilidade de cancelar seus serviços, além de analisar os principais fatores que influenciam a evasão.

### Principais Etapas do Notebook

- **Preparação dos Dados:**  
  - Remoção de colunas irrelevantes.
  - Codificação de variáveis categóricas com `get_dummies`.
  - Análise e tratamento de multicolinearidade (VIF).
  - Seleção de variáveis relevantes via análise de correlação.

- **Análise Exploratória:**  
  - Visualização da distribuição de churn.
  - Análise de correlação entre variáveis e identificação de fatores de risco.

- **Modelagem Preditiva:**  
  - Separação dos dados em treino e teste.
  - Balanceamento das classes com SMOTE.
  - Treinamento e ajuste de hiperparâmetros com GridSearchCV para:
    - Regressão Logística
    - Random Forest

- **Avaliação dos Modelos:**  
  - Métricas: acurácia, precisão, recall, F1-score, AUC-ROC.
  - Curvas ROC e Precision-Recall.
  - Matriz de confusão.
  - Análise de importância das variáveis para ambos os modelos.

- **Conclusões e Estratégias de Retenção:**  
  - Discussão dos fatores mais relevantes para churn.
  - Recomendações práticas para retenção de clientes baseadas nos resultados dos modelos.

### Principais Resultados

- **Modelos Construídos:**  
  - Regressão Logística: melhor recall e AUC-ROC, ideal para identificar clientes em risco.
  - Random Forest: maior acurácia e precisão, útil para reduzir falsos positivos.

- **Fatores de Risco Identificados:**  
  - Tempo de contrato baixo, contratos mensais, uso de fibra óptica, valores mensais elevados e ausência de serviços adicionais aumentam o risco de churn.

- **Recomendações:**  
  - Foco em clientes novos, incentivo à fidelização, melhoria da qualidade da internet e promoção de serviços agregados.

### Como Executar

1. Certifique-se de ter um ambiente Python configurado (veja instruções no [README principal](../README.md)).
2. Instale as dependências necessárias (pandas, numpy, matplotlib, seaborn, scikit-learn, imbalanced-learn, plotly, statsmodels).
3. Execute o notebook [`TelecomX_BR_2.ipynb`](src/TelecomX_BR_2.ipynb) em um ambiente Jupyter.

### Estrutura do Notebook

- O código principal está em [`src/TelecomX_BR_2.ipynb`](src/TelecomX_BR_2.ipynb).
- Os gráficos e outputs podem ser salvos na pasta `/assets/charts` (ajuste os caminhos conforme necessário).

---

Este notebook serve como referência para projetos de previsão de churn, demonstrando boas práticas de preparação de dados, modelagem, avaliação e interpretação de resultados para tomada de decisão em