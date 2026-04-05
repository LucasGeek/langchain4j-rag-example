# ADR-001: LangChain4j vs Spring AI

**Status**: Aceito  
**Data**: 2024-12-01  
**Decisores**: Lucas Albuquerque

## Contexto

Para implementar o pipeline RAG em Java, precisamos de uma biblioteca que abstraia a integração com LLMs, embedding models e vector stores. As duas opções principais no ecossistema Java são LangChain4j e Spring AI.

## Opções Consideradas

### LangChain4j

- Inspirado no LangChain (Python), mas reimplementado para Java idiomático
- API declarativa com `@AiService`, `@Tool`, `@SystemMessage`
- Suporte nativo a: RAG, agents, memory, MCP, guardrails
- Não depende do Spring (pode ser usado standalone)
- Atualizado com frequência, alinhado com evolução do LangChain

### Spring AI

- Projeto oficial do ecossistema Spring
- Integração natural com Spring Boot auto-configuration
- API mais próxima do Spring (familiar para devs Spring)
- Suporte a RAG ainda em amadurecimento (menos opções de reranking, chunking)
- Roadmap mais conservador

## Decisão

Escolhemos **LangChain4j**.

## Justificativa

1. **Cobertura de RAG mais completa**: LangChain4j já tem chunkers, rerankers, e query transformers maduros. Spring AI ainda está construindo essas peças.
2. **Agentic AI nativa**: a API de `@Tool` e o loop de raciocínio do LangChain4j são mais expressivos e testáveis.
3. **MCP**: suporte ao Model Context Protocol já disponível no LangChain4j; Spring AI ainda não tem.
4. **Independência de Spring**: poder usar fora do Spring Boot é útil para testes unitários e CLIs de ingestão.

## Consequências

- Menos auto-configuration do Spring Boot (precisamos definir beans manualmente para alguns componentes).
- Dependência de uma biblioteca menos "oficial" — risco de descontinuação menor que outros projetos, mas existente.
- Necessidade de escrever adaptadores para integrar com Spring Security e Spring Data nos pontos de contato.
