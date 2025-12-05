# C4 Component Diagram - Security Agent

## Overview
Detailed component view of the Security Agent responsible for cybersecurity automation.

```mermaid
C4Component
    title Component Diagram - Security Agent

    Container_Boundary(secAgent, "Security Agent") {
        Component(planner, "Planner", "C#/Python", "Analyzes threats, creates action plans")
        Component(executor, "Executor", "C#", "Executes remediation actions")
        Component(observer, "Observer", "C#", "Monitors security events, logs")
        Component(memory, "Memory Manager", "C#", "Maintains context across incidents")
        
        Component(classifier, "Threat Classifier", "ML Model", "Categorizes security events")
        Component(severity, "Severity Scorer", "ML Model", "Calculates risk scores")
        Component(responder, "Auto-Responder", "Rule Engine", "Executes predefined responses")
        
        Component(fallback, "Fallback Handler", "C#", "Circuit breaker, timeout control")
        Component(validator, "Response Validator", "C#", "Schema validation, confidence threshold")
    }

    ContainerDb(stateDB, "State Store", "Cosmos DB")
    Container(ragEngine, "RAG Engine")
    System_Ext(openai, "Azure OpenAI")
    System_Ext(siem, "SIEM System")
    System_Ext(azure, "Azure Security Center")
    System_Ext(orchestrator, "Orchestrator")

    Rel(observer, siem, "Subscribes to events", "Webhook")
    Rel(observer, azure, "Monitors alerts", "Event Grid")
    Rel(observer, planner, "Sends events", "In-process")
    
    Rel(planner, classifier, "Classifies threat", "In-process")
    Rel(planner, severity, "Scores severity", "In-process")
    Rel(planner, ragEngine, "Retrieves KB articles", "HTTP")
    Rel(planner, openai, "Reasons about response", "REST API")
    Rel(planner, memory, "Loads context", "In-process")
    Rel(planner, executor, "Issues commands", "In-process")
    
    Rel(executor, responder, "Applies rules", "In-process")
    Rel(executor, validator, "Validates actions", "In-process")
    Rel(executor, fallback, "Handles failures", "In-process")
    Rel(executor, azure, "Executes remediation", "Azure SDK")
    Rel(executor, orchestrator, "Escalates to human", "HTTP")
    
    Rel(memory, stateDB, "Persists state", "NoSQL API")
    Rel(validator, stateDB, "Logs validations", "NoSQL API")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

## Component Responsibilities

### Observation
- **Observer**: Monitors security event streams from SIEM and Azure Security Center
- Implements event filtering and deduplication

### Planning
- **Planner**: Orchestrates threat analysis workflow
- **Threat Classifier**: ML model for event categorization (malware, phishing, intrusion, etc.)
- **Severity Scorer**: Risk calculation based on asset criticality and threat indicators
- Retrieves relevant knowledge base articles via RAG
- Uses GPT-4 for reasoning about novel threats

### Execution
- **Executor**: Implements remediation actions
- **Auto-Responder**: Rule-based responses for known threat patterns
- **Response Validator**: Ensures actions meet schema, latency, and confidence requirements
- **Fallback Handler**: Circuit breaker and timeout control for fault tolerance

### Memory
- **Memory Manager**: Maintains agent context across incidents
- Tracks related events and remediation history
