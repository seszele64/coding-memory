# Graphiti Memory MCP - Research Plan

## Overview

Building a Graphiti-based MCP server for coding project memories with:
- **LLM**: Chutes API (zai-org/GLM-4.7-Flash)
- **Embeddings**: OpenRouter (qwen/qwen3-embedding-4b)
- **Ontology**: Specialized for code artifacts and development concepts

---

## Phase 1: Foundation Research

### 1.1 Graphiti Ontology Customization
**Goal**: Understand how to define custom entity types and relationships

**Research Tasks**:
- [ ] Study Graphiti source code for entity extraction prompts
- [ ] Find ontology customization hooks in graphiti-core
- [ ] Document how to extend/override default entity types
- [ ] Research how relationship types are defined and extracted

**Key Questions**:
- Does Graphiti support custom entity schemas?
- Can we override extraction prompts?
- How are entity types validated?

### 1.2 Graphiti Temporal Features
**Goal**: Understand how Graphiti handles entity evolution over time

**Research Tasks**:
- [ ] Study Graphiti's temporal knowledge graph implementation
- [ ] Document how episodes create temporal edges
- [ ] Research entity resolution across time
- [ ] Find patterns for querying historical states

**Key Questions**:
- How does Graphiti track entity changes?
- Can we query "state at time X"?
- How are contradictions handled?

### 1.3 MCP Server Implementation
**Goal**: Understand MCP server patterns for Graphiti

**Research Tasks**:
- [ ] Study existing Graphiti MCP server implementation
- [ ] Document MCP tool patterns for knowledge graphs
- [ ] Research SSE vs stdio transport tradeoffs
- [ ] Find best practices for error handling in MCP

**Key Questions**:
- Is there an official Graphiti MCP server?
- How to structure domain-specific tools?
- How to handle long-running operations?

### 1.4 Database Selection
**Goal**: Choose between FalkorDB/Redis and Neo4j

**Research Tasks**:
- [ ] Compare FalkorDB capabilities for code graphs
- [ ] Compare Neo4j features and performance
- [ ] Research local development setup complexity
- [ ] Evaluate query language expressiveness

**Decision Criteria**:
- Setup complexity for local development
- Query performance for code graph patterns
- Community support and documentation

---

## Phase 2: Ontology Design

### 2.1 Entity Types for Code Artifacts

**Core Entity Types**:
```
CodeArtifact
├── File (path, language, size, last_modified)
├── Function (name, signature, complexity, location)
├── Class (name, methods, properties, location)
├── Module (name, exports, dependencies)
├── Interface (name, methods, location)
└── Test (name, target, status, coverage)

DevelopmentConcept
├── Feature (name, status, description, priority)
├── Bug (title, severity, status, introduced_in)
├── Issue (id, title, status, labels)
├── PullRequest (id, title, status, author)
└── Commit (hash, message, author, timestamp)

ArchitecturalElement
├── Pattern (name, type, description)
├── Decision (title, status, rationale)
├── Dependency (name, version, type)
└── Service (name, type, endpoints)

Person
└── Developer (name, email, role)
```

**Research Tasks**:
- [ ] Finalize entity type definitions
- [ ] Define required/optional properties per type
- [ ] Create JSON schema for each entity
- [ ] Design property indexing strategy

### 2.2 Relationship Types

**Core Relationships**:
```
Structural:
├── CONTAINS (Module → File, Class → Function)
├── IMPORTS (File → Module, Module → Module)
└── EXTENDS (Class → Class, Interface → Interface)

Functional:
├── IMPLEMENTS (Class → Interface, Function → Feature)
├── CALLS (Function → Function)
├── TESTS (Test → Function, Test → Class)
└── DEPENDS_ON (Module → Dependency)

Development:
├── FIXES (Commit → Bug, PullRequest → Bug)
├── INTRODUCES (Commit → Bug, Commit → Feature)
├── AUTHORS (Developer → Commit, Developer → PullRequest)
├── REVIEWS (Developer → PullRequest)
└── REFERENCES (Commit → Issue, PullRequest → Issue)

Architectural:
├── DECISION_ABOUT (Decision → CodeArtifact)
├── USES_PATTERN (CodeArtifact → Pattern)
└── CONSUMES (Service → Service, Module → Service)
```

**Research Tasks**:
- [ ] Finalize relationship type definitions
- [ ] Define relationship properties (e.g., timestamp, context)
- [ ] Design bidirectional relationship handling
- [ ] Create relationship extraction patterns

### 2.3 Extraction Prompts

**Research Tasks**:
- [ ] Design entity extraction prompts for each type
- [ ] Create relationship extraction prompts
- [ ] Add code-specific context patterns (file paths, function signatures)
- [ ] Test prompts with GLM-4.7-Flash

---

## Phase 3: Implementation

### 3.1 Configuration Module
**Tasks**:
- [ ] Create `src/graphiti_config.py` with Chutes/OpenRouter config
- [ ] Implement environment variable handling
- [ ] Add configuration validation
- [ ] Create factory functions for Graphiti client

### 3.2 Ontology Customization
**Tasks**:
- [ ] Implement custom entity type definitions
- [ ] Override/create extraction prompts
- [ ] Add code entity detection (regex for file paths, etc.)
- [ ] Implement semantic enrichment layer

### 3.3 MCP Server
**Tasks**:
- [ ] Create MCP server entry point
- [ ] Implement core tools:
  - `add_memory` - Store code-related episodes
  - `search_memories` - Semantic search
  - `get_entity_history` - Trace entity evolution
  - `find_related_code` - Discover connections
  - `get_architecture_decisions` - Retrieve ADRs
  - `track_bug_evolution` - Bug lifecycle
- [ ] Add error handling and logging
- [ ] Implement configuration for Claude/Cursor

### 3.4 Testing
**Tasks**:
- [ ] Unit tests for configuration
- [ ] Integration tests with test database
- [ ] MCP tool validation tests
- [ ] Performance benchmarks

---

## Phase 4: Validation

### 4.1 Real-World Testing
**Tasks**:
- [ ] Test with actual codebase episodes
- [ ] Validate entity resolution accuracy
- [ ] Test temporal queries
- [ ] Measure retrieval quality

### 4.2 Performance Optimization
**Tasks**:
- [ ] Benchmark embedding generation
- [ ] Optimize batch processing
- [ ] Implement caching strategies
- [ ] Profile graph query performance

---

## Key Research Questions Summary

| Question | Priority | Status |
|----------|----------|--------|
| How to customize Graphiti ontology? | High | Pending |
| Does Graphiti have MCP server? | High | Pending |
| FalkorDB vs Neo4j for code graphs? | Medium | Pending |
| How to handle entity resolution? | High | Pending |
| Best prompts for code entity extraction? | Medium | Pending |

---

## Next Actions

1. **Research Graphiti source code** - Find ontology customization hooks
2. **Search for Graphiti MCP** - Check for existing implementation
3. **Database comparison** - FalkorDB vs Neo4j evaluation
4. **Start ontology design** - Draft entity/relationship schemas

---

## Resources

- Graphiti Docs: https://help.getzep.com/graphiti/
- Graphiti GitHub: https://github.com/getzep/graphiti
- MCP Protocol: https://modelcontextprotocol.io/
- OpenRouter: https://openrouter.ai/api/v1
- Chutes: https://llm.chutes.ai/v1/
