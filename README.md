# projeto_fraudes

1. O problema: Temos um dataset de compras no cartao de crédito, e queremos treinar modelos para detectar fraude, porém a quantidade de fraudes é pequena em relação ao todo da base, portanto precisamos realizar procedimento matematicos para igualar melhor a base.
2. Na preparação dos dados: Usando numpy e o standardscaler corrigimos desproporções. Depois fazemos a divisão dos dados em treinamento para o modelo e dataset de teste..
3. Comparando modelos: Para isso criei duas funções que retornam o report que podemos medir o recall e precisao, além disso uma função para gerar a curva ROC e a curva de precisão e recall.
4. Limiar de decisão e o que o shap mostrou: O modelo escolhido, quando usado os padrões do projeto é o XGBoost com o limiar padrão de 0,5, que teve a melhor precisão, recall e F1. O SHAP mostra que as variaveis V4 e V14 são as mais importantes na decisão do modelo.
5. Padronizei as saídas para funções e coloquei uma variavél no threshold para poder comparar a saída visualizada com outro modelo em um limiar diferente, por fim comparei os limiares para achar o melhor limiar de cada modelo priorizando o recall, só um detalhe, pode retornar limiares com recall muito alto, mas precisao muito baixo, para futuros casos comparar um limite inferior aceitavel de precisao.
