# Spaceship Titanic — comparação de técnicas de aprendizado supervisionado

**Autores:** Guilherme Reginato e Felipe Picasso

Trabalho prático da disciplina de Aprendizado de Máquina sobre o desafio
[Spaceship Titanic](https://www.kaggle.com/competitions/spaceship-titanic) do Kaggle: prever quais
passageiros foram transportados para outra dimensão (classificação binária, métrica oficial: acurácia).

O projeto faz a análise exploratória dos dados, prepara os atributos sem vazamento de dados e compara,
sob um mesmo protocolo de validação agrupada por grupo de viagem, um baseline e sete tentativas:
Regressão Logística, LightGBM, SVM com kernel RBF, rede neural MLP, k-NN, um ensemble por votação suave
e um ensemble por stacking, além da MLP com limiar de decisão ajustado. Gera os arquivos de submissão
para o Kaggle, as figuras, as tabelas comparativas e (à parte) o relatório.

## Como executar
...