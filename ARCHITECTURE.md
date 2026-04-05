# Architecture — LangChain4j RAG Example

## Visão Geral

Este projeto implementa um pipeline RAG (Retrieval-Augmented Generation) em Java, seguindo Clean Architecture para separar preocupações e facilitar testes e substituição de componentes.

## Camadas

```
src/
  domain/           # Entidades: Document, Chunk, Embedding, ChatSession
  application/      # Use cases: IngestDocument, QueryRag, ManageSession
  infrastructure/   # LangChain4j adapters, pgvector repo, OpenAI client
  presentation/     # Spring MVC controllers, DTOs de request/response
```

### Regras de dependência

- `domain` — zero dependências externas
- `application` — depende apenas de `domain` (interfaces)
- `infrastructure` — implementa interfaces de `domain`, depende de LangChain4j, pgvector
- `presentation` — depende de `application`, nunca acessa infra diretamente

## Componentes Principais

### EmbeddingService

Responsável por transformar texto em vetores de alta dimensão.

```
Text → Tokenizer → Embedding Model (OpenAI/Ollama) → float[] vector (1536 dims)
```

- Usa `EmbeddingModel` da LangChain4j como interface; implementação plugável
- Batch processing para ingestão em lote (até 100 chunks por chamada de API)

### PgVectorStore

Armazenamento e busca de vetores usando pgvector no PostgreSQL.

```sql
CREATE TABLE embeddings (
  id UUID PRIMARY KEY,
  document_id UUID REFERENCES documents(id),
  content TEXT,
  embedding vector(1536),
  metadata JSONB
);

CREATE INDEX ON embeddings USING ivfflat (embedding vector_cosine_ops)
  WITH (lists = 100);
```

- Índice IVFFlat para busca aproximada em O(√n)
- Top-K configurável (padrão: K=5)
- Filtro por metadata (namespace, document_type)

### RagPipeline

Orquestra o fluxo de query:

```
Query → Embed Query → Search pgvector → Rerank → Build Prompt → LLM → Response
```

- Reranking por score de relevância (cosine similarity threshold: 0.75)
- Prompt template com slot para contexto e histórico de sessão
- Citação de fontes embutida na resposta

### DocumentAgent (Agentic AI)

Agente com ferramentas declarativas para consultas multi-step:

```java
@Tool("Busca informações em documentos internos")
public String searchDocuments(String query) { ... }

@Tool("Calcula métricas sobre os dados encontrados")
public String calculateMetrics(String data) { ... }
```

- Loop de raciocínio: Thought → Action → Observation → Answer
- Máximo de 5 iterações por query para evitar loops infinitos

## Decisões Arquiteturais

| Decisão | Escolha | Alternativa Considerada |
|---|---|---|
| Framework IA | LangChain4j | Spring AI |
| Vector Store | pgvector | Pinecone, Weaviate |
| Chunking | Sliding window (512 tokens, overlap 64) | Fixed size, sentence-based |
| LLM local | Ollama | LM Studio |
| Segurança | Content filtering no guardrail layer | Moderation API |

Ver ADRs para justificativas detalhadas.

## Diagrama de Sequência — Query RAG

```
Client          Controller      RagPipeline     PgVector      LLM
  |                 |                |              |           |
  |-- POST /chat -->|                |              |           |
  |                 |-- queryRag() ->|              |           |
  |                 |                |-- embed() -->|           |
  |                 |                |<-- vector ---|           |
  |                 |                |-- search() ->|           |
  |                 |                |<-- chunks ---|           |
  |                 |                |-- rerank()   |           |
  |                 |                |-- buildPrompt()          |
  |                 |                |-- generate() ----------->|
  |                 |                |<-- response -------------|
  |                 |<-- ChatResponse|              |           |
  |<-- 200 JSON ----|                |              |           |
```

## Configuração de Performance

- Virtual Threads habilitadas no Spring Boot 3.2+ (`spring.threads.virtual.enabled=true`)
- Connection pool pgvector: max 20 conexões (HikariCP)
- Cache de embeddings com Caffeine (TTL 1h, max 10k entradas)
- Timeout por request: 30s (LLM pode ser lento)
