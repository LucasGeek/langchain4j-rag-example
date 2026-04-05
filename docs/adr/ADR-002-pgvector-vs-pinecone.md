# ADR-002: pgvector vs Pinecone

**Status**: Aceito  
**Data**: 2024-12-01  
**Decisores**: Lucas Albuquerque

## Contexto

O pipeline RAG precisa de um vector store para armazenar embeddings e realizar buscas por similaridade. As opções avaliadas foram pgvector (extensão PostgreSQL) e Pinecone (vector database gerenciado na nuvem).

## Opções Consideradas

### pgvector

- Extensão open-source para PostgreSQL
- Sem custo adicional se já há PostgreSQL na infra
- Suporte a índices IVFFlat e HNSW
- Busca exata (sequential scan) ou aproximada (index)
- Transações ACID junto com dados relacionais
- Latência: ~5-15ms para coleções de até 1M vetores com HNSW

### Pinecone

- Vector database gerenciado, serverless
- API simples, sem operações de infra
- Escalável para bilhões de vetores
- Latência: ~10-30ms (rede inclusa)
- Custo: ~$0.096/hora por pod p1.x1 + $0.00000025/vetor/mês
- Vendor lock-in

### Alternativas também consideradas

- Weaviate: open-source, mais complexo de operar
- Qdrant: performático, mas menos integrado com ecossistema Java
- Chroma: voltado para Python, suporte Java limitado

## Decisão

Escolhemos **pgvector**.

## Justificativa

1. **Sem custo adicional**: o projeto já usa PostgreSQL. Adicionar pgvector é uma extensão, não um novo serviço.
2. **Consistência transacional**: embeddings e metadados de documentos ficam no mesmo banco, permitindo JOINs e transações atômicas (ex: deletar documento + seus chunks atomicamente).
3. **Escala suficiente**: para coleções corporativas típicas (< 10M vetores), pgvector com índice HNSW entrega latência P99 < 20ms — aceitável para RAG.
4. **Sem vendor lock-in**: a interface `EmbeddingStore` do LangChain4j abstrai o store; trocar por Pinecone no futuro requer apenas trocar o bean, não a lógica de negócio.
5. **Operação familiar**: equipes Java/Spring já conhecem PostgreSQL; operar pgvector é trivial.

## Consequências

- Para coleções acima de 50M vetores, pgvector pode precisar de tuning agressivo ou migração para solução dedicada.
- O índice IVFFlat requer `VACUUM` e rebuild periódico após grandes inserções. Usamos HNSW como padrão por ser mais estável.
- Queries de similarity search precisam de atenção ao `work_mem` do PostgreSQL para evitar disk spills.
