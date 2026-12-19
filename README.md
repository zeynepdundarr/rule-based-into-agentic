# Case Study: Modernizing a Rule-Based ITSM Workflow into an Agentic AI System


Orion Global Technologies is a fictional multinational with 25,000 employees in 15 countries. Its internal IT department manages access requests, software provisioning, technical incidents and infrastructure service requests. It processes approximately 40,000 tickets per month; 60% are routine requests. All quantitative figures are invented for learning purposes.
The company uses an ITSM platform similar to ServiceNow, a BPMN based (Business Process Model and Notation)  workflow engine, enterprise IAM services, and internal knowledge management systems. An Intelligent IT Operations Transformation initiative to reduce manual ticket handling while retaining established infrastructure and controls.


# Standard `software access` process

Employee submits a request → rules classify it as SOFTWARE_ACCESS → BPMN selects a predefined process → relevant approval is obtained → integration layer provisions access in IAM → ticket is resolved and the employee notified.

This works when requests match expected structures. Difficulties arise when information is missing, several systems disagree, or unforeseen dependencies appear.


# Business problems

A. Rigid orchestration. Predefined BPMN paths do not readily adapt to unexpected conditions. Example: employee department transfer has not synchronized with IAM.

B. Fragmented knowledge. Guidance is dispersed across wikis, PDFs, historical tickets and runbooks; the workflow engine cannot interpret it dynamically.

C. Cross-system dependencies. Many requests need investigation across HR, IAM and operational services, with people manually bridging gaps.

D. Maintenance overhead. New exceptions lead to more rules, routing configurations and workflow revisions.


# Diagram 1: Current system (rule based, deterministic)

```mermaid
flowchart TD
    Step1["1. Employee Request<br/>(ITSM Portal / API)"] --> Step2["2. Rule-Based Classification<br/>(Keyword & Field Rules)"]
    Step2 --> Step3["3. Workflow Engine<br/>(BPMN Predefined Tasks)"]
    Step3 --> Step4{"4. Approval Gateway<br/>(Manager / Security Approval)"}
    
    Step4 -- Rejected --> Reject["Notify Requester &<br/>Close as Rejected"]
    Step4 -- Approved --> Step5["5. Integration Services<br/>(IAM / SaaS / Infrastructure APIs)"]
    
    Step5 --> Step6["6. Update & Close Ticket<br/>(Status & Audit Log)"]
    Reject --> Step6

```


# Diagram 2: Target System (hybrid: agentic AI + deterministic track)
```mermaid
flowchart TD
    %% Step 1: Ingress
    Step1["1. Employee Request<br/>(ITSM Portal / API)"] --> InputGuard["Input Guardrails &<br/>PII Redaction"]

    %% Step 2: Hybrid Classification
    subgraph Step2 ["2. Hybrid Classification & Triage"]
        direction TB
        RuleClass["Rule-Based Classifier<br/>(Keyword & Field Rules)"] --> ConfCheck{"High Confidence<br/>Match?"}
        ConfCheck -- No --> LLMClass["LLM Intent & Entity<br/>Classifier"]
        Knowledge[("Knowledge Base /<br/>Past Tickets (RAG)")] -.-> LLMClass
    end

    InputGuard --> RuleClass
    ConfCheck -- Yes --> RouteCheck{"Request Type?"}
    LLMClass --> RouteCheck

    %% Step 3: Hybrid Workflow Engine
    subgraph Step3 ["3. Hybrid Workflow Engine"]
        direction LR
        
        subgraph DetTrack ["Deterministic Track"]
            BPMN["BPMN Engine<br/>(Predefined Tasks)"]
        end

        subgraph AgentTrack ["Agentic Runtime (ReAct + Reflection)"]
            direction TB
            Orchestrator["Agent Orchestrator<br/>(State & Step Budget)"] <--> Reason["ReAct Reasoning<br/>(Plan & Select Tool)"]
            Reason <--> ActionGeneration["Action generation"] 
            ActionGeneration<--> Critic["Self-Reflection<br/>(Critic & Policy Check)"]
        end
    end

    RouteCheck -- "Standard / Structured" --> BPMN
    RouteCheck -- "Complex / Ambiguous" --> Orchestrator

    %% Tool & Integration Layer
    Orchestrator <--> WorkingMem[("Short term Memory<br/>(Ticket Context)")] 
    Orchestrator <--> WorkingMemLong[("Long term Memory")]
    MCPTool["MCP & Tool Gateway<br/>(Scoped Read/Diagnostic Tools)"]
    Reason <--> MCPTool["MCP/Tool Call Gateway<br/> python interpreter<br/>bash terminal"] --> MCP
    ActionGeneration <-- "Observation" --> ExternalEnvironment["External Environment<br/>Database<br/>APIs<br/>Services<br/>Files"]

    %% Step 4: Risk & Approval Gateway
    BPMN --> RiskEval{"4. Risk & Policy<br/>Approval Gateway"}
    Critic -- "Validated Action Plan" --> RiskEval

    RiskEval -- "High Risk / Privileged" --> HumanApp["Manager / Security<br/>Human Approval"]
    HumanApp -- Rejected --> CloseReject["Log Rejection &<br/>Notify Employee"]
    HumanApp -- Approved --> Step5
    RiskEval -- "Low Risk / Pre-Approved" --> Step5

    %% Step 5: Execution
    Step5["5. Integration Services<br/>(IAM / SaaS / Infrastructure APIs)"] --> Verify["Post-Execution<br/>Verification"]

    %% Step 6: Closure & Observability
    Verify --> Step6["6. Update & Close Ticket<br/>(ITSM Status & Audit Log)"]
    CloseReject --> Step6

    Obs["Agent Observability<br/>(Traces, Prompts, Token & Tool Logs)"]
    Step3 -.-> Obs
    MCP -.-> Obs

```



# Step by step walkthrough:
## Diagram #1 (rule based, deterministic)
1) Employee request: An employee submits a structured catalog form via the ITSM portal or API
2) Rule based classification: A static rule engine inspecst the exact drop down fields pr regex keywords  to map the ticket to a template
3) Workflow engine (BPMN): BPMN engine trigggers a hardcoded sequence of tasks. There is no adaptation if unexpected edge cases appear
4) Approval Gateway: The workflow pauses and sends a static approval task to a predefined manager or security group. If request is rejected, it immediately terminates
5) Integration services: Once approved a deterministic script or API connector executes the exact provisioning call against IAM, SaaS or infrastructure APIs
6) Update and close the Ticket: the system writes a standard status updatre to the ITSM audit lof and notifies the user

## Diagram #2 (hybrid: agentic AI + deterministic track)

1. Input Guardrails: Before any AI touches the ticket an ingress layer strips the sensitive PII (passwords, tokens, personal data) and blocks prompt injection attempts
2. Hybrid Classification:
	1. Fast path: The rule-based Classifier runs first 
	2. If the ticket matches a known template with high confidence, it skips the LLM completely to save cost and latency
	3. AI Path: If the request is unstructured free text, it routes to LLM classifier which uses RAG (past tickets & runbooks) to infer intent and extract entities
3. Hybrid Workflow engine:
	1. Deterministic track (BPMN): Standard requests follow predefined BPMN steps just like Diagram 1
	2. Agentic Track (ReAct and Reflection):
	3. Complex tickets enter a bounded `Agent Orchestrator` (limited by a step/token budget so it cannot loop infinitely)
	4. Working memory: Stores the currrent ticket state, user profile, and tool results across turns
	5. React Reasoning: The model plans a step and calls a read only diagnostic tool via `MCP & Tool gateway` (e.g. checking the user's new Active Driectory department and current Tableau permissions). It observes the result and repeats until it builds a complete resolution plan
	6. Self reflection (Critic): Before the agent is allowed to finish the Critic evaluates the proposed plan against company policy and JSON schemas (verfying it isn't granting access to a standard user. If it fails the Critic sends feedback back to the ReAct loop to self correct
4. Risk & Policy Approval Gateway:
	1. Instead of blindly forcing human approval on everything or letting the AI execute unchecked, a Risk Engine evaluates the action:
		1. Low risk / preapproved actions (e.g., standard read only group membership) proceed automatically
		2. High risk / privileged mutations pause for human Manager or security sign-off, displaying agent's full reasoning to speed up review
5. Integration services & verification:
	1. Approved changes execute through standard `Integration Services` 
	2. A `Post execution Verification` steps confirms the target system actually reflects the change (e.g. pinging the API to verify the user now has access rather then assuming HTTP 200 OK meant success)
6. Closure & observability
	1. The ticket closes with a full audit log. In parallel `Agent Observability` records every prompt, tool argument, token count and Critic check for compliance and debugging
	2

# Key architectural upgrades: What has been changed?
Separating read and write paths:
	The agent uses the MCP & tools for discovery and diagnostics (checking the user group memberships)
Self reflection As Gatekeeper:
	Rather than letting the ReAct loop send the raw plan straight to execution Critic evaluates proposed plan against company policy and schema rules
	
Deterministic fallback: 
Well defined requests (standard software request with valid fields) bypass LLM latency and cost using deterministic track


# Why make this architectural shift?

Eliminating the niche cases requires human intervention:
Traditional BPMN automates 20% of  structured requests well, while the remaining 80% of messy cross system requests bounce between L1/L2 support tickets 
Agentic workflow automate investigation and context gathering phase.

Prevent workflow sprawl:
In deterministic system supporting every combination of software tier, region, department creates unmaintanable spaghett BPMN diagrams
An Agent with access to policy docs (RAG) and  read only tools dynamically figures out the correct entitlement without hardcoded branches

Balancing Autonomy by Enterprise safety:
Purely autonomous agents are too risky for IAM and infrastructural changes, while purely deterministic workflows are too rigid
By placing Critic, MCP & Tools and Risk and Approval gatewat between LLM and write APIs you get AI flexibility without sacrificing compliance or security

Cost and Latency Optimization:
Routing 100% of the tickets through and LLM is slow and expensive
The hybrid triage pattern ensures that simple requests execute in milliseconds on deterministic rules, the LLM compute is reserved for the tickets requiring reasoning


