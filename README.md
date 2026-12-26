# Ask2PDF AI

Assistente inteligente de documentos utilizando Inteligência Artificial Generativa e arquitetura RAG (Retrieval-Augmented Generation).

O projeto tem como objetivo permitir que usuários realizem perguntas sobre documentos PDF em linguagem natural, recuperando informações relevantes para gerar respostas contextualizadas e fundamentadas nos documentos.

## Objetivo

Desenvolver uma aplicação de IA que explore, na prática, conceitos de processamento de documentos, embeddings, bancos vetoriais, recuperação semântica, engenharia de prompts e avaliação de sistemas RAG.

## Arquitetura

```mermaid
flowchart LR
    A[PDF] --> B[Extração]
    B --> C[Chunking]
    C --> D[Embeddings]
    D --> E[ChromaDB]
    F[Pergunta] --> G[Embedding]
    G --> E
    E --> H[Contexto]
    H --> I[Gemini - LLM]
    I --> J[Resposta]
```

O pipeline RAG é organizado em módulos independentes, separando as responsabilidades de extração, processamento, indexação, recuperação e geração de respostas.

## Funcionalidades implementadas

- Extração de textos de documentos PDF.
- Tratamento inicial de arquivos inválidos e documentos sem texto.
- Divisão de textos em chunks com overlap configurável.
- Preservação de metadados, incluindo documento e página.
- Geração de embeddings com modelos pré-treinados.
- Armazenamento persistente e temporário de vetores.
- Busca por similaridade semântica.
- Construção de contexto e engenharia de prompts.
- Integração com a API Gemini.
- Geração de respostas fundamentadas no contexto recuperado.
- Integração dos componentes do pipeline RAG.
- Interface web desenvolvida com Streamlit.
- Upload e indexação de documentos PDF pela interface.
- Painel técnico com informações do documento processado.
- Experimentos de avaliação e ajuste de parâmetros.

## Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Python 3.13 | Desenvolvimento da aplicação |
| Poetry | Gerenciamento de dependências |
| PyMuPDF | Extração de documentos PDF |
| Sentence Transformers | Geração de embeddings |
| PyTorch | Execução do modelo |
| ChromaDB | Armazenamento e busca vetorial |
| Gemini API | Geração de respostas |
| Streamlit | Interface web |
| HTML e CSS | Personalização da interface |
| Python-dotenv | Gerenciamento de variáveis de ambiente |
| Git e GitHub | Controle de versão |

## Estratégia de embeddings

O projeto utiliza o modelo `paraphrase-multilingual-MiniLM-L12-v2`, selecionado pelo suporte multilíngue, possibilidade de execução local e geração de vetores de 384 dimensões.

## Configurações do RAG

| Parâmetro | Valor |
|---|---|
| Chunk size | 300 caracteres |
| Chunk overlap | 60 caracteres |
| Dimensão dos embeddings | 384 |
| Top K | 3 |
| Modelo de linguagem | Gemini 3.5 Flash-Lite |

## Experimentos e avaliação

Durante o desenvolvimento, foram realizados experimentos para avaliar a influência do tamanho dos chunks sobre o processamento dos embeddings.

| Configuração | Inicial | Atual |
|---|---:|---:|
| Chunk size | 500 | 300 |
| Overlap | 100 | 60 |
| Total de chunks | 21 | 34 |
| Chunks acima do limite de tokens | 13 | 0 |

A alteração dos parâmetros eliminou o truncamento no documento de teste. Também foram identificadas limitações na recuperação semântica e a influência da formulação das perguntas sobre os resultados.

Adicionalmente, foi realizado um teste de indexação com um documento PDF de 27 páginas, resultando em 294 chunks com embeddings de 384 dimensões.

Esses experimentos representam uma avaliação inicial, que será ampliada durante o desenvolvimento.

## Estrutura do projeto

```text
ask2pdf-ai/
├── .streamlit/
│   └── config.toml
├── app/
│   ├── assets/
│   │   ├── logo.svg
│   │   └── waves.svg
│   ├── app.py
│   └── styles.css
├── data/
│   ├── raw/
│   └── vector_db/
├── docs/
│   ├── arquitetura.md
│   └── experimentos.md
├── evaluation/
├── src/
│   ├── config.py
│   ├── extraction.py
│   ├── chunking.py
│   ├── embeddings.py
│   ├── vector_store.py
│   ├── retrieval.py
│   ├── prompts.py
│   ├── generation.py
│   └── rag.py
├── tests/
├── .gitignore
├── poetry.lock
├── pyproject.toml
└── README.md
```

## Documentação

- [Arquitetura e decisões técnicas](docs/arquitetura.md)
- [Experimentos e resultados](docs/experimentos.md)

## Status do projeto

O projeto encontra-se em desenvolvimento, com o pipeline RAG implementado e validado inicialmente por meio de testes no terminal.

A interface web já permite o upload, processamento e indexação de documentos PDF, além da visualização de informações técnicas.

As próximas etapas incluem integração do chat com o pipeline RAG, gerenciamento do histórico de conversas, apresentação das referências, testes automatizados, avaliação da qualidade das respostas e deploy da aplicação.

## Autor

**Elias Santos Silva**

Estudante de Inteligência Artificial e Machine Learning e do curso Técnico em Desenvolvimento de Sistemas.

[GitHub](https://github.com/elias-ml-dev) | [LinkedIn](https://linkedin.com/in/elias-santos-dev)