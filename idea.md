Implementation Plan: Graphiti with Custom LLM/Embedding Providers
Summary
This plan details how to integrate Graphiti (a temporal knowledge graph library) with custom providers:
- Embeddings: OpenRouter API with qwen/qwen3-embedding-4b
- LLM: Chutes API with Zai-org/GLM-4.7-Flash or MiniMaxAI/MiniMax-M2.5-TEE
Both providers offer OpenAI-compatible APIs, which simplifies integration with Graphiti's OpenAIGenericClient.
---
1. API Compatibility Analysis
1.1 OpenRouter API (Embeddings)
| Property | Value |
|----------|-------|
| Base URL | https://openrouter.ai/api/v1 |
| Authentication | Bearer token via Authorization header |
| Embedding Endpoint | /embeddings (OpenAI-compatible) |
| Model ID | qwen/qwen3-embedding-4b |
| Pricing | $0.02 per million input tokens (output is free for embeddings) |
| Context Length | 32,768 tokens |
| Embedding Dimension | Typically 1024 (verify on OpenRouter) |
1.2 Chutes API (LLM)
| Property | Value |
|----------|-------|
| Base URL | https://llm.chutes.ai/v1/ |
| Authentication | X-API-Key header or CHUTES_API_KEY env var |
| Endpoint | /chat/completions (OpenAI-compatible) |
| Models Available | zai-org/GLM-4.7-Flash, MiniMaxAI/MiniMax-M2.1-TEE (M2.5 likely available) |
Pricing Estimates:
| Model | Input (per 1M tokens) | Output (per 1M tokens) |
|-------|---------------------|------------------------|
| GLM-4.7-Flash | ~$0.38 | ~$1.70 |
| MiniMax-M2.1-TEE | ~$0.15 | ~$0.60 |
1.3 Graphiti Custom Provider Support
Graphiti supports OpenAI-compatible services via OpenAIGenericClient. The key configuration parameters:
- base_url: Custom API endpoint
- api_key: Provider API key
- model: Main model name
- small_model: Smaller model for lightweight operations
- response_format: JSON mode for structured outputs
---
2. Graphiti Configuration
2.1 Required Environment Variables
# Chutes API (LLM)
CHUTES_API_KEY=your-chutes-api-key
# OpenRouter API (Embeddings)
OPENROUTER_API_KEY=your-openrouter-api-key
# Database (FalkorDB/Redis or Neo4j)
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=your-redis-password
# OR for Neo4j:
# NEO4J_URI=bolt://localhost:7687
# NEO4J_USER=neo4j
# NEO4J_PASSWORD=your-neo4j-password
2.2 Python Configuration Code
Create a new configuration module at graphiti_config.py:
# graphiti_config.py
from graphiti_core import Graphiti
from graphiti_core.llm_client.openai_generic_client import OpenAIGenericClient
from graphiti_core.llm_client.config import LLMConfig
from graphiti_core.embedder.openai import OpenAIEmbedder, OpenAIEmbedderConfig
# === Chutes LLM Configuration ===
CHUTES_LLM_CONFIG = LLMConfig(
    api_key="your-chutes-api-key",
    model="zai-org/GLM-4.7-Flash",  # Or MiniMaxAI/MiniMax-M2.1-TEE
    small_model="zai-org/GLM-4.7-Flash",  # Use same for cost efficiency
    base_url="https://llm.chutes.ai/v1/",
)
llm_client = OpenAIGenericClient(config=CHUTES_LLM_CONFIG)
# === OpenRouter Embeddings Configuration ===
EMBEDDING_CONFIG = OpenAIEmbedderConfig(
    api_key="your-openrouter-api-key",
    embedding_model="qwen/qwen3-embedding-4b",
    base_url="https://openrouter.ai/api/v1",
    embedding_dim=1024,  # Verify actual dimension
)
embedder = OpenAIEmbedder(config=EMBEDDING_CONFIG)
# === Initialize Graphiti ===
graphiti = Graphiti(
    uri="bolt://localhost:7687",  # Or Redis URI for FalkorDB
    db_type="neo4j",              # Or "falkordb"
    password="your-password",
    llm_client=llm_client,
    embedder=embedder,
    # Optional: cross_encoder for reranking
    # cross_encoder=...
)
---
3. Implementation Steps (Atomic)
Step 1: Install Dependencies
# Core Graphiti dependencies
pip install graphiti-core
# OpenAI SDK (required for OpenAI-compatible clients)
pip install openai
# Additional for async support
pip install asyncio
Verify in pyproject.toml or create new dependencies:
graphiti-core>=0.1.0
openai>=1.0.0
Step 2: Update Environment Configuration
Add to .env:
# Chutes API
CHUTES_API_KEY=your-chutes-api-key
# Override/extend existing OpenRouter (embeddings only)
OPENROUTER_API_KEY=your-openrouter-api-key
# Graphiti specific
GRAPHITI_LLM_MODEL=zai-org/GLM-4.7-Flash
GRAPHITI_EMBEDDING_MODEL=qwen/qwen3-embedding-4b
GRAPHITI_EMBEDDING_DIM=1024
# Database
REDIS_HOST=localhost
REDIS_PORT=6379
Step 3: Create Graphiti Configuration Module
Create src/graphiti_config.py or graphiti_config.py:
"""
Graphiti configuration with custom LLM/embedding providers.
"""
import os
from functools import lru_cache
from graphiti_core import Graphiti
from graphiti_core.llm_client.openai_generic_client import OpenAIGenericClient
from graphiti_core.llm_client.config import LLMConfig
from graphiti_core.embedder.openai import OpenAIEmbedder, OpenAIEmbedderConfig
@lru_cache()
def get_llm_config() -> LLMConfig:
    """Get LLM configuration for Chutes."""
    return LLMConfig(
        api_key=os.environ.get("CHUTES_API_KEY", ""),
        model=os.environ.get("GRAPHITI_LLM_MODEL", "zai-org/GLM-4.7-Flash"),
        small_model=os.environ.get("GRAPHITI_LLM_MODEL", "zai-org/GLM-4.7-Flash"),
        base_url="https://llm.chutes.ai/v1/",
    )
@lru_cache()
def get_embedding_config() -> OpenAIEmbedderConfig:
    """Get embedding configuration for OpenRouter."""
    embedding_dim = int(os.environ.get("GRAPHITI_EMBEDDING_DIM", "1024"))
    return OpenAIEmbedderConfig(
        api_key=os.environ.get("OPENROUTER_API_KEY", ""),
        embedding_model=os.environ.get("GRAPHITI_EMBEDDING_MODEL", "qwen/qwen3-embedding-4b"),
        base_url="https://openrouter.ai/api/v1",
        embedding_dim=embedding_dim,
    )
def create_graphiti_client(
    db_uri: str = None,
    db_type: str = "falkordb",  # or "neo4j"
    db_password: str = None,
) -> Graphiti:
    """Create and configure Graphiti client with custom providers."""
    
    # Get database config from environment
    db_uri = db_uri or os.environ.get("REDIS_URL", "redis://localhost:6379")
    db_password = db_password or os.environ.get("REDIS_PASSWORD", "")
    
    if db_type == "neo4j":
        db_uri = os.environ.get("NEO4J_URI", "bolt://localhost:7687")
        db_password = os.environ.get("NEO4J_PASSWORD", "")
    
    return Graphiti(
        uri=db_uri,
        db_type=db_type,
        password=db_password,
        llm_client=OpenAIGenericClient(config=get_llm_config()),
        embedder=OpenAIEmbedder(config=get_embedding_config()),
    )
Step 4: Test Configuration
Create a test file tests/test_graphiti_config.py:
import pytest
from graphiti_config import create_graphiti_client, get_llm_config, get_embedding_config
def test_llm_config():
    """Test LLM configuration is valid."""
    config = get_llm_config()
    assert config.base_url == "https://llm.chutes.ai/v1/"
    assert config.model == "zai-org/GLM-4.7-Flash"
def test_embedding_config():
    """Test embedding configuration is valid."""
    config = get_embedding_config()
    assert config.base_url == "https://openrouter.ai/api/v1"
    assert config.embedding_model == "qwen/qwen3-embedding-4b"
@pytest.mark.asyncio
async def test_graphiti_initialization():
    """Test Graphiti client can be created."""
    # Skip if no actual database available
    client = create_graphiti_client()
    assert client is not None
Step 5: Docker Integration (Optional)
If using Docker, add to your docker-compose.yml:
services:
  graphiti:
    build: .
    environment:
      - CHUTES_API_KEY=${CHUTES_API_KEY}
      - OPENROUTER_API_KEY=${OPENROUTER_API_KEY}
      - GRAPHITI_LLM_MODEL=zai-org/GLM-4.7-Flash
      - GRAPHITI_EMBEDDING_MODEL=qwen/qwen3-embedding-4b
      - REDIS_URL=redis://redis:6379/0
    depends_on:
      - redis
---
4. MCP Integration Plan
4.1 MCP Server Configuration
Graphiti provides an MCP server. To configure it with your custom providers:
Option A: Environment Variables (simpler)
# In your MCP server environment
export CHUTES_API_KEY=your-chutes-key
export OPENROUTER_API_KEY=your-openrouter-key
export GRAPHITI_LLM_MODEL=zai-org/GLM-4.7-Flash
export GRAPHITI_EMBEDDING_MODEL=qwen/qwen3-embedding-4b
export NEO4J_URI=bolt://localhost:7687
export NEO4J_PASSWORD=your-password
Option B: Custom MCP Server Wrapper
Create a custom MCP server that uses your Graphiti configuration:
# graphiti_mcp_custom.py
"""Custom MCP server with Chutes/OpenRouter providers."""
import os
from graphiti_config import create_graphiti_client
from graphiti_mcp_server import graphiti_mcp_server
# Initialize with custom providers
graphiti = create_graphiti_client(
    db_uri=os.environ.get("NEO4J_URI", "bolt://localhost:7687"),
    db_type="neo4j",
    db_password=os.environ.get("NEO4J_PASSWORD", ""),
)
# Use graphiti instance with MCP server...
4.2 Claude Desktop Configuration
Add to ~/Library/Application Support/Claude/claude_desktop_config.json:
{
  mcpServers: {
    graphiti-knowledge-graph: {
      transport: stdio,
      command: uv,
      args: [
        run,
        --directory,
        /path/to/your/project,
        graphiti_mcp_server.py,
        --transport,
        stdio
      ],
      env: {
        CHUTES_API_KEY: your-chutes-key,
        OPENROUTER_API_KEY: your-openrouter-key,
        GRAPHITI_LLM_MODEL: zai-org/GLM-4.7-Flash,
        GRAPHITI_EMBEDDING_MODEL: qwen/qwen3-embedding-4b,
        NEO4J_URI: bolt://localhost:7687,
        NEO4J_USER: neo4j,
        NEO4J_PASSWORD: your-password
      }
    }
  }
}
4.3 Cursor IDE Configuration
For Cursor, use SSE transport:
{
  mcpServers: {
    graphiti-knowledge-graph: {
      url: http://localhost:8000/sse
    }
  }
}
Start the MCP server with SSE:
uv run graphiti_mcp_server.py --transport sse --port 8000
---
5. Cost & Performance Analysis
5.1 Cost Estimates
| Component | Model | Input Cost | Output Cost | Notes |
|-----------|-------|------------|-------------|-------|
| Embeddings | qwen3-embedding-4b | $0.02/M tokens | $0 | ~2.5B tokens processed |
| LLM (Flash) | GLM-4.7-Flash | ~$0.38/M | ~$1.70/M | Entity extraction |
| LLM (TEE) | MiniMax-M2.1-TEE | ~$0.15/M | ~$0.60/M | Alternative |
Example Workload Cost (1000 episodes, ~500 chars each):
- Embedding 500K tokens: ~$0.01
- LLM extraction (assume 100K tokens): ~$0.04-0.15
- Total: ~$0.05-0.16 per 1000 episodes
5.2 Latency Expectations
| Operation | Expected Latency |
|-----------|-----------------|
| Embedding generation | 200-500ms (network dependent) |
| LLM entity extraction | 1-3s (depends on model) |
| Graph search | 50-200ms |
5.3 Performance Recommendations
1. Use caching: Enable Redis caching for embeddings
2. Batch embeddings: Process multiple texts in one request
3. Use smaller LLM for simple tasks: Configure small_model appropriately
4. Consider connection pooling: For high throughput
---
6. Verification & Testing Plan
6.1 Integration Tests
# tests/test_graphiti_integration.py
import pytest
@pytest.mark.asyncio
async def test_add_episode_with_custom_providers():
    """Test adding an episode with custom LLM/embedding providers."""
    client = create_graphiti_client()
    
    # Add a test episode
    episode = await client.add_episode(
        episode_text="John works at Google and lives in San Francisco.",
        source="test"
    )
    
    assert episode is not None
    
    # Search should return relevant results
    results = await client.search_nodes(query="John Google")
    assert len(results) > 0
6.2 Smoke Test Script
# Test script to verify configuration
python -c "
from graphiti_config import get_llm_config, get_embedding_config
llm = get_llm_config()
emb = get_embedding_config()
print(f'LLM Base URL: {llm.base_url}')
print(f'LLM Model: {llm.model}')
print(f'Embeddings Base URL: {emb.base_url}')
print(f'Embeddings Model: {emb.embedding_model}')
print('Configuration OK!')
"
---
7. Risk Assessment & Alternatives
7.1 Risks
| Risk | Mitigation |
|------|------------|
| Chutes API stability | Add fallback to OpenRouter LLM |
| Model compatibility | Test structured output JSON generation |
| Rate limiting | Implement retry logic with exponential backoff |
| Embedding dimension mismatch | Verify dimension with test call |
7.2 Alternative Approaches
1. Use LiteLLM as proxy: LiteLLM supports both Chutes and OpenRouter with unified API
2. Local embedding model: Use sentence-transformers as fallback
3. Ollama for LLM: Run local models if API is unavailable
---
Next Actions
1. Get API keys: Sign up for Chutes and OpenRouter accounts
2. Verify embedding dimension: Call OpenRouter API to confirm qwen3-embedding-4b output dimension
3. Create configuration module: Implement graphiti_config.py
4. Test with Neo4j/Redis: Ensure database connectivity
5. Run integration tests: Verify entity extraction works
6. Configure MCP server: Set up Claude Desktop/Cursor integration
---
Quick Reference
# Key URLs
OpenRouter: https://openrouter.ai/api/v1
Chutes: https://llm.chutes.ai/v1/
Graphiti Docs: https://help.getzep.com/graphiti/
# Model IDs
Embeddings: qwen/qwen3-embedding-4b
LLM (Flash): zai-org/GLM-4.7-Flash
LLM (TEE): MiniMaxAI/MiniMax-M2.1-TEE
