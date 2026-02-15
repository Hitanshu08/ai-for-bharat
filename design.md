# Design Document: Automated Refund & Return Follow-Up Agent

## Overview

The Automated Refund & Return Follow-Up Agent is a serverless, event-driven AI system built on AWS that automates the entire lifecycle of refund and return cases for Indian e-commerce customers. The system employs a hybrid reactive-proactive agent architecture, leveraging Amazon Bedrock for LLM capabilities, DynamoDB for scalable storage, and Step Functions for workflow orchestration.

The design follows a microservices pattern with clear separation of concerns:
- **Case Management Service**: Handles case CRUD operations and state management
- **Agent Service**: Provides LLM-powered conversation and decision-making
- **Policy Engine**: Maintains and queries marketplace policies using RAG
- **Orchestration Service**: Manages proactive follow-ups and escalations
- **Notification Service**: Handles multi-channel customer communications
- **Analytics Service**: Tracks patterns, metrics, and system health

The architecture is designed to scale from 1,000 to 100,000 cases while maintaining sub-second response times and optimizing LLM token costs through intelligent caching and context management.

## Architecture

### System Architecture

The system follows an event-driven serverless architecture on AWS:

```mermaid
graph TB
    subgraph "Client Layer"
        WebApp[React Web App]
        Mobile[Mobile App]
        WhatsApp[WhatsApp]
    end
    
    subgraph "API Layer"
        APIGateway[API Gateway]
        WebSocket[WebSocket API]
    end
    
    subgraph "Application Layer"
        CaseAPI[Case Management Lambda]
        AgentAPI[Agent Lambda]
        NotificationAPI[Notification Lambda]
        AnalyticsAPI[Analytics Lambda]
    end
    
    subgraph "Orchestration Layer"
        StepFunctions[Step Functions]
        EventBridge[EventBridge]
        SQS[SQS Queues]
    end
    
    subgraph "AI/ML Layer"
        Bedrock[Amazon Bedrock]
        RAG[RAG System]
        VectorDB[Vector Database]
    end
    
    subgraph "Data Layer"
        DynamoDB[(DynamoDB)]
        S3[(S3)]
        ElastiCache[ElastiCache]
    end
    
    subgraph "External Services"
        SNS[SNS]
        SES[SES]
        WhatsAppAPI[WhatsApp Business API]
    end
    
    WebApp --> APIGateway
    Mobile --> APIGateway
    WhatsApp --> APIGateway
    
    APIGateway --> CaseAPI
    APIGateway --> AgentAPI
    WebSocket --> AgentAPI
    
    CaseAPI --> DynamoDB
    CaseAPI --> S3
    CaseAPI --> EventBridge
    
    AgentAPI --> Bedrock
    AgentAPI --> RAG
    AgentAPI --> ElastiCache
    
    EventBridge --> StepFunctions
    EventBridge --> SQS
    
    StepFunctions --> AgentAPI
    StepFunctions --> NotificationAPI
    
    RAG --> VectorDB
    RAG --> Bedrock
    
    NotificationAPI --> SNS
    NotificationAPI --> SES
    NotificationAPI --> WhatsAppAPI
    
    AnalyticsAPI --> DynamoDB
```

### Agent Architecture

The agent follows a hybrid reactive-proactive pattern:

**Reactive Mode**: Responds to customer messages and marketplace updates
**Proactive Mode**: Initiates follow-ups based on SLA tracking and delay detection

```mermaid
graph LR
    Input[Customer Message] --> IntentClassifier[Intent Classifier]
    IntentClassifier --> ContextRetrieval[Context Retrieval]
    ContextRetrieval --> Memory[Conversation Memory]
    ContextRetrieval --> CaseData[Case Data]
    ContextRetrieval --> PolicyEngine[Policy Engine]
    
    Memory --> AgentCore[Agent Core LLM]
    CaseData --> AgentCore
    PolicyEngine --> AgentCore
    
    AgentCore --> ResponseGenerator[Response Generator]
    AgentCore --> ActionPlanner[Action Planner]
    
    ActionPlanner --> Escalation[Escalation Logic]
    ActionPlanner --> FollowUp[Schedule Follow-Up]
    ActionPlanner --> UpdateCase[Update Case State]
    
    ResponseGenerator --> Output[Customer Response]
```

### Event-Driven Workflow

```mermaid
sequenceDiagram
    participant Customer
    participant API
    participant CaseService
    participant EventBridge
    participant StepFunctions
    participant Agent
    participant Notification
    
    Customer->>API: Create Case
    API->>CaseService: Store Case
    CaseService->>EventBridge: Emit CaseCreated Event
    EventBridge->>StepFunctions: Start Follow-Up Workflow
    EventBridge->>Notification: Send Confirmation
    
    StepFunctions->>StepFunctions: Wait for SLA Checkpoint
    StepFunctions->>Agent: Generate Follow-Up Message
    Agent->>Notification: Send to Marketplace
    
    Customer->>API: Send Message
    API->>Agent: Process Message
    Agent->>CaseService: Update Case
    CaseService->>EventBridge: Emit CaseUpdated Event
```

## Components and Interfaces

### 1. Case Management Service

**Responsibilities:**
- CRUD operations for cases
- Case state management
- Proof file handling
- Case search and filtering

**API Endpoints:**

```typescript
POST /cases
  Request: { marketplace, orderId, issueDescription, customerContact, issueCategory }
  Response: { caseId, status, createdAt, slaDeadline }

GET /cases/{caseId}
  Response: { case, conversationHistory, proofs, timeline }

PUT /cases/{caseId}
  Request: { status?, escalationScore?, closureConfidence? }
  Response: { case }

POST /cases/{caseId}/proofs
  Request: multipart/form-data with files
  Response: { proofIds, urls }

GET /cases?status={status}&marketplace={marketplace}
  Response: { cases[], pagination }
```

**DynamoDB Schema:**

```typescript
Table: Cases
  PK: CASE#{caseId}
  SK: METADATA
  Attributes:
    - caseId: string
    - customerId: string
    - marketplace: string
    - orderId: string
    - issueDescription: string
    - issueCategory: string
    - status: enum (open, in_progress, escalated, resolved, closed)
    - escalationScore: number
    - closureConfidence: number
    - slaDeadline: timestamp
    - createdAt: timestamp
    - updatedAt: timestamp
    - proofUrls: string[]
    - metadata: object

Table: Cases (GSI: CustomerIndex)
  PK: CUSTOMER#{customerId}
  SK: CREATED_AT#{timestamp}
```

### 2. Agent Service

**Responsibilities:**
- Multi-turn conversation handling
- Intent classification
- Response generation
- Action planning
- Context management

**Core Functions:**

```typescript
interface AgentService {
  processMessage(caseId: string, message: string): Promise<AgentResponse>
  generateFollowUp(caseId: string): Promise<FollowUpMessage>
  classifyIntent(message: string): Promise<Intent>
  calculateEscalationScore(caseId: string): Promise<number>
  assessClosureConfidence(caseId: string): Promise<number>
}

interface AgentResponse {
  message: string
  intent: Intent
  actions: Action[]
  updatedEscalationScore?: number
  suggestedNextSteps?: string[]
}

enum Intent {
  STATUS_INQUIRY = "status_inquiry",
  PROVIDE_INFORMATION = "provide_information",
  ESCALATION_REQUEST = "escalation_request",
  COMPLAINT = "complaint",
  RESOLUTION_CONFIRMATION = "resolution_confirmation"
}

interface Action {
  type: "update_case" | "schedule_followup" | "escalate" | "notify_customer"
  payload: object
}
```

**LLM Prompt Structure:**

```typescript
interface PromptContext {
  systemPrompt: string  // Role and capabilities
  policyContext: string  // Relevant marketplace policies from RAG
  caseContext: string    // Case details and current state
  conversationHistory: Message[]  // Recent conversation (token-limited)
  userMessage: string    // Current customer message
}

// System Prompt Template
const SYSTEM_PROMPT = `
You are an AI agent helping Indian e-commerce customers with refund and return cases.

Your capabilities:
- Understand marketplace-specific policies
- Track SLA timelines and escalate when needed
- Communicate professionally and empathetically
- Detect repetition and delays
- Provide accurate status updates

Guidelines:
- Always reference case ID in responses
- Cite policy sources when applicable
- Acknowledge customer frustration
- Be proactive about escalation when warranted
- Keep responses concise and actionable
`
```

### 3. Policy Engine (RAG System)

**Responsibilities:**
- Store and index marketplace policies
- Retrieve relevant policy sections
- Update policy embeddings
- Provide policy citations

**Architecture:**

```typescript
interface PolicyEngine {
  queryPolicy(marketplace: string, issueType: string, query: string): Promise<PolicyResult>
  updatePolicyDocument(marketplace: string, document: string): Promise<void>
  inferSLA(marketplace: string, issueType: string): Promise<SLAInfo>
}

interface PolicyResult {
  relevantSections: PolicySection[]
  confidence: number
  sources: string[]
}

interface PolicySection {
  content: string
  source: string
  relevanceScore: number
}
```

**Vector Database Schema:**

```typescript
Collection: MarketplacePolicies
  Document:
    - id: string
    - marketplace: string
    - policyType: string (refund, return, exchange)
    - content: string
    - embedding: vector
    - metadata: {
        lastUpdated: timestamp,
        source: string,
        version: string
      }
```

**RAG Workflow:**

1. Embed user query using Bedrock embeddings
2. Perform vector similarity search in policy collection
3. Retrieve top-k relevant policy sections (k=3)
4. Inject policy context into LLM prompt
5. Generate response with policy-aware reasoning
6. Include source citations in response

### 4. Orchestration Service (Step Functions)

**Responsibilities:**
- Schedule proactive follow-ups
- Manage SLA-based workflows
- Coordinate escalation processes
- Handle retry logic

**Follow-Up Workflow:**

```json
{
  "Comment": "Proactive Follow-Up Workflow",
  "StartAt": "WaitForCheckpoint",
  "States": {
    "WaitForCheckpoint": {
      "Type": "Wait",
      "TimestampPath": "$.nextFollowUpTime",
      "Next": "CheckCaseStatus"
    },
    "CheckCaseStatus": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:getCaseStatus",
      "Next": "IsCaseResolved"
    },
    "IsCaseResolved": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.status",
          "StringEquals": "resolved",
          "Next": "EndWorkflow"
        },
        {
          "Variable": "$.status",
          "StringEquals": "closed",
          "Next": "EndWorkflow"
        }
      ],
      "Default": "CheckSLAStatus"
    },
    "CheckSLAStatus": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:calculateSLAProgress",
      "Next": "ShouldEscalate"
    },
    "ShouldEscalate": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.slaProgress",
          "NumericGreaterThan": 0.8,
          "Next": "TriggerEscalation"
        }
      ],
      "Default": "GenerateFollowUp"
    },
    "GenerateFollowUp": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:generateFollowUpMessage",
      "Next": "SendFollowUp"
    },
    "SendFollowUp": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:sendToMarketplace",
      "Next": "ScheduleNextFollowUp"
    },
    "ScheduleNextFollowUp": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:calculateNextFollowUpTime",
      "Next": "WaitForCheckpoint"
    },
    "TriggerEscalation": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:escalateCase",
      "Next": "NotifyCustomer"
    },
    "NotifyCustomer": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:sendNotification",
      "End": true
    },
    "EndWorkflow": {
      "Type": "Succeed"
    }
  }
}
```

### 5. Notification Service

**Responsibilities:**
- Multi-channel message delivery
- Template management
- Delivery tracking
- Retry logic

**Notification Channels:**

```typescript
interface NotificationService {
  sendEmail(recipient: string, template: string, data: object): Promise<void>
  sendWhatsApp(phoneNumber: string, template: string, data: object): Promise<void>
  sendSMS(phoneNumber: string, message: string): Promise<void>
}

interface NotificationTemplate {
  id: string
  channel: "email" | "whatsapp" | "sms"
  subject?: string
  body: string
  variables: string[]
}
```

**WhatsApp Templates:**

```typescript
const WHATSAPP_TEMPLATES = {
  CASE_CREATED: {
    name: "case_created",
    body: "Your refund case {{caseId}} for order {{orderId}} on {{marketplace}} has been registered. We'll track it for you. Track: {{dashboardLink}}"
  },
  STATUS_UPDATE: {
    name: "status_update",
    body: "Update on case {{caseId}}: {{statusMessage}}. Next action: {{nextAction}}. View details: {{dashboardLink}}"
  },
  ESCALATION: {
    name: "escalation",
    body: "Your case {{caseId}} has been escalated for faster resolution. Our team is actively working on it. Track: {{dashboardLink}}"
  },
  RESOLUTION_CONFIRMATION: {
    name: "resolution_confirmation",
    body: "Great news! Your case {{caseId}} appears resolved. Please confirm: {{confirmLink}} or dispute: {{disputeLink}}"
  }
}
```

### 6. Analytics Service

**Responsibilities:**
- Pattern detection (repetition, delays)
- Metrics aggregation
- Dashboard data
- Reporting

**Key Metrics:**

```typescript
interface SystemMetrics {
  // Volume Metrics
  totalCases: number
  activeCases: number
  casesCreatedToday: number
  
  // Performance Metrics
  averageResolutionTime: number
  slaComplianceRate: number
  escalationRate: number
  
  // Quality Metrics
  customerSatisfactionScore: number
  resolutionAccuracy: number
  repetitionDetectionRate: number
  
  // Cost Metrics
  llmTokensUsed: number
  costPerCase: number
  monthlyOperatingCost: number
}

interface CaseAnalytics {
  caseId: string
  repetitionCount: number
  delayDuration: number
  escalationScore: number
  conversationTurns: number
  tokensUsed: number
}
```

## Data Models

### Case Entity

```typescript
interface Case {
  // Identity
  caseId: string
  customerId: string
  
  // Marketplace Info
  marketplace: Marketplace
  orderId: string
  
  // Issue Details
  issueDescription: string
  issueCategory: IssueCategory
  
  // Status
  status: CaseStatus
  escalationScore: number
  closureConfidence: number
  
  // Timeline
  createdAt: Date
  updatedAt: Date
  slaDeadline: Date
  resolvedAt?: Date
  closedAt?: Date
  
  // Supporting Data
  proofUrls: string[]
  conversationSummary: string
  
  // Metadata
  metadata: {
    repetitionCount: number
    delayDuration: number
    followUpCount: number
    lastFollowUpAt?: Date
    escalatedAt?: Date
    escalationReason?: string
  }
}

enum Marketplace {
  AMAZON_INDIA = "amazon_india",
  FLIPKART = "flipkart",
  MEESHO = "meesho",
  MYNTRA = "myntra",
  AJIO = "ajio"
}

enum IssueCategory {
  REFUND_NOT_RECEIVED = "refund_not_received",
  RETURN_PICKUP_PENDING = "return_pickup_pending",
  WRONG_REFUND_AMOUNT = "wrong_refund_amount",
  RETURN_REJECTED = "return_rejected",
  DAMAGED_PRODUCT = "damaged_product",
  MISSING_PRODUCT = "missing_product"
}

enum CaseStatus {
  OPEN = "open",
  IN_PROGRESS = "in_progress",
  AWAITING_CUSTOMER = "awaiting_customer",
  AWAITING_MARKETPLACE = "awaiting_marketplace",
  ESCALATED = "escalated",
  RESOLVED = "resolved",
  CLOSED = "closed"
}
```

### Conversation Memory Model

```typescript
interface ConversationMemory {
  caseId: string
  messages: Message[]
  summary: string
  tokensUsed: number
  lastUpdated: Date
}

interface Message {
  messageId: string
  timestamp: Date
  sender: "customer" | "agent" | "marketplace" | "system"
  content: string
  intent?: Intent
  entities?: Entity[]
  metadata: {
    channel: string
    tokensUsed?: number
    modelVersion?: string
  }
}

interface Entity {
  type: "order_id" | "amount" | "date" | "marketplace" | "status"
  value: string
  confidence: number
}
```

**Memory Management Strategy:**

1. **Full History Storage**: Store complete conversation in DynamoDB
2. **Working Memory**: Keep last 10 messages in ElastiCache for fast access
3. **Context Window**: Include last 5 messages in LLM prompts (token-limited)
4. **Summarization**: Generate summary every 20 messages to compress context
5. **Archival**: Move conversations older than 90 days to S3 Glacier

```typescript
interface MemoryManager {
  getRecentMessages(caseId: string, count: number): Promise<Message[]>
  getSummary(caseId: string): Promise<string>
  addMessage(caseId: string, message: Message): Promise<void>
  generateSummary(caseId: string): Promise<string>
  getContextForLLM(caseId: string, maxTokens: number): Promise<string>
}
```

### SLA Configuration Model

```typescript
interface SLAConfig {
  marketplace: Marketplace
  issueCategory: IssueCategory
  expectedResolutionDays: number
  checkpoints: SLACheckpoint[]
}

interface SLACheckpoint {
  percentComplete: number  // 0.5 = 50% of SLA time
  action: "notify" | "followup" | "escalate"
  escalationScoreIncrease: number
}

// Example SLA Configurations
const SLA_CONFIGS: SLAConfig[] = [
  {
    marketplace: Marketplace.AMAZON_INDIA,
    issueCategory: IssueCategory.REFUND_NOT_RECEIVED,
    expectedResolutionDays: 7,
    checkpoints: [
      { percentComplete: 0.5, action: "followup", escalationScoreIncrease: 10 },
      { percentComplete: 0.8, action: "escalate", escalationScoreIncrease: 30 },
      { percentComplete: 1.0, action: "escalate", escalationScoreIncrease: 50 }
    ]
  },
  {
    marketplace: Marketplace.FLIPKART,
    issueCategory: IssueCategory.RETURN_PICKUP_PENDING,
    expectedResolutionDays: 5,
    checkpoints: [
      { percentComplete: 0.6, action: "followup", escalationScoreIncrease: 15 },
      { percentComplete: 0.9, action: "escalate", escalationScoreIncrease: 40 }
    ]
  }
]
```

### Escalation Scoring Model

```typescript
interface EscalationScoreCalculation {
  baseScore: number
  factors: EscalationFactor[]
  totalScore: number
  threshold: number
  shouldEscalate: boolean
}

interface EscalationFactor {
  name: string
  weight: number
  value: number
  contribution: number
}

// Escalation Score Formula
function calculateEscalationScore(case: Case, analytics: CaseAnalytics): number {
  const factors = [
    {
      name: "SLA Breach",
      weight: 40,
      value: case.slaDeadline < new Date() ? 1 : 0
    },
    {
      name: "SLA Progress",
      weight: 20,
      value: calculateSLAProgress(case)
    },
    {
      name: "Repetition Count",
      weight: 15,
      value: Math.min(analytics.repetitionCount / 3, 1)
    },
    {
      name: "Delay Duration",
      weight: 15,
      value: Math.min(analytics.delayDuration / 7, 1)
    },
    {
      name: "Case Value",
      weight: 10,
      value: normalizeCaseValue(case.metadata.orderValue)
    }
  ]
  
  const totalScore = factors.reduce((sum, factor) => {
    return sum + (factor.weight * factor.value)
  }, 0)
  
  return totalScore
}

const ESCALATION_THRESHOLD = 70
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Case Management Properties

Property 1: Case Creation Completeness
*For any* valid case submission with required fields (marketplace, orderId, issueDescription, customerContact), creating the case should result in a case record with unique caseId, timestamp, initial status, and all submitted fields stored correctly.
**Validates: Requirements 1.1, 1.2**

Property 2: Case Creation Notification
*For any* successfully created case, a confirmation notification should be sent to the customer via their preferred channel within 5 seconds.
**Validates: Requirements 1.3**

Property 3: Invalid Case Rejection
*For any* case submission missing required fields, the system should return a validation error that specifically identifies which fields are missing.
**Validates: Requirements 1.4**

Property 4: Duplicate Case Idempotency
*For any* case with a given marketplace and orderId, attempting to create a duplicate case should link to the existing case and notify the customer rather than creating a new case.
**Validates: Requirements 1.5**

### Proof Upload Properties

Property 5: Proof File Validation
*For any* file upload attempt, the system should validate file type, size, and format before accepting, rejecting files that don't meet criteria (not JPEG/PNG/HEIC/PDF or exceed 10MB).
**Validates: Requirements 2.1**

Property 6: Proof Storage and Association
*For any* valid proof file upload, the file should be stored in S3 with encryption, a secure access URL should be generated, and the URL should be associated with the case record.
**Validates: Requirements 2.2, 2.3**

Property 7: Proof OCR Processing
*For any* stored proof file, OCR text extraction should be performed and the extracted text should be stored with the case for searchability.
**Validates: Requirements 2.5**

### SLA Tracking Properties

Property 8: SLA Determination and Storage
*For any* newly created case, the system should query the Policy_Engine with marketplace and issue type, calculate the expected resolution date, and store it with the case.
**Validates: Requirements 3.1, 3.2**

Property 9: SLA Checkpoint Follow-up
*For any* case where 50% of SLA time has elapsed without resolution, the case should be marked for proactive follow-up.
**Validates: Requirements 3.3**

Property 10: SLA Checkpoint Escalation
*For any* case where 80% of SLA time has elapsed without resolution, the escalation score should be increased.
**Validates: Requirements 3.4**

Property 11: SLA Breach Handling
*For any* case where the SLA deadline is breached, automatic escalation should be triggered and the customer should be notified.
**Validates: Requirements 3.5**

Property 12: SLA Recalculation
*For any* case where status changes or marketplace provides updated timelines, the SLA should be recalculated and the expected resolution date should be updated.
**Validates: Requirements 3.6**

### Support Orchestration Properties

Property 13: Contextual Message Generation
*For any* case requiring marketplace interaction, the Agent should be invoked with case history and policy context to generate the support message.
**Validates: Requirements 4.1**

Property 14: Channel Routing
*For any* Agent-generated support message, the system should route it to the appropriate support channel based on marketplace preferences.
**Validates: Requirements 4.2**

Property 15: Response Parsing and Case Update
*For any* response received from marketplace support, the system should parse the content, extract status updates, and update the case record accordingly.
**Validates: Requirements 4.3**

Property 16: Resolution Commitment Detection
*For any* marketplace response containing a resolution commitment, the system should update the expected resolution date and notify the customer.
**Validates: Requirements 4.4**

Property 17: Conversation Memory Persistence
*For any* interaction in a case, the conversation context should be maintained in Conversation_Memory and be retrievable for subsequent interactions.
**Validates: Requirements 4.5**

Property 18: Follow-up Pausing
*For any* case where marketplace support requests additional information, automated follow-ups should be paused until the customer provides the requested information.
**Validates: Requirements 4.6**

### Conversation Intelligence Properties

Property 19: Context Retrieval Before Response
*For any* customer message, the Agent should retrieve Conversation_Memory and case context before generating a response.
**Validates: Requirements 5.1**

Property 20: Conversation Storage
*For any* completed conversation turn, the exchange should be stored in Conversation_Memory with timestamp and intent classification.
**Validates: Requirements 5.3**

Property 21: Token Budget Management
*For any* conversation where Token_Budget exceeds the threshold, older conversation turns should be summarized and only recent context should be retained.
**Validates: Requirements 5.5**

### Repetition Detection Properties

Property 22: Semantic Similarity Checking
*For any* customer message, the system should compare it against previous messages using semantic similarity to detect repetition.
**Validates: Requirements 6.1**

Property 23: Repetition Pattern Flagging
*For any* customer message with semantic similarity exceeding 85% to a previous message within 48 hours, the system should flag it as a Repetition_Pattern.
**Validates: Requirements 6.2**

Property 24: Repetition-Based Escalation
*For any* case where a Repetition_Pattern is detected for the second time, the Escalation_Score should be increased and the customer should be notified of escalation.
**Validates: Requirements 6.3**

Property 25: Repetition Count Tracking
*For any* case, the system should track the repetition count and use it as an input to escalation logic calculations.
**Validates: Requirements 6.5**

### Delay Pattern Detection Properties

Property 26: Delay Pattern Flagging
*For any* case with no status update for 72 hours, the system should flag it as a Delay_Pattern.
**Validates: Requirements 7.1**

Property 27: Delay Cause Analysis
*For any* detected Delay_Pattern, the system should analyze conversation history to identify the cause (awaiting customer, awaiting marketplace, or stalled).
**Validates: Requirements 7.2**

Property 28: Marketplace Delay Handling
*For any* Delay_Pattern where the cause is identified as marketplace-side, the Escalation_Score should be increased and a proactive follow-up should be triggered.
**Validates: Requirements 7.3**

Property 29: Customer Delay Handling
*For any* Delay_Pattern where the cause is identified as customer-side, a reminder notification should be sent to the customer.
**Validates: Requirements 7.4**

Property 30: Delay Pattern Aggregation
*For any* set of cases, the system should aggregate Delay_Pattern data to identify systemic issues with specific marketplaces or issue types.
**Validates: Requirements 7.5**

### Escalation Properties

Property 31: Escalation Threshold Triggering
*For any* case where Escalation_Score exceeds 70, the escalation workflow should be triggered.
**Validates: Requirements 8.1**

Property 32: Escalation Score Calculation
*For any* case, when calculating Escalation_Score, the system should consider SLA breach status, repetition count, delay duration, and case value.
**Validates: Requirements 8.2**

Property 33: Escalation Routing and Notification
*For any* triggered escalation, the case should be routed to the human support team and the customer should be notified.
**Validates: Requirements 8.3**

Property 34: Post-Escalation Monitoring
*For any* escalated case, the system should continue monitoring and provide updates to both customer and support team.
**Validates: Requirements 8.4**

Property 35: Manual Escalation Override
*For any* case, customers should be able to manually trigger escalation at any time, regardless of the current Escalation_Score.
**Validates: Requirements 8.5**

Property 36: Escalation Score Reduction
*For any* escalated case that shows progress, the Escalation_Score should be reduced accordingly.
**Validates: Requirements 8.6**

### Resolution Confirmation Properties

Property 37: Closure Confidence Calculation
*For any* marketplace response indicating resolution, the system should calculate Closure_Confidence based on message content and case history.
**Validates: Requirements 9.1**

Property 38: Confirmation Request Triggering
*For any* case where Closure_Confidence exceeds 80%, a confirmation request should be sent to the customer.
**Validates: Requirements 9.2**

Property 39: Resolution Confirmation Handling
*For any* customer confirmation of resolution, the case should be marked as closed and conversation history should be archived.
**Validates: Requirements 9.3**

Property 40: Resolution Dispute Handling
*For any* customer dispute of resolution, the case should be reopened and the Escalation_Score should be increased.
**Validates: Requirements 9.4**

Property 41: Confirmation Reminder
*For any* resolution confirmation request with no customer response within 48 hours, a reminder should be sent.
**Validates: Requirements 9.5**

Property 42: Auto-Closure
*For any* resolution confirmation request with no customer response within 7 days, the case should be auto-closed with notification to the customer.
**Validates: Requirements 9.6**

### Dashboard and Tracking Properties

Property 43: Dashboard Case Listing
*For any* customer accessing the dashboard, all cases associated with their account should be displayed sorted by most recent activity.
**Validates: Requirements 10.1**

Property 44: Case Information Completeness
*For any* case displayed in the dashboard or detail view, all required information (case ID, marketplace, order ID, status, SLA progress, last update, conversation history, proofs, timeline) should be included.
**Validates: Requirements 10.2, 10.3**

Property 45: Dashboard Filtering
*For any* filter applied (status, marketplace, date range), the dashboard should return only cases matching the filter criteria.
**Validates: Requirements 10.4**

Property 46: Real-time Dashboard Updates
*For any* case status change, the dashboard should be updated in real-time via WebSocket without requiring page refresh.
**Validates: Requirements 10.5**

Property 47: SLA Status Indicators
*For any* case displayed, the correct visual indicator (on-track, at-risk, breached) should be shown based on SLA progress.
**Validates: Requirements 10.6**

### Notification Properties

Property 48: Notification Preference Storage
*For any* customer registration, the system should allow selection of preferred notification channels and store these preferences.
**Validates: Requirements 11.1**

Property 49: Multi-Channel Notification Delivery
*For any* case event (status change, message received, escalation), notifications should be sent to all enabled channels for that customer.
**Validates: Requirements 11.2**

Property 50: Notification Content Completeness
*For any* notification sent (WhatsApp or email), it should include case ID, relevant status information, and action links appropriate to the channel format.
**Validates: Requirements 11.3, 11.4**

Property 51: Notification Preference Management
*For any* customer, notification preferences should be modifiable at any time and the system should respect the updated preferences immediately.
**Validates: Requirements 11.5**

Property 52: Notification Delivery Retry
*For any* failed notification delivery, the system should retry using alternative channels and log the failure.
**Validates: Requirements 11.6**

### Policy-Aware Reasoning Properties

Property 53: Policy-Aware Response Generation
*For any* Agent response generation, the system should query the Policy_Engine with marketplace identifier and issue type, and incorporate the retrieved policy information into the response.
**Validates: Requirements 12.1, 12.2**

Property 54: Policy Uncertainty Handling
*For any* case where policy information is unavailable or ambiguous, the Agent should indicate uncertainty and suggest manual verification.
**Validates: Requirements 12.4**

Property 55: Policy Citation Inclusion
*For any* Agent response that cites policy information, the response should include source references for customer verification.
**Validates: Requirements 12.6**

### Proactive Follow-up Properties

Property 56: Follow-up Workflow Execution
*For any* newly created case, an initial follow-up should be scheduled based on marketplace response time patterns, and when due, the Agent should generate and send a status inquiry.
**Validates: Requirements 13.1, 13.2**

Property 57: Dynamic Follow-up Rescheduling
*For any* marketplace response received, the next follow-up should be rescheduled based on the response content and SLA timeline.
**Validates: Requirements 13.3**

Property 58: Adaptive Follow-up Frequency
*For any* case approaching SLA deadline, follow-up frequency should increase.
**Validates: Requirements 13.4**

Property 59: Follow-up Pausing for Customer Action
*For any* case awaiting customer action, proactive follow-ups should be paused until the customer responds.
**Validates: Requirements 13.5**

### Intent Classification Properties

Property 60: Intent-Based Message Routing
*For any* customer message, the Agent should classify the intent and route the message to the appropriate handler (automated response, human handoff, or escalation workflow) based on the classified intent.
**Validates: Requirements 14.1, 14.2**

Property 61: Sentiment-Based Escalation
*For any* customer message where the Agent detects frustration or negative sentiment, the Escalation_Score should be increased and the case should be flagged for human review.
**Validates: Requirements 14.3**

Property 62: Entity Extraction and Storage
*For any* customer message, the Agent should extract entities (order ID, marketplace name, dates, amounts) and update case metadata with the extracted information.
**Validates: Requirements 14.4**

Property 63: Entity Extraction Clarification
*For any* customer message where entity extraction fails or is ambiguous, the Agent should ask clarifying questions before proceeding.
**Validates: Requirements 14.5**

Property 64: Intent Distribution Tracking
*For any* set of cases, the system should track intent distribution to identify common customer needs.
**Validates: Requirements 14.6**

### Security and Compliance Properties

Property 65: PII Masking in Logs
*For any* log entry or monitoring dashboard display, PII (phone numbers, email addresses, order IDs) should be masked.
**Validates: Requirements 15.3**

Property 66: Access Control Enforcement
*For any* attempt to access customer data, authentication and authorization checks should be enforced, blocking unauthorized access.
**Validates: Requirements 15.4**

Property 67: Audit Log Creation
*For any* data access or modification operation, an audit log entry should be created with timestamp and user identifier.
**Validates: Requirements 15.5**

Property 68: Data Deletion Workflow
*For any* customer data deletion request, all associated data should be removed within 30 days and deletion confirmation should be sent to the customer.
**Validates: Requirements 15.6**

### Rate Limiting and Abuse Prevention Properties

Property 69: Rate Limit Enforcement
*For any* customer making API requests, the system should enforce a rate limit of 100 requests per minute, blocking requests that exceed this limit.
**Validates: Requirements 16.1**

Property 70: Rate Limit Response Format
*For any* request that exceeds the rate limit, the system should return HTTP 429 status with a retry-after header.
**Validates: Requirements 16.2**

Property 71: Abuse Pattern Detection
*For any* suspicious pattern detected (rapid case creation, excessive proof uploads, spam messages), the system should block the activity.
**Validates: Requirements 16.3**

Property 72: Abuse Response Actions
*For any* detected abuse, the account should be temporarily suspended and administrators should be notified.
**Validates: Requirements 16.4**

Property 73: LLM Call Backoff
*For any* failed LLM call, the system should implement exponential backoff for retries to prevent token exhaustion.
**Validates: Requirements 16.5**

Property 74: Token Budget Enforcement
*For any* customer whose Token_Budget exceeds the daily limit, non-urgent requests should be queued for next day processing.
**Validates: Requirements 16.6**

### Performance and Optimization Properties

Property 75: Cache Usage and TTL
*For any* frequently accessed data (policy documents, marketplace configurations), the system should use caching with 1-hour TTL, serving cached data when available.
**Validates: Requirements 17.3**

Property 76: Request Batching
*For any* set of similar LLM requests, the system should batch them together where possible to optimize token usage.
**Validates: Requirements 17.4**

Property 77: Capacity Alert Triggering
*For any* situation where system load exceeds 80% capacity, alerts should be triggered to administrators.
**Validates: Requirements 17.6**

### Observability Properties

Property 78: Structured Logging
*For any* system event, structured logs should be emitted to CloudWatch with appropriate log levels.
**Validates: Requirements 18.1**

Property 79: Metrics Tracking
*For any* system operation, key metrics (case creation rate, resolution time, escalation rate, LLM token usage, API latency) should be tracked.
**Validates: Requirements 18.2**

Property 80: Metric Threshold Alerting
*For any* metric that exceeds its defined threshold, CloudWatch alarms should be triggered and administrators should be notified.
**Validates: Requirements 18.3**

Property 81: Error Context Capture
*For any* error that occurs, the system should capture complete error information including stack trace, context, and correlation ID.
**Validates: Requirements 18.6**

### Marketplace Integration Properties

Property 82: Email Fallback Communication
*For any* marketplace where APIs are unavailable, the system should use email-based communication with appropriate parsing.
**Validates: Requirements 19.3**

Property 83: Marketplace Configuration Management
*For any* marketplace, the system should maintain and retrieve marketplace-specific configuration (support email, response patterns, SLA defaults).
**Validates: Requirements 19.4**

Property 84: Marketplace Authentication
*For any* marketplace API call, the system should handle marketplace-specific authentication and authorization requirements.
**Validates: Requirements 19.6**

### Cost Optimization Properties

Property 85: Prompt Caching
*For any* LLM call with repeated context, the system should use prompt caching to reduce token costs.
**Validates: Requirements 20.1**

Property 86: Conversation Archival
*For any* conversation older than 30 days, the system should compress and archive it.
**Validates: Requirements 20.3**

Property 87: Token Budget Alerting
*For any* situation where Token_Budget is projected to exceed monthly limit, the system should alert administrators and suggest optimization strategies.
**Validates: Requirements 20.6**

## Error Handling

### Error Categories and Handling Strategies

#### 1. Client Errors (4xx)

**Invalid Input Errors**
- Scenario: Missing required fields, invalid data formats, malformed requests
- Handling: Return HTTP 400 with detailed validation error messages
- Retry: No automatic retry (client must fix input)

**Authentication/Authorization Errors**
- Scenario: Invalid credentials, expired tokens, insufficient permissions
- Handling: Return HTTP 401/403 with generic error message
- Retry: No automatic retry

**Rate Limit Errors**
- Scenario: Customer exceeds API rate limits
- Handling: Return HTTP 429 with retry-after header
- Retry: Client should implement exponential backoff

**Resource Not Found Errors**
- Scenario: Case ID doesn't exist, proof file not found
- Handling: Return HTTP 404 with specific resource identifier
- Retry: No automatic retry

#### 2. Server Errors (5xx)

**LLM Service Errors**: Bedrock API failures handled with exponential backoff (1s, 2s, 4s, 8s), fallback to cached responses, return HTTP 503 if all retries fail. Alert if error rate exceeds 5%.

**Database Errors**: DynamoDB throttling handled with exponential backoff and circuit breaker after 3 failures. Alert if error rate exceeds 2%.

**External Service Errors**: Marketplace/notification API failures queued for async retry, use alternative channels. Alert if marketplace error rate exceeds 10%.

**S3 Upload Errors**: Retry up to 3 times, use multipart upload for files >5MB. Alert if failure rate exceeds 3%.

#### 3. Business Logic Errors

**Policy Not Found**: Agent indicates uncertainty, suggests manual verification, flags for human review. Alert if miss rate exceeds 10%.

**SLA Calculation Failure**: Use default SLA (7 days refunds, 5 days returns), flag for review. Alert if failure rate exceeds 5%.

**Escalation Workflow Failure**: Retry after 5 minutes, send urgent admin notification. Immediate PagerDuty alert.

### Circuit Breaker Pattern

Configuration: 5 consecutive failures threshold, 60 second timeout, 3 half-open test requests.

States: Closed (normal), Open (fail fast), Half-open (testing recovery).

### Graceful Degradation

- LLM Unavailable: Template responses, queue complex queries
- Policy Engine Unavailable: Use cached policies, indicate uncertainty
- Notification Service Unavailable: Queue notifications
- Database Read Unavailable: Serve from cache with warning
- Database Write Unavailable: Queue writes, return 503

## Testing Strategy

### Dual Testing Approach

Unit tests verify specific examples and edge cases. Property tests verify universal properties across all inputs. Both are complementary and necessary.

### Property-Based Testing

Framework: fast-check for TypeScript
Configuration: Minimum 100 iterations per test
Tag format: `// Feature: refund-return-agent, Property {number}: {property_text}`

Each correctness property must be implemented by a single property-based test.

Property Test Categories:
1. Invariant Properties (unique IDs, score bounds)
2. Round-trip Properties (serialization, memory storage)
3. Idempotence Properties (duplicate handling, repeated operations)
4. Metamorphic Properties (score relationships)
5. Error Condition Properties (invalid input rejection)

### Unit Testing

Framework: Jest for TypeScript
Coverage: Minimum 80% overall, 100% for critical paths
Categories: Example-based, edge cases, error handling, integration, mocked dependencies

### Integration Testing

Test complete workflows: case lifecycle, multi-turn conversations, SLA tracking, repetition detection, notifications, policy-aware responses.

Tools: LocalStack, DynamoDB Local, mock servers for external APIs.

### Load and Performance Testing

Tools: Artillery, k6

Scenarios:
- Baseline: 100 concurrent users, 1000 cases/hour
- Peak: 1000 concurrent users, 10000 cases/hour
- Stress: Gradual increase until degradation

Performance Targets:
- API p95 < 500ms, p99 < 1000ms
- Database p95 < 100ms
- LLM p95 < 3000ms
- End-to-end case creation p95 < 2000ms

### Security Testing

Categories: Authentication/authorization, input validation, rate limiting, PII masking, encryption.

Tools: OWASP ZAP, AWS IAM Policy Simulator, custom rate limit scripts.

### CI Pipeline

1. Lint and format check
2. Unit tests (parallel)
3. Property tests (parallel)
4. Integration tests (sequential)
5. Security scanning
6. Code coverage report
7. Build and package

Quality Gates: All tests pass, coverage ≥ 80%, no critical vulnerabilities, no linting errors.

### Test Environments

- Local: Developer machines with LocalStack
- CI: Automated testing in GitHub Actions/GitLab CI
- Dev: Shared development with real AWS services
- Staging: Production-like for final testing
- Production: Live with monitoring

Data isolation: Separate DynamoDB tables and S3 buckets per environment, automatic test data cleanup.

## Error Handling

### Error Categories and Handling Strategies

#### 1. Client Errors (4xx)

**Invalid Input Errors**
- **Scenario**: Missing required fields, invalid data formats, malformed requests
- **Handling**: Return HTTP 400 with detailed validation error messages
- **Example**: `{ "error": "ValidationError", "details": ["marketplace is required", "orderId must be alphanumeric"] }`
- **Retry**: No automatic retry (client must fix input)

**Authentication/Authorization Errors**
- **Scenario**: Invalid credentials, expired tokens, insufficient permissions
- **Handling**: Return HTTP 401/403 with generic error message (avoid leaking security details)
- **Example**: `{ "error": "Unauthorized", "message": "Invalid or expired authentication token" }`
- **Retry**: No automatic retry

**Rate Limit Errors**
- **Scenario**: Customer exceeds API rate limits
- **Handling**: Return HTTP 429 with retry-after header
- **Example**: `{ "error": "RateLimitExceeded", "retryAfter": 60 }`
- **Retry**: Client should implement exponential backoff

**Resource Not Found Errors**
- **Scenario**: Case ID doesn't exist, proof file not found
- **Handling**: Return HTTP 404 with specific resource identifier
- **Example**: `{ "error": "NotFound", "resource": "case", "id": "CASE123" }`
- **Retry**: No automatic retry

#### 2. Server Errors (5xx)

**LLM Service Errors**
- **Scenario**: Bedrock API failures, timeout, rate limits
- **Handling**: 
  - Implement exponential backoff (1s, 2s, 4s, 8s)
  - Fall back to cached responses if available
  - Return HTTP 503 if all retries fail
- **Logging**: Log full error context, prompt, and correlation ID
- **Alerting**: Trigger alarm if error rate exceeds 5%

**Database Errors**
- **Scenario**: DynamoDB throttling, connection failures, timeout
- **Handling**:
  - Retry with exponential backoff (AWS SDK handles this)
  - Use circuit breaker pattern after 3 consecutive failures
  - Return HTTP 503 with retry-after header
- **Logging**: Log query, partition key, and error details
- **Alerting**: Trigger alarm if error rate exceeds 2%

**External Service Errors**
- **Scenario**: Marketplace API failures, email delivery failures, WhatsApp API errors
- **Handling**:
  - Queue failed requests for async retry
  - Use alternative channels for notifications
  - Mark case as "external_service_error" status
- **Logging**: Log request/response, endpoint, and correlation ID
- **Alerting**: Trigger alarm if specific marketplace has >10% error rate

**S3 Upload Errors**
- **Scenario**: Upload failures, insufficient permissions, storage quota exceeded
- **Handling**:
  - Retry upload up to 3 times
  - Use multipart upload for files >5MB
  - Return HTTP 507 if storage quota exceeded
- **Logging**: Log file metadata, bucket, and error
- **Alerting**: Trigger alarm if upload failure rate exceeds 3%

#### 3. Business Logic Errors

**Policy Not Found**
- **Scenario**: No policy document available for marketplace/issue type
- **Handling**:
  - Agent indicates uncertainty in response
  - Suggest manual verification
  - Flag case for human review
- **Logging**: Log marketplace, issue type, and query
- **Alerting**: Trigger alarm if policy miss rate exceeds 10%

**SLA Calculation Failure**
- **Scenario**: Unable to determine SLA for case
- **Handling**:
  - Use default SLA (7 days for refunds, 5 days for returns)
  - Flag case for manual SLA review
  - Continue normal workflow
- **Logging**: Log marketplace, issue type, and reason
- **Alerting**: Trigger alarm if SLA calculation fails for >5% of cases

**Escalation Workflow Failure**
- **Scenario**: Unable to route case to human support
- **Handling**:
  - Retry escalation after 5 minutes
  - Send urgent notification to administrators
  - Mark case as "escalation_pending"
- **Logging**: Log case details, escalation score, and error
- **Alerting**: Immediate PagerDuty alert

### Error Response Format

All error responses follow a consistent structure:

```typescript
interface ErrorResponse {
  error: string              // Error code/type
  message: string            // Human-readable message
  details?: string[]         // Additional details (validation errors)
  correlationId: string      // For tracing
  timestamp: string          // ISO 8601 timestamp
  retryAfter?: number        // Seconds to wait before retry
  supportContact?: string    // Contact for help
}
```

### Circuit Breaker Pattern

Implement circuit breakers for external dependencies:

```typescript
interface CircuitBreaker {
  state: "closed" | "open" | "half-open"
  failureCount: number
  failureThreshold: number
  timeout: number
  lastFailureTime: Date
}

// Circuit breaker states:
// - Closed: Normal operation, requests pass through
// - Open: Too many failures, requests fail immediately
// - Half-open: Testing if service recovered, limited requests pass through
```

**Configuration:**
- Failure threshold: 5 consecutive failures
- Open state timeout: 60 seconds
- Half-open test requests: 3

### Graceful Degradation

When services are unavailable, the system degrades gracefully:

1. **LLM Unavailable**: Use template-based responses, queue complex queries
2. **Policy Engine Unavailable**: Use cached policies, indicate uncertainty
3. **Notification Service Unavailable**: Queue notifications, retry later
4. **Database Read Unavailable**: Serve from cache, return stale data with warning
5. **Database Write Unavailable**: Queue writes, return 503 to client

### Error Monitoring and Alerting

**CloudWatch Alarms:**
- API error rate > 5% (5-minute window)
- LLM error rate > 10% (5-minute window)
- Database throttling events > 100/minute
- Failed escalations > 0 (immediate)
- S3 upload failures > 5% (5-minute window)

**PagerDuty Integration:**
- Critical: Failed escalations, database unavailable
- High: LLM service down, external service degradation
- Medium: High error rates, policy misses

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Verify specific examples, edge cases, and error conditions
**Property Tests**: Verify universal properties across all inputs

Both approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide range of inputs.

### Property-Based Testing

**Framework**: Use `fast-check` for TypeScript/JavaScript property-based testing

**Configuration:**
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `// Feature: refund-return-agent, Property {number}: {property_text}`

**Example Property Test:**

```typescript
import fc from 'fast-check'

// Feature: refund-return-agent, Property 1: Case Creation Completeness
describe('Case Creation Properties', () => {
  it('should create complete case record for any valid submission', () => {
    fc.assert(
      fc.property(
        fc.record({
          marketplace: fc.constantFrom('amazon_india', 'flipkart', 'meesho'),
          orderId: fc.string({ minLength: 5, maxLength: 20 }),
          issueDescription: fc.string({ minLength: 10, maxLength: 500 }),
          customerContact: fc.emailAddress(),
          issueCategory: fc.constantFrom('refund_not_received', 'return_pickup_pending')
        }),
        async (caseInput) => {
          const result = await caseService.createCase(caseInput)
          
          // Verify case record completeness
          expect(result.caseId).toBeDefined()
          expect(result.caseId).toMatch(/^CASE[A-Z0-9]+$/)
          expect(result.createdAt).toBeInstanceOf(Date)
          expect(result.status).toBe('open')
          expect(result.marketplace).toBe(caseInput.marketplace)
          expect(result.orderId).toBe(caseInput.orderId)
          expect(result.issueDescription).toBe(caseInput.issueDescription)
        }
      ),
      { numRuns: 100 }
    )
  })
})
```

**Property Test Categories:**

1. **Invariant Properties**: Properties that must hold regardless of input
   - Example: Case creation always generates unique case ID
   - Example: Escalation score always between 0-100

2. **Round-trip Properties**: Operations that should be reversible
   - Example: Serialize case to JSON, deserialize, should equal original
   - Example: Store conversation in memory, retrieve, should match

3. **Idempotence Properties**: Operations that produce same result when repeated
   - Example: Creating duplicate case links to existing case
   - Example: Marking case as resolved multiple times doesn't change state

4. **Metamorphic Properties**: Relationships between inputs and outputs
   - Example: Adding more repetitions increases escalation score
   - Example: Longer delays increase escalation score

5. **Error Condition Properties**: Invalid inputs should be rejected
   - Example: Missing required fields should return validation error
   - Example: Invalid file types should be rejected

### Unit Testing

**Framework**: Use Jest for TypeScript/JavaScript unit testing

**Coverage Requirements:**
- Minimum 80% code coverage
- 100% coverage for critical paths (escalation, SLA tracking, security)
- All error handling paths must be tested

**Unit Test Categories:**

1. **Example-Based Tests**: Specific scenarios with known inputs/outputs
2. **Edge Case Tests**: Boundary conditions, empty inputs, maximum values
3. **Error Handling Tests**: Verify correct error responses and logging
4. **Integration Tests**: Test component interactions (API → Service → Database)
5. **Mock-Based Tests**: Test with mocked external dependencies

**Example Unit Test:**

```typescript
describe('CaseService', () => {
  describe('createCase', () => {
    it('should create case with valid input', async () => {
      const input = {
        marketplace: 'amazon_india',
        orderId: 'AMZ123456',
        issueDescription: 'Refund not received after 10 days',
        customerContact: 'customer@example.com',
        issueCategory: 'refund_not_received'
      }
      
      const result = await caseService.createCase(input)
      
      expect(result.caseId).toMatch(/^CASE[A-Z0-9]+$/)
      expect(result.status).toBe('open')
      expect(result.marketplace).toBe('amazon_india')
    })
    
    it('should return validation error for missing marketplace', async () => {
      const input = {
        orderId: 'AMZ123456',
        issueDescription: 'Refund not received',
        customerContact: 'customer@example.com'
      }
      
      await expect(caseService.createCase(input))
        .rejects
        .toThrow('marketplace is required')
    })
    
    it('should link to existing case for duplicate order', async () => {
      const input = {
        marketplace: 'amazon_india',
        orderId: 'AMZ123456',
        issueDescription: 'Refund not received',
        customerContact: 'customer@example.com',
        issueCategory: 'refund_not_received'
      }
      
      const case1 = await caseService.createCase(input)
      const case2 = await caseService.createCase(input)
      
      expect(case2.caseId).toBe(case1.caseId)
      expect(case2.isDuplicate).toBe(true)
    })
  })
})
```

### Integration Testing

**Scope**: Test end-to-end workflows across multiple components

**Test Scenarios:**
1. Complete case lifecycle (create → follow-up → escalate → resolve → close)
2. Multi-turn conversation with context retention
3. SLA tracking and automatic escalation
4. Repetition detection and escalation
5. Multi-channel notification delivery
6. Policy-aware response generation

**Tools:**
- LocalStack for local AWS service emulation
- DynamoDB Local for database testing
- Mock servers for external APIs (marketplace, WhatsApp)

### Load and Performance Testing

**Tools**: Artillery, k6

**Test Scenarios:**
1. Baseline: 100 concurrent users, 1000 cases/hour
2. Peak load: 1000 concurrent users, 10000 cases/hour
3. Stress test: Gradually increase load until system degrades

**Performance Targets:**
- API response time: p95 < 500ms, p99 < 1000ms
- Database query time: p95 < 100ms
- LLM response time: p95 < 3000ms
- End-to-end case creation: p95 < 2000ms

### Security Testing

**Test Categories:**
1. Authentication/Authorization: Verify access controls
2. Input Validation: Test SQL injection, XSS, command injection
3. Rate Limiting: Verify rate limits are enforced
4. PII Masking: Verify sensitive data is masked in logs
5. Encryption: Verify data encryption at rest and in transit

**Tools:**
- OWASP ZAP for vulnerability scanning
- AWS IAM Policy Simulator for permission testing
- Custom scripts for rate limit testing

### Test Data Management

**Generators for Property Tests:**

```typescript
// Custom generators for domain objects
const caseGenerator = fc.record({
  marketplace: fc.constantFrom(...Object.values(Marketplace)),
  orderId: fc.string({ minLength: 5, maxLength: 20 }),
  issueDescription: fc.string({ minLength: 10, maxLength: 500 }),
  customerContact: fc.emailAddress(),
  issueCategory: fc.constantFrom(...Object.values(IssueCategory))
})

const messageGenerator = fc.record({
  content: fc.string({ minLength: 5, maxLength: 1000 }),
  sender: fc.constantFrom('customer', 'agent', 'marketplace'),
  timestamp: fc.date()
})

const proofFileGenerator = fc.record({
  filename: fc.string({ minLength: 5, maxLength: 50 }),
  mimeType: fc.constantFrom('image/jpeg', 'image/png', 'application/pdf'),
  size: fc.integer({ min: 1024, max: 10 * 1024 * 1024 })
})
```

### Continuous Integration

**CI Pipeline:**
1. Lint and format check
2. Unit tests (parallel execution)
3. Property tests (parallel execution)
4. Integration tests (sequential)
5. Security scanning
6. Code coverage report
7. Build and package

**Quality Gates:**
- All tests must pass
- Code coverage ≥ 80%
- No critical security vulnerabilities
- No linting errors

### Test Environment Strategy

**Environments:**
1. **Local**: Developer machines with LocalStack
2. **CI**: Automated testing in GitHub Actions/GitLab CI
3. **Dev**: Shared development environment with real AWS services
4. **Staging**: Production-like environment for final testing
5. **Production**: Live environment with monitoring

**Data Isolation:**
- Each environment uses separate DynamoDB tables
- Each environment uses separate S3 buckets
- Test data is automatically cleaned up after test runs
- Production data is never used in testing

This comprehensive testing strategy ensures the system is reliable, performant, and secure across all scenarios.
