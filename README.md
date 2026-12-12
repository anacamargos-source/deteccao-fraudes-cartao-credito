# deteccao-fraudes-cartao-credito
Projeto de Machine Learning para identificação de transações fraudulentas em cartões de crédito.

# Detecção de Fraudes em Cartões de Crédito com Machine Learning

# Sobre o projeto

Este projeto tem como objetivo desenvolver e avaliar modelos de Machine Learning para identificar transações fraudulentas em cartões de crédito.

O principal desafio é o forte desequilíbrio da base de dados: apenas aproximadamente **0,17% das transações são fraudulentas**. Por isso, a acurácia isolada não é suficiente para avaliar os modelos.

# Base de dados

Foi utilizada a base pública de transações de cartão de crédito disponibilizada pelo Kaggle e hospedada no Google Cloud:

[Download da base de dados](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

Após a remoção de registros duplicados, a base ficou com:

- 283.726 transações.
- 283.253 transações legítimas.
- 473 transações fraudulentas.

# Preparação dos dados

As principais etapas foram:

- Análise exploratória dos dados.
- Identificação e remoção de registros duplicados.
- Criação da variável `Amount_log` utilizando `np.log1p`.
- Padronização das variáveis `Time` e `Amount_log`.
- Separação dos dados em treino e teste, utilizando `stratify` para preservar a proporção das classes.

# Modelos utilizados

Foram treinados e avaliados três modelos:

- Regressão Logística.
- Random Forest.
- XGBoost.

Também foram utilizadas técnicas de balanceamento de classes, como `class_weight='balanced'` e `scale_pos_weight`.

# Resultados

Comparação dos modelos no conjunto de teste:

| Modelo | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Regressão Logística | 0,0554 | 0,8737 | 0,1041 |
| Random Forest | 0,9855 | 0,7158 | 0,8293 |
| XGBoost | 0,3756 | 0,8421 | 0,5195 |

# Análise dos resultados

- **Regressão Logística:** identificou aproximadamente 87% das fraudes, mas apresentou muitos falsos positivos.
- **Random Forest:** apresentou a maior precisão, com aproximadamente 98,55%, mas deixou de identificar parte das fraudes.
- **XGBoost:** apresentou equilíbrio intermediário entre precisão e recall, identificando aproximadamente 84% das fraudes.

O Random Forest obteve o melhor F1-score, enquanto a Regressão Logística apresentou o maior recall.

# Otimização

Foi utilizado GridSearchCV para ajustar o parâmetro `C` da Regressão Logística, com foco na métrica Recall.

O melhor parâmetro encontrado foi `C=0.01`, com recall médio de aproximadamente 91,25% na validação cruzada.

Também foi testado o ajuste do limiar de decisão para 0,3. Nesse experimento, o recall não apresentou melhora e a precisão diminuiu.

# Importância das variáveis e SHAP

A análise de importância do Random Forest destacou principalmente:

- V14
- V12
- V4
- V10
- V17
- V11

A análise SHAP também apontou a relevância de variáveis como V12, V14, V3, V4, V10 e V11 nas decisões do modelo.

As variáveis V1 a V28 são componentes resultantes de uma transformação PCA. Portanto, não possuem interpretação direta como características originais das transações.

# Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- SHAP
- Google Colab

# Estrutura do projeto

- `deteccao_fraudes_cartao_credito.ipynb`: notebook com análise, preparação, treinamento e avaliação.
- `resultados_projeto.zip`: arquivo compactado com tabelas e gráficos dos resultados.

# Conclusão

O projeto demonstrou que a escolha do modelo depende do objetivo da detecção de fraudes.

Em cenários nos quais deixar passar uma fraude representa um custo elevado, o Recall ganha importância. Por outro lado, uma quantidade muito alta de falsos positivos também pode prejudicar a operação.

O Random Forest apresentou o melhor F1-score neste experimento, enquanto o XGBoost ofereceu uma alternativa intermediária entre precisão e recall.

Este estudo reforçou a importância de avaliar diferentes métricas, tratar o desbalanceamento das classes e utilizar ferramentas de interpretabilidade para compreender as decisões dos modelos.

---

**Projeto desenvolvido para fins de estudo e prática de Machine Learning.**
