# Segmentação de Clientes com K-Means++

Este repositório contém o projeto final da disciplina de Computação Científica e Análise de Dados, focado na implementação e análise do algoritmo **K-Means** para segmentação de clientes.

O diferencial deste projeto é a implementação da lógica do algoritmo e da inicialização **K-Means++** "do zero" utilizando NumPy, permitindo uma análise profunda sobre estabilidade, convergência e impacto do pré-processamento.

## 📋 Sobre o Projeto

O objetivo principal é entender o ciclo de vida de um problema não supervisionado, desde o pré-processamento até a validação técnica e de negócio. O projeto explora como a escolha de $k$, a inicialização dos centróides e a escala dos dados afetam a Soma dos Erros Quadráticos (SSE).

### Principais Funcionalidades Implementadas:
* **Classe `KMeansPlusPlus` Personalizada:** Implementação manual da lógica de iteração e da estratégia de inicialização probabilística K-Means++.
* **Análise do Cotovelo:** Visualização da variação da SSE para definir o número ideal de clusters.
* **Teste de Estabilidade:** Análise estatística (média e desvio padrão da SSE) para verificar a robustez do algoritmo contra mínimos locais.
* **Comparação de Escala:** Demonstração visual do impacto da padronização (Z-score) no agrupamento.
* **Visualização 3D Interativa:** Gráficos rotacionáveis para interpretação dos clusters nas três dimensões (Idade, Renda, Score).

## 📊 Dataset

O conjunto de dados utilizado é o **Mall customers**.
Cada linha representa um cliente e as variáveis utilizadas para o agrupamento foram:

1.  **Age** (Idade)
2.  **Annual Income (k$)** (Renda Anual)
3.  **Spending Score (1-100)** (Pontuação de Gastos)

## 🛠 Tecnologias Utilizadas

* **Python 3.x**
* **NumPy:** Para álgebra linear e implementação vetorizada do algoritmo.
* **Pandas:** Manipulação e carga dos dados.
* **Matplotlib & Seaborn:** Visualização de dados 2D e curvas.
* **IPyWidgets:** Interatividade para rotação dos gráficos 3D.
* **Scikit-Learn:** Apenas para padronização (`StandardScaler`) e comparação.

## 🔬 Experimentos Realizados

O notebook está estruturado em três experimentos principais, conforme requisitos do projeto:

### 1. Curva do Cotovelo
Execução do algoritmo para $k$ variando de 2 a 10. O gráfico gerado permite identificar o ponto de inflexão onde o ganho de coesão (redução da SSE) diminui, indicando o número ideal de clusters.

### 2. Análise de Estabilidade
Execução repetida (20 vezes) com o $k$ escolhido para medir a variância da SSE e o número médio de iterações até a convergência. Isso valida a eficiência da inicialização K-Means++ em comparação à aleatória.

### 3. Efeito da Escala
Comparação visual e numérica entre rodar o algoritmo nos dados originais vs. dados padronizados. Os resultados demonstram como variáveis de grande magnitude (como Renda Anual) distorcem o cálculo de distância euclidiana se não forem normalizadas.

## 📈 Resultados e Interpretação

Com base na curva do cotovelo, definiu-se **k=4** como o número ideal de clusters para esta análise específica. A visualização 3D revelou a separação dos grupos considerando a variável *Idade*, que muitas vezes fica oculta em plotagens 2D.

Os perfis identificados (Centróides) permitem estratégias de negócio distintas, como campanhas para jovens com alto score de gastos ou fidelização de clientes de alta renda.

## 🚀 Como Executar

1.  Clone este repositório.
2.  Certifique-se de ter o arquivo `Mall_Customers.csv` na raiz do projeto.
3.  Instale as dependências:
    ```bash
    pip install numpy pandas matplotlib seaborn scikit-learn ipywidgets
    ```
4.  Execute o Jupyter Notebook ou abra no Google Colab.