# Detecção de fraude em cartão de crédito

Projeto de Machine Learning que compara modelos para identificar transações fraudulentas em uma base altamente desbalanceada.

## Base de dados

São 284.807 transações, das quais cerca de 0,17% são fraudes (`Class = 1`). As variáveis `V1` a `V28` são componentes PCA, por isso não correspondem diretamente a atributos da compra. O notebook lê o CSV desta [URL pública](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv).

## Etapas

1. Exploração e preparação dos dados (transformação logarítmica do valor).
2. Divisão estratificada em treino (60%), validação (20%) e teste (20%).
3. Regressão logística como baseline, com análise do limiar de decisão.
4. Random Forest e XGBoost.
5. Busca de hiperparâmetros com Pipeline e GridSearchCV.
6. Comparação dos modelos na validação.
7. Avaliação do modelo escolhido no teste.
8. Importância das variáveis e explicação com SHAP (Random Forest).

## Métricas

Como as fraudes são raras, a acurácia engana. O projeto usa precisão, recall, F1 e average precision.

## Tecnologias

Python, pandas, NumPy, scikit-learn, XGBoost, SHAP e Matplotlib.

## Como executar

No Google Colab, envie o arquivo `deteccao_fraude_cartao_corrigido.ipynb` e execute todas as células em ordem.

Para executar localmente:

```bash
pip install pandas numpy scikit-learn xgboost shap matplotlib jupyter
jupyter notebook deteccao_fraude_cartao_corrigido.ipynb
```

## Limitações e próximos passos

- A divisão é aleatória. Uma divisão temporal, pela coluna `Time`, simularia melhor o uso real.
- O limiar de decisão pode ser ajustado conforme o custo de fraudes perdidas e de alertas falsos.
