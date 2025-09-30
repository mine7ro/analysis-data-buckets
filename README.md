# Data Buckets Analysis

📊 Projeto simples de **análise e segmentação de dados** usando Python e Pandas.  
O objetivo é unir dois arquivos CSV grandes (~50k linhas cada) e classificá-los em **buckets** de acordo com a presença de certos campos (nome, telefone, endereço, profissão).

---

## 🔍 Estrutura dos Buckets

- **Bucket 1** → registros com `nome`, `telefone`, `endereco` e `profissao`
- **Bucket 2** → registros com `nome` e `telefone`
- **Bucket 3** → demais registros (faltando algum dos campos principais)

---

## 🛠️ Tecnologias Utilizadas

- Python 3
- Pandas
- Matplotlib
- Jupyter Notebook

---

## 📂 Estrutura do Projeto
data-buckets-analysis/
│
├── 01_data_preparation.ipynb # Notebook para unir os datasets
├── 02_bucket_analysis.ipynb # Notebook para análise e separação em buckets
│
├── arquivo1.csv
├── arquivo2.csv
├── full_dataset.csv # Arquivo unificado
│
├── Bucket 1.csv
├── Bucket 2.csv
├── Bucket 3.csv
│
├── requirements.txt
└── README.md