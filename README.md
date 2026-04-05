# LangChain4j RAG Example — IA Corporativa com Java

> Demonstrando que IA corporativa não precisa de Python. Java com LangChain4j é production-ready.

## Por que este projeto existe?

O ecossistema de IA generativa é dominado por Python, mas a maioria das empresas corporativas roda Java. Este projeto prova que é possível construir um pipeline RAG (Retrieval-Augmented Generation) completo, robusto e pronto para produção usando Java 21 + Spring Boot 3 + LangChain4j — sem abrir mão de performance, tipagem estática ou integração com o ecossistema empresarial Java.

## Stack Tecnológica

| Camada | Tecnologia |
|---|---|
| Linguagem | Java 21 (Virtual Threads) |
| Framework | Spring Boot 3.3 |
| IA / LLM | LangChain4j 0.31 |
| Vector Store | PostgreSQL 16 + pgvector |
| LLM Provider | OpenAI GPT-4o / Ollama (local) |
| Containerização | Docker + Docker Compose |
| Testes | JUnit 5 + Testcontainers |

## Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│                     INGESTION PIPELINE                       │
│                                                             │
│  Document Source → Parser → Chunker → Embedding Model      │
│       (PDF/TXT)    (Tika)   (sliding)   (text-embedding)    │
│                                    ↓                        │
│                            Vector Store (pgvector)          │
└─────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────┐
│                      QUERY PIPELINE                          │
│                                                             │
│  User Query → Embedding → Similarity Search → Reranking     │
│                   ↓              ↓                          │
│             Query Vector    Top-K Chunks                    │
│                                    ↓                        │
│             Prompt Builder (RAG template + context)         │
│                                    ↓                        │
│                         LLM (GPT-4o / Ollama)               │
│                                    ↓                        │
│                    Response + Source Citations              │
└─────────────────────────────────────────────────────────────┘
```

## Funcionalidades

- **Document Ingestion**: ingestão de PDFs, TXTs e páginas web com chunking configurável
- **Semantic Search**: busca semântica sobre documentos com pgvector (cosine similarity)
- **RAG Pipeline**: pipeline completo de Retrieval-Augmented Generation com citação de fontes
- **Chat Interface**: interface de chat via REST API com histórico de conversa por sessão
- **Guardrails**: filtros de segurança para evitar alucinações e respostas fora do escopo
- **Agentic AI**: agente com ferramentas (tool use) para consultas dinâmicas
- **MCP Support**: suporte ao Model Context Protocol para integração com ferramentas externas

## Conceitos Abordados

| Conceito | Implementação |
|---|---|
| RAG | `RagPipeline.java` — retrieval + augmentation + generation |
| Embeddings | `EmbeddingService.java` — geração e armazenamento de vetores |
| Vector Databases | `PgVectorStore.java` — pgvector com Spring Data |
| Prompt Engineering | `PromptTemplates/` — templates com variáveis tipadas |
| Agentic AI | `DocumentAgent.java` — agente com tools declarativas |
| MCP | `McpToolProvider.java` — integração com Model Context Protocol |

## Como Executar

### Pré-requisitos

- Java 21+
- Docker + Docker Compose
- Chave de API OpenAI (ou Ollama rodando localmente)

### Subir infraestrutura

```bash
docker compose up -d
```

### Configurar variáveis de ambiente

```bash
cp .env.example .env
# Editar .env com sua OPENAI_API_KEY
```

### Rodar a aplicação

```bash
./mvnw spring-boot:run
```

### Ingerir documentos

```bash
curl -X POST http://localhost:8080/api/ingest \
  -F "file=@docs/sample.pdf"
```

### Consultar via chat

```bash
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{"sessionId": "demo", "message": "Explique o conteúdo do documento"}'
```

### Rodar testes

```bash
./mvnw test
```

## ADRs

- [ADR-001: LangChain4j vs Spring AI](docs/adr/ADR-001-langchain4j-vs-spring-ai.md)
- [ADR-002: pgvector vs Pinecone](docs/adr/ADR-002-pgvector-vs-pinecone.md)

## Licença

MIT
