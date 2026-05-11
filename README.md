# Arquitetura RAG com LLMs

Este repositório reúne 3 exemplos de RAG (Retrieval-Augmented Generation) com LangChain, ChromaDB e OpenAI:

- Projeto 1: notebook com perguntas sobre regras de futebol.
- Projeto 2: notebook com perguntas sobre bulas de medicamentos.
- Projeto 3: app Streamlit para consultas de RH com reranking.

## Estrutura

- `Projeto1/Projeto 1.ipynb`
- `Projeto2/Projeto 2.ipynb`
- `Projeto3/Projeto 3.py`
- `requirements.txt`

## Requisitos

- Python 3.10+
- Chave da OpenAI (`OPENAI_API_KEY`)

## Setup (Windows PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install -r requirements.txt
Copy-Item .env.example .env
```

Depois, edite o arquivo `.env` e preencha a sua chave.

## Como executar

### Projeto 1 (Jupyter)

```powershell
jupyter notebook "Projeto1/Projeto 1.ipynb"
```

### Projeto 2 (Jupyter)

```powershell
jupyter notebook "Projeto2/Projeto 2.ipynb"
```

### Projeto 3 (Streamlit)

```powershell
streamlit run "Projeto3/Projeto 3.py"
```

## Observações de versionamento

- PDFs de domínio do projeto permanecem versionados.
- Artefatos locais/gerados (`.venv`, caches e bases Chroma persistidas) devem ficar fora do Git.
