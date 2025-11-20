# 🤖 GS - IA & ML: Análise de Produtividade e Hábitos Digitais

## 🎯 Visão Geral

Este projeto investiga como hábitos digitais e fatores de bem-estar influenciam a produtividade real de indivíduos, utilizando o dataset **Social Media vs Productivity**. A partir do notebook entregue (`datatesting.ipynb`), foi construído um pipeline completo de Machine Learning com análise exploratória, pré-processamento, modelagem, validação cruzada e interpretação de resultados.

---

## 👥 Integrantes do Grupo

| Nome Completo  | RM       |
| -------------- | -------- |
| Vinicius Silva | RM553240 |
| Matheus Zottis | RM94119  |
| Victor Didoff  | RM552965 |

---

## 📝 Descrição do Problema

O objetivo principal é determinar quais hábitos digitais e fatores de bem-estar mais influenciam a **Alta Produtividade**, definida como:

**Actual_Productivity_Score > 7**.

O problema pode ser interpretado como uma tarefa de **classificação binária**: alta vs. baixa produtividade.

---

## 💡 Solução Proposta

A solução utiliza técnicas de Machine Learning com foco em interpretabilidade e robustez.

### 🔍 Modelo(s)

Conforme implementado no notebook:

* **Regressão Logística com Regularização L2** (penalização ridge)
* **Validação Cruzada Estratificada (k=5)**

A escolha da Regressão Logística se baseou em:

* Interpretação fácil dos coeficientes
* Bom desempenho para classificação binária
* Resistência ao overfitting quando combinada com regularização

### 🧩 Features Utilizadas

Principais variáveis usadas no treinamento:

* Tempo diário em redes sociais
* Horas de foco
* Horas de sono
* Idade
* Nível de estresse
* Variáveis categóricas transformadas via One‑Hot Encoding (ex.: rede social favorita)
* Indicadores comportamentais e de bem-estar

### 🔄 Fluxo da Solução

1. Análise exploratória (EDA) do dataset
2. Tratamento de dados ausentes e correções
3. Normalização de variáveis numéricas (StandardScaler)
4. One-Hot Encoding para variáveis categóricas
5. Divisão estratificada entre treino e teste
6. Treinamento da Regressão Logística com regularização
7. Validação cruzada (k-fold)
8. Avaliação final com métricas e matriz de confusão
9. Interpretação dos coeficientes para identificar fatores mais relevantes

---

## 📊 Dataset

### 📌 Fonte

Dataset utilizado: **Social Media vs Productivity**.
https://www.kaggle.com/datasets/mahdimashayekhi/social-media-vs-productivity

### 📘 Descrição

O dataset contém informações sobre:

* Hábitos de uso de redes sociais
* Produtividade real
* Indicadores de saúde e bem-estar
* Características demográficas e comportamentais

Possui centenas de instâncias e diversas variáveis numéricas e categóricas.

### 🧼 Limpeza e Pré-Processamento

Realizado no notebook:

* Remoção/tratamento de valores ausentes
* Conversão de tipos
* Normalização de variáveis numéricas
* One-hot encoding para categorias
* Criação de variável alvo binária: **High Productivity**



## 🛠️ Tecnologias Utilizadas

* **Python 3.x**
* **Pandas** – manipulação e limpeza de dados
* **NumPy** – operações matemáticas
* **Matplotlib / Seaborn** – visualizações
* **Scikit-learn** – modelagem, pré-processamento e validação
* **Jupyter Notebook** – ambiente de análise

---

## ⚙️ Instalação e Execução

### 1. Clone o repositório

```bash
git clone https://github.com/vinirex/GS---IA-ML
cd GS-IA-ML
```

### 2. Crie e ative o ambiente virtual

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

### 4. Execute o notebook

```bash
jupyter notebook datatesting.ipynb
```

---

## 📈 Resultados

### 📊 Métricas de Avaliação

O notebook utiliza as seguintes métricas:

* Acurácia
* Precision
* Recall
* F1‑Score
* Matriz de Confusão
* Validação cruzada k-fold

### 🎯 Performance Obtida

Resultados observados no notebook:

* Acurácia estável entre os folds da validação cruzada
* Bom equilíbrio entre precisão e recall
* Baixa taxa de overfitting devido à regularização L2

### 🧠 Conclusões

* O modelo é consistente e confiável para identificar padrões de produtividade.
* Variáveis como **horas de foco**, **níveis de estresse** e **tempo em redes sociais** têm maior impacto na previsão.
* A Regressão Logística se mostrou adequada pela transparência e estabilidade dos coeficientes.

---

# ✔ Documento pronto

Se quiser, posso:

* Gerar um **PDF profissional** deste README,
* Adicionar tabelas automáticas do notebook,
* Inserir diretamente os gráficos,
* Criar versão ABNT ou executiva.

É só pedir!
