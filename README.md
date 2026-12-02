<div align="center">
  <img src="Images/UPF-logo-color-vertical-complemento.png" alt="Universidade de Passo Fundo" width="200">
  <h1>Natural Language Processing with Disaster Tweets</h1>
  <p><strong>Trabalho final de Machine Learning</strong></p>
  <p>Desafio Kaggle · Classificação de tweets sobre desastres</p>
  Prof. Diego Inácio
  <p><strong>João Vitor Althaus Godoi</strong> · 204929<br>
  <strong>Diogo Godoy Brignoni</strong> · 201027</p>
  <p><a href="https://www.kaggle.com/competitions/nlp-getting-started"><img src="https://www.kaggle.com/static/images/favicon.ico" width="16" height="16" alt="Kaggle"> Acessar o desafio no Kaggle</a></p>
  <p><a href="https://www.youtube.com/watch?v=sLzY7pnRYzM"> Acessar o video no YouTube</a></p>
</div>

## Sobre o desafio

O desafio do Kaggle propõe um problema de classificação binária de texto. A partir do conteúdo de um tweet, o modelo deve prever se ele se refere a um desastre real (`target = 1`) ou a outro assunto (`target = 0`). Por exemplo, um tweet sobre um incêndio real e outro que usa a palavra “incêndio” em sentido figurado podem compartilhar vocabulário e pertencer a classes diferentes. A métrica oficial é o F1 da classe positiva.

## Dados e execução do notebook

Os CSVs originais do Kaggle são baixados separadamente. Os dados preparados ficam no repositório. Para preparar os dados, baixe os arquivos na [aba Data da competição no Kaggle](https://www.kaggle.com/competitions/nlp-getting-started/data). Entre na sua conta e aceite as regras da competição se o Kaggle solicitar.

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
├── 01_preprocessamento.ipynb
├── 02_mlp.ipynb
├── 03_svm.ipynb
└── 04_transformers.ipynb
```

Abra o notebook com a raiz do repositório como diretório de trabalho. As células usam caminhos relativos a essa pasta.


## Fluxo dos notebooks

Use Git LFS para baixar os checkpoints e os embeddings versionados. Após clonar, execute `git lfs pull` na raiz do projeto.

Na raiz do projeto, crie um ambiente virtual e instale as dependências. No Windows, execute estes comandos no PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

No VS Code ou Jupyter, selecione o Python da pasta .venv como kernel e abra o primeiro notebook.

| Notebook | Etapa |
|---|---|
| [01_preprocessamento.ipynb](01_preprocessamento.ipynb) | Limpeza, divisão agrupada e exportação dos textos. As células finais geram os embeddings de text_clean e text_regex para a MLP. |
| [02_mlp.ipynb](02_mlp.ipynb) | Treino e avaliação da MLP com a versão de embeddings selecionada em VERSAO_TEXTO. |
| [03_svm.ipynb](03_svm.ipynb) | Treino e seleção das variantes de TF-IDF + SVM com text_clean. |
| [04_transformers.ipynb](04_transformers.ipynb) | Comparação dos Transformers e execução do BERTweet selecionado. Ative TREINAR para gerar um checkpoint. |

Os arquivos intermediários ficam em NLP-Disaster-tweets/preparados/. text_clean preserva a limpeza básica, e text_regex acrescenta a remoção de URLs, menções e tags simples de HTML. O BERTweet usou text_clean com a normalização do próprio tokenizador. Apenas RoBERTa + regex usou text_regex na comparação.

Cada notebook de modelo pode ser executado após o pré-processamento. Todos gravam as mesmas figuras e tabelas de erros em Images/avaliacao/ e geram o CSV alinhado aos IDs oficiais em Submissions/.
