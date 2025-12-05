# C4 Container Diagram - Atlas Agentic AI System

## Overview
This diagram shows the major containers (applications and data stores) that make up the Agentic AI platform.

```mermaid
C4Container
    title Container Diagram - Agentic AI Platform

    Person(user, "User", "Client or IT Admin")

    Container_Boundary(platform, "Agentic AI Platform") {
        Container(webapp, "Web Portal", "ASP.NET Core React", "User interface for monitoring agents and chat")
        Container(botAPI, "Bot Service API", "Azure Bot Framework", "Conversational AI orchestration")
        Container(orchestrator, "Agent Orchestrator", "C# Service", "Coordinates multi-agent workflows")
        Container(mcpServer, "MCP Server", "C# WebAPI", "Model Context Protocol server for agent communication")
        
        Container(securityAgent, "Security Agent", "Python/C#", "Threat detection & incident response")
        Container(infraAgent, "Infrastructure Agent", "Python/C#", "Cloud resource management")
        Container(serviceAgent, "Service Desk Agent", "C#", "Ticket management & user support")
        
        Container(ragEngine, "RAG Engine", "Python/C#", "Vector search, retrieval, re-ranking")
        Container(evalPipeline, "Evaluation Pipeline", "Python", "Model scoring, drift detection, feedback loop")
        
        ContainerDb(vectorDB, "Vector Store", "Azure Cosmos DB for MongoDB", "Embeddings for knowledge retrieval")
        ContainerDb(stateDB, "Agent State Store", "Azure Cosmos DB", "Agent memory, conversation state")
        ContainerDb(metricsDB, "Metrics Store", "Azure Monitor", "Telemetry, logs, traces")
    }

    System_Ext(openai, "Azure OpenAI", "GPT-4, embeddings")
    System_Ext(azure, "Azure Cloud", "Resources to manage")
    System_Ext(external, "External Systems", "ConnectWise, Confluence, SPO")

    Rel(user, webapp, "Uses", "HTTPS")
    Rel(webapp, botAPI, "Sends messages", "HTTPS/WebSocket")
    Rel(botAPI, orchestrator, "Routes requests", "gRPC/HTTP")
    
    Rel(orchestrator, mcpServer, "Agent coordination", "MCP/A2A")
    Rel(orchestrator, securityAgent, "Delegates tasks", "HTTP/gRPC")
    Rel(orchestrator, infraAgent, "Delegates tasks", "HTTP/gRPC")
    Rel(orchestrator, serviceAgent, "Delegates tasks", "HTTP/gRPC")
    
    Rel(securityAgent, ragEngine, "Retrieves context", "HTTP")
    Rel(infraAgent, ragEngine, "Retrieves context", "HTTP")
    Rel(serviceAgent, ragEngine, "Retrieves context", "HTTP")
    
    Rel(ragEngine, vectorDB, "Queries embeddings", "MongoDB protocol")
    Rel(ragEngine, openai, "Generates embeddings", "REST API")
    
    Rel(securityAgent, openai, "LLM inference", "REST API")
    Rel(infraAgent, openai, "LLM inference", "REST API")
    Rel(serviceAgent, openai, "LLM inference", "REST API")
    
    Rel(orchestrator, stateDB, "Reads/writes state", "NoSQL API")
    Rel(evalPipeline, stateDB, "Evaluates interactions", "NoSQL API")
    Rel(evalPipeline, metricsDB, "Records metrics", "REST API")
    
    Rel(securityAgent, azure, "Manages security", "Azure SDK")
    Rel(infraAgent, azure, "Manages infrastructure", "Azure SDK")
    Rel(serviceAgent, external, "Integrates systems", "REST API")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

## Container Descriptions

### Presentation Layer
- **Web Portal**: React SPA with real-time agent monitoring dashboard
- **Bot Service API**: Azure Bot Framework for conversational interface

### Agent Layer
- **Agent Orchestrator**: Implements spawn → observe → act → reconcile lifecycle
- **MCP Server**: Protocol server for secure agent-to-agent communication
- **Security Agent**: Autonomous threat detection, classification, and remediation
- **Infrastructure Agent**: Cloud resource provisioning, auto-scaling, cost optimization
- **Service Desk Agent**: Ticket creation, knowledge retrieval, user support

### AI/ML Layer
- **RAG Engine**: Retrieval-augmented generation with vector search
- **Evaluation Pipeline**: Ground truth scoring, drift detection, feedback loops

### Data Layer
- **Vector Store**: Embeddings for semantic search (Cosmos DB with MongoDB vCore)
- **Agent State Store**: Conversation history, agent memory, planning state
- **Metrics Store**: Observability with Azure Monitor and Application Insights
