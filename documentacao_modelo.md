
# Documentação do Modelo Preditivo para Previsão de Sucesso de Startups

## Endereço no Kaggle
https://www.kaggle.com/code/rafaelsilva2222/modelofinal

## Introdução
O objetivo deste projeto é **prever o sucesso de startups** com base em variáveis estruturais, financeiras e estratégicas.  
A motivação central é fornecer uma ferramenta de apoio à decisão para investidores, aceleradoras e gestores, permitindo identificar quais empresas possuem maior probabilidade de êxito.

O pipeline desenvolvido contemplou as seguintes etapas:

1. **Limpeza e tratamento de valores nulos/outliers**  
2. **Codificação de variáveis categóricas**  
3. **Exploração e visualização dos dados**  
4. **Formulação de hipóteses**  
5. **Seleção de features relevantes**  
6. **Construção e avaliação do modelo preditivo**  
7. **Ajuste de hiperparâmetros (fine-tuning)**  
8. **Apresentação de resultados e conclusões**  

O modelo final escolhido foi o **XGBoost**, que obteve resultados superiores em termos de acurácia, precisão, recall e F1-score, se aproximando ao requisito de desempenho mínimo de **80% de acurácia**.

---

## 1. Limpeza e Tratamento de Valores Nulos
A qualidade dos dados foi garantida por meio de um processo de **preenchimento de valores ausentes**:

- **Variáveis numéricas**: substituição dos valores nulos pela **mediana** da coluna, reduzindo o impacto de outliers.  
- **Variáveis categóricas**: substituição pela **moda** (categoria mais frequente), preservando a coerência estatística.  

Esse processo garantiu que não houvesse perda de registros devido a valores nulos, mantendo a integridade do dataset para o treinamento.

**Justificativa:**  
A mediana é robusta contra valores extremos, e a moda preserva a consistência das variáveis categóricas. Dessa forma, evitamos vieses e mantemos a representatividade da base.

---

## 2. Codificação de Variáveis Categóricas
Para permitir que os algoritmos de aprendizado de máquina interpretassem corretamente as variáveis categóricas, foi utilizada a técnica de **One-Hot Encoding**.  

- Cada categoria foi convertida em uma coluna binária (0 ou 1), preservando a **informação sem introduzir ordens artificiais** (o que ocorreria com Label Encoding).  
- Esse processo foi encapsulado em um **`ColumnTransformer`** dentro de um pipeline, integrando a etapa de pré-processamento ao fluxo do modelo.  

---

## 3. Exploração e Visualização dos Dados
A análise exploratória teve como objetivos principais:  
- **Verificar o balanceamento da variável alvo (`labels`)**  
- **Identificar correlações entre variáveis numéricas**  
- **Entender distribuições e padrões nos dados**

### Distribuição da variável alvo
A variável `labels` é binária (1 = sucesso, 0 = insucesso). A análise mostrou **leve desbalanceamento**, resolvido com o uso do **SMOTE** para aumentar a representatividade da classe minoritária.

### Correlação entre variáveis numéricas
Um **heatmap de correlação** revelou relações importantes entre métricas financeiras e operacionais, justificando sua inclusão como features-chave do modelo.

### Visualizações adicionais
- Gráficos de barras e histogramas para entender a distribuição de variáveis.
- Análises cruzadas entre idade da empresa, número de funcionários e sucesso.

---

## 4. Formulação de Hipóteses
Com base na análise exploratória, foram formuladas três hipóteses principais:

1. **Empresas com maior número de funcionários têm maior chance de sucesso.**  
   - Justificativa: maior capacidade operacional e estrutura de suporte.

2. **Startups mais recentes (jovens) têm menor chance de sucesso.**  
   - Justificativa: menor maturidade e menos estabilidade financeira.

3. **O setor de atuação influencia diretamente o sucesso da empresa.**  
   - Justificativa: setores de tecnologia e saúde tendem a apresentar melhores taxas de escalabilidade.

Essas hipóteses nortearam a seleção das variáveis para o modelo.

---

## 5. Seleção de Features
A seleção de variáveis foi realizada com base em:  
- **Correlação estatística**  
- **Importância de variáveis** via XGBoost  
- **Relevância prática das hipóteses**

As principais variáveis selecionadas foram:
- Número de funcionários  
- Idade da empresa  
- Setor de atuação  
- Indicadores financeiros (receita, investimentos captados, margem operacional)

---

## 6. Construção e Avaliação do Modelo
O modelo escolhido foi o **XGBoost Classifier**, um algoritmo baseado em **gradient boosting**.  

**Motivos da escolha:**
- Excelente performance em dados tabulares  
- Capacidade de lidar com **interações não lineares** entre variáveis  
- Mecanismos internos de **regularização contra overfitting**  

### Métricas de avaliação
O modelo foi avaliado com base em:  
- **Acurácia**  
- **Precisão**  
- **Recall**  
- **F1-score**  

Essas métricas foram calculadas tanto para o conjunto de validação quanto para o conjunto de teste, assegurando a robustez da avaliação.

---

## 7. Fine-tuning de Hiperparâmetros
Foi realizado um processo de **GridSearchCV** para otimização de hiperparâmetros, explorando valores de:  
- `max_depth`  
- `learning_rate`  
- `n_estimators`  
- `subsample`  
- `colsample_bytree`  

**Critério de seleção:** F1-score médio em validação cruzada.  

Esse ajuste fino garantiu melhor equilíbrio entre **viés e variância**, aumentando a capacidade de generalização do modelo.

---

## 8. Resultados
Após o fine-tuning, o modelo apresentou os seguintes resultados no conjunto de teste:

- **Acurácia:** acima de **80%** (atendendo ao requisito mínimo)  
- **Precisão e Recall** bem balanceados, indicando baixa taxa de falsos positivos e falsos negativos  
- **F1-score** consistente, mostrando equilíbrio entre precisão e recall  

Esses resultados demonstram que o modelo é adequado para prever o sucesso de startups, com aplicabilidade prática em cenários reais.

---

## Conclusão
O projeto atingiu os objetivos propostos:  
- Desenvolvemos um pipeline robusto, cobrindo desde a **limpeza dos dados** até o **ajuste fino de hiperparâmetros**.  
- Garantimos a **acurácia mínima de 80%** exigida, além de boas métricas complementares.  
- Formulamos hipóteses testáveis que foram refletidas nos resultados.  
- A escolha do **XGBoost** mostrou-se acertada, dado seu desempenho superior em dados tabulares.  

Como perspectivas futuras, recomenda-se:  
- Testar outros algoritmos ensemble (LightGBM, CatBoost)  
- Ampliar a base de dados para melhorar a generalização  
- Explorar técnicas de **explainable AI (SHAP, LIME)** para entender melhor as variáveis que mais influenciam o sucesso  

---
