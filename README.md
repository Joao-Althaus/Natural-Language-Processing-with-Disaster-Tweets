<div align="center">
  <img src="Images/UPF-logo-color-vertical-complemento.png" alt="Universidade de Passo Fundo" width="200">
  <h1>Natural Language Processing with Disaster Tweets</h1>
  <p><strong>Trabalho final de Machine Learning</strong></p>
  <p>Desafio Kaggle · Classificação de tweets sobre desastres</p>
  Prof. Diego Inácio
  <p><strong>João Vitor Althaus Godoi</strong> · 204929<br>
  <strong>Diogo Godoy Brignoni</strong> · 201027</p>
  <p><a href="https://www.kaggle.com/competitions/nlp-getting-started"><img src="https://www.kaggle.com/static/images/favicon.ico" width="16" height="16" alt="Kaggle"> Acessar o desafio no Kaggle</a></p>
</div>

## Sobre o desafio

O desafio do Kaggle propõe um problema de classificação binária de texto. A partir do conteúdo de um tweet, o modelo deve prever se ele se refere a um desastre real (`target = 1`) ou a outro assunto (`target = 0`). Por exemplo, um tweet sobre um incêndio real e outro que usa a palavra “incêndio” em sentido figurado podem compartilhar vocabulário e pertencer a classes diferentes. A métrica oficial é o F1 da classe positiva.

## Dados e execução do notebook

Os dados ficam fora do repositório. Para executar `trabalho_final_ml.ipynb`, baixe os arquivos na [aba Data da competição no Kaggle](https://www.kaggle.com/competitions/nlp-getting-started/data). Entre na sua conta e aceite as regras da competição se o Kaggle solicitar.

Crie a pasta `NLP-Disaster-tweets/` na raiz do repositório e extraia nela `train.csv`, `test.csv` e `sample_submission.csv`. A estrutura local deve ficar assim.

```text
Natural-Language-Processing-with-Disaster-Tweets/
├── Images/
│   └── UPF-logo-color-vertical-complemento.png
├── NLP-Disaster-tweets/
│   ├── train.csv
│   ├── test.csv
│   └── sample_submission.csv
├── Submissions/
├── README.md
├── requirements.txt
└── trabalho_final_ml.ipynb
```

Abra o notebook com a raiz do repositório como diretório de trabalho. As células usam caminhos relativos a essa pasta.
