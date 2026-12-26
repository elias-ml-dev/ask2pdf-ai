# Arquitetura do projeto

O Ask2PDF AI utiliza a arquitetura RAG para recuperar
informações de documentos PDF e gerar respostas contextualizadas.

## Fluxo de processamento

```mermaid
flowchart TD
    A[PDF] --> B[Extração de texto]
    B --> C[Chunking]
    C --> D[Embeddings]
    D --> E[ChromaDB]
    F[Pergunta] --> G[Embedding da pergunta]
    G --> E
    E --> H[Contexto recuperado]
    H --> I[Construção do prompt]
    I --> J[Gemini - LLM]
    J --> K[Resposta]
```

## Módulos

| Arquivo | Responsabilidade |
|---|---|
| config.py | Centralização das configurações |
| extraction.py | Extração de texto dos PDFs |
| chunking.py | Divisão de textos com overlap |
| embeddings.py | Geração de vetores |
| vector_store.py | Armazenamento vetorial |
| retrieval.py | Busca semântica |
| prompts.py | Construção dos prompts |
| generation.py | Integração com o Gemini e geração de respostas |
| rag.py | Orquestração do pipeline RAG |
| app/app.py | Interface web e integração com o pipeline |
| app/styles.css | Personalização visual da interface |

## Decisões técnicas

- Poetry para gerenciamento de dependências.
- Sentence Transformers pela execução local e suporte ao português.
- ChromaDB para armazenamento persistente, temporário e busca vetorial.
- PyMuPDF para extração de texto dos documentos PDF.
- Gemini API para geração de respostas contextualizadas.
- Streamlit para desenvolvimento da interface web.
- Configurações centralizadas para facilitar ajustes e experimentos.
- Variáveis de ambiente para gerenciamento da chave de API.
- Coleções vetoriais com identificadores únicos para cada documento processado pela interface.
- Organização modular para facilitar manutenção e testes.

## Processamento de documentos

Na interface web, os documentos enviados são armazenados
temporariamente durante o processamento.

Após a extração do texto, divisão em chunks e geração dos
embeddings, os vetores são indexados em uma coleção
temporária do ChromaDB.

O estado da sessão do Streamlit mantém as informações
do documento processado e os recursos necessários
para utilização do pipeline RAG.

A integração do chat com o pipeline ainda está em
desenvolvimento.

## Evolução do projeto

Em 26/12/2026, o projeto foi renomeado de DocMind AI
para Ask2PDF AI, com o objetivo de estabelecer uma
identidade própria e evitar confusão com outras
aplicações de nome semelhante.

A alteração não modificou a arquitetura, as
funcionalidades ou os objetivos do projeto.