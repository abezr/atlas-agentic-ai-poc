# C4 Context Diagram - Atlas Agentic AI System

## Overview
This diagram shows the high-level system context for the Atlas Technica Agentic AI platform.

```mermaid
C4Context
    title System Context - Atlas Agentic AI Platform

    Person(client, "Client User", "Investment firm employee")
    Person(admin, "IT Admin", "Atlas Technica staff")
    
    System(agenticAI, "Agentic AI Platform", "Autonomous AI agents for IT management, cybersecurity, and infrastructure orchestration")
    
    System_Ext(azure, "Azure Cloud", "Infrastructure, VMs, Storage, Networking")
    System_Ext(connectwise, "ConnectWise Manage", "IT service management")
    System_Ext(confluence, "Confluence", "Knowledge base")
    System_Ext(spo, "SharePoint Online", "Document management")
    System_Ext(securityTools, "Security Tools", "SIEM, threat intelligence feeds")
    System_Ext(openai, "Azure OpenAI", "LLM services (GPT-4, embeddings)")
    
    Rel(client, agenticAI, "Interacts via chat, gets incident updates", "HTTPS/WebSocket")
    Rel(admin, agenticAI, "Monitors agents, reviews decisions", "HTTPS")
    
    Rel(agenticAI, azure, "Manages infrastructure, auto-scales resources", "Azure SDK/REST API")
    Rel(agenticAI, connectwise, "Creates/updates tickets, manages workflows", "REST API")
    Rel(agenticAI, confluence, "Retrieves knowledge, documents solutions", "REST API")
    Rel(agenticAI, spo, "Accesses compliance docs, policies", "Graph API")
    Rel(agenticAI, securityTools, "Monitors threats, coordinates response", "REST API/Webhook")
    Rel(agenticAI, openai, "LLM reasoning, classification, generation", "REST API")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

## Key Characteristics

### Users
- **Client Users**: Investment firm employees who interact with AI chatbot for support
- **IT Admins**: Atlas Technica staff who monitor and guide AI agents

### External Systems
- **Azure Cloud**: Primary infrastructure platform
- **ConnectWise Manage**: Ticketing and service management
- **Confluence**: Knowledge base for retrieval-augmented generation (RAG)
- **SharePoint Online**: Compliance documentation and policies
- **Security Tools**: SIEM and threat intelligence integration
- **Azure OpenAI**: Large language model services

### Integration Patterns
- RESTful APIs with OAuth 2.0 authentication
- Webhook subscriptions for event-driven workflows
- MCP/A2A protocols for agent-to-agent communication
