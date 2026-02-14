# Design Document: SmartOps

## Overview

SmartOps is an AI-powered customer support ticket triage system built on AWS serverless architecture. The system processes unstructured support tickets from multiple channels (email, chat, feedback forms), uses Amazon Bedrock (Claude 3.5 Sonnet) to extract structured insights, and provides a Streamlit-based dashboard for ticket management.

The architecture follows a serverless event-driven pattern optimized for AWS Free Tier usage, targeting small to medium Indian e-commerce sellers and MSMEs. The system supports multilingual input (English, Hindi, regional languages) and provides real-time notifications for critical tickets.

### Key Design Principles

1. **Serverless-First**: All compute uses AWS Lambda to minimize costs and maximize scalability
2. **Event-Driven**: S3 events trigger processing pipelines automatically
3. **AI-Powered**: Amazon Bedrock provides intelligent ticket analysis without managing ML infrastructure
4. **Cost-Optimized**: Architecture designed to operate within AWS Free Tier limits
5. **Multilingual**: Native support for English, Hindi, and regional Indian languages
6. **Human-in-the-Loop**: All AI outputs require human review before production use

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "User Interface"
        Dashboard[Streamlit Dashboard]
    end
    
    subgraph "AWS Cloud"
        S3[S3 Bucket<br/>Raw Tickets]
        Lambda[Lambda Function<br/>Triage Engine]
        Bedrock[Amazon Bedrock<br/>Claude 3.5 Sonnet]
        DynamoDB[(DynamoDB<br/>Ticket Store)]
        SNS[SNS Topic<br/>Critical Alerts]
    end
    
    subgraph "Support Team"
        Notifications[Email / SMS<br/>Notifications]
    end
    
    Dashboard -->|Upload Ticket| S3
    S3 -->|S3 Event| Lambda
    Lambda -->|Analyze| Bedrock
    Bedrock -->|Structured Output| Lambda
    Lambda -->|Store| DynamoDB
    Lambda -->|Critical Ticket| SNS
    SNS -->|Notify| Notifications
    Dashboard -->|Query| DynamoDB
```

### Data Flow

1. **Ticket Ingestion**: User uploads ticket via Streamlit dashboard → stored in S3
2. **Event Trigger**: S3 PUT event triggers Lambda function
3. **AI Analysis**: Lambda invokes Bedrock with ticket content and structured prompt
4. **Output Generation**: Bedrock returns JSON with classification, severity, routing, sentiment
5. **Storage**: Lambda stores structured output in DynamoDB
6. **Notification**: If severity is "Critical", Lambda publishes to SNS topic
7. **Dashboard Display**: Streamlit queries DynamoDB and displays tickets with filtering/sorting

### Technology Stack

- **Frontend**: Streamlit (Python web framework)
- **Compute**: AWS Lambda (Python 3.11 runtime)
- **AI/ML**: Amazon Bedrock (Claude 3.5 Sonnet model)
- **Storage**: Amazon S3 (raw tickets), DynamoDB (structured data)
- **Notifications**: Amazon SNS
- **Infrastructure**: AWS SAM or Terraform for deployment

## Components and Interfaces

### Component 1: Streamlit Dashboard

**Responsibility**: Provide web interface for ticket upload, viewing, filtering, and management

**Key Functions**:
- `upload_ticket(content, format)`: Upload ticket to S3 (text, JSON, or CSV)
- `list_tickets(filters)`: Query DynamoDB with optional filters (category, severity, product_area)
- `display_ticket(ticket_id)`: Show full structured output with JSON export
- `render_severity_badge(severity)`: Display color-coded severity indicator
- `check_notifications()`: Poll SNS for critical ticket alerts

**Interface**:
```python
# Upload Interface
def upload_ticket(content: str | dict | list, format: str) -> str:
    """
    Upload ticket to S3 bucket
    
    Args:
        content: Ticket content (text, JSON object, or CSV rows)
        format: One of ['text', 'json', 'csv']
    
    Returns:
        ticket_id: Unique identifier for uploaded ticket
    
    Raises:
        ValueError: If content is empty or format is invalid
    """

# Query Interface
def list_tickets(
    category: Optional[str] = None,
    severity: Optional[str] = None,
    product_area: Optional[str] = None,
    limit: int = 100
) -> List[Dict]:
    """
    Query tickets from DynamoDB with optional filters
    
    Returns:
        List of ticket dictionaries with structured output
    """

# Display Interface
def display_ticket(ticket_id: str) -> Dict:
    """
    Retrieve and display full ticket details
    
    Returns:
        Complete structured output for ticket
    """
```

**Dependencies**:
- AWS SDK (boto3) for S3, DynamoDB, SNS access
- Streamlit framework for UI components
- Environment variables for AWS credentials and resource names

### Component 2: Lambda Triage Engine

**Responsibility**: Process tickets, invoke Bedrock for analysis, store results, trigger notifications

**Key Functions**:
- `lambda_handler(event, context)`: Main entry point triggered by S3 events
- `extract_ticket_content(s3_event)`: Read ticket from S3
- `analyze_ticket(content)`: Invoke Bedrock with structured prompt
- `parse_bedrock_response(response)`: Extract and validate JSON from Bedrock output
- `store_ticket(structured_output)`: Save to DynamoDB
- `send_critical_notification(ticket)`: Publish to SNS if severity is Critical

**Interface**:
```python
def lambda_handler(event: Dict, context: Any) -> Dict:
    """
    Process S3 event and triage ticket
    
    Args:
        event: S3 PUT event notification
        context: Lambda context object
    
    Returns:
        Response with statusCode and processing result
    """

def analyze_ticket(content: str) -> Dict:
    """
    Invoke Bedrock to analyze ticket content
    
    Args:
        content: Raw ticket text (any language)
    
    Returns:
        Structured output dictionary with fields:
        - ticket_id: str
        - category: str
        - severity: str (Critical|High|Medium|Low)
        - product_area: str
        - recommended_team: str
        - summary: str (max 20 words)
        - sentiment: str (Positive|Neutral|Negative)
        - action_suggestion: str
        - timestamp: str (ISO 8601)
    
    Raises:
        BedrockError: If AI service is unavailable
        ValidationError: If response cannot be parsed as valid JSON
    """

def store_ticket(structured_output: Dict) -> None:
    """
    Store structured ticket data in DynamoDB
    
    Args:
        structured_output: Validated ticket analysis
    
    Raises:
        DynamoDBError: If storage fails (triggers local cache and retry)
    """
```

**Bedrock Prompt Template**:
```python
TRIAGE_PROMPT = """You are an AI assistant helping triage customer support tickets for an Indian e-commerce platform.

Analyze the following ticket and extract structured information in JSON format.

Ticket Content:
{ticket_content}

Provide your analysis in the following JSON structure:
{{
  "category": "<order_issue|payment_issue|product_quality|delivery_delay|refund_request|account_issue|other>",
  "severity": "<Critical|High|Medium|Low>",
  "product_area": "<orders|payments|logistics|catalog|customer_account|general>",
  "recommended_team": "<order_ops|payment_ops|logistics|product_quality|customer_care>",
  "summary": "<concise summary in max 20 words>",
  "sentiment": "<Positive|Neutral|Negative>",
  "action_suggestion": "<recommended next action for support team>"
}}

Guidelines:
- Severity "Critical": Payment issues, order not received with money deducted, account locked
- Severity "High": Delivery delays >7 days, wrong product received, refund pending
- Severity "Medium": Product quality concerns, minor delivery delays
- Severity "Low": General inquiries, feature requests
- Preserve the original language in the summary if ticket is in Hindi/regional language
- Be culturally aware of Indian e-commerce context (COD, festival sales, tier 2/3 cities)

Return ONLY the JSON object, no additional text.
"""
```

**Dependencies**:
- boto3 (AWS SDK)
- Amazon Bedrock Runtime API
- DynamoDB client
- SNS client
- S3 client

### Component 3: Amazon Bedrock Integration

**Responsibility**: Provide AI-powered ticket analysis using Claude 3.5 Sonnet

**Configuration**:
- Model ID: `anthropic.claude-3-5-sonnet-20241022-v2:0`
- Region: `us-east-1` (or region with Bedrock availability)
- Max tokens: 1000
- Temperature: 0.3 (lower for more consistent structured output)

**Request Format**:
```python
bedrock_request = {
    "anthropic_version": "bedrock-2023-05-31",
    "max_tokens": 1000,
    "temperature": 0.3,
    "messages": [
        {
            "role": "user",
            "content": TRIAGE_PROMPT.format(ticket_content=ticket_text)
        }
    ]
}
```

**Response Handling**:
- Extract JSON from response body
- Validate all required fields are present
- Validate enum values (severity, sentiment, category)
- Handle malformed JSON with retry logic (up to 2 retries)

### Component 4: DynamoDB Ticket Store

**Responsibility**: Persist structured ticket data with efficient querying

**Table Schema**:
```python
Table Name: smartops-tickets

Primary Key:
- ticket_id (String, Partition Key): UUID v4

Attributes:
- ticket_id: String (UUID)
- category: String
- severity: String
- product_area: String
- recommended_team: String
- summary: String
- sentiment: String
- action_suggestion: String
- timestamp: String (ISO 8601)
- raw_content: String (original ticket text)
- s3_key: String (reference to raw file in S3)

Global Secondary Indexes:
1. severity-timestamp-index
   - Partition Key: severity
   - Sort Key: timestamp
   - Projection: ALL
   
2. category-timestamp-index
   - Partition Key: category
   - Sort Key: timestamp
   - Projection: ALL

Billing Mode: PAY_PER_REQUEST (on-demand)
```

**Query Patterns**:
- Get ticket by ID: `GetItem` on primary key
- List all tickets: `Scan` with optional filters
- Filter by severity: Query on `severity-timestamp-index`
- Filter by category: Query on `category-timestamp-index`
- Filter by product_area: `Scan` with filter expression

### Component 5: SNS Notification Service

**Responsibility**: Send real-time alerts for critical tickets

**Topic Configuration**:
```python
Topic Name: smartops-critical-alerts
Protocol: Email, SMS (configurable)
```

**Message Format**:
```json
{
  "ticket_id": "uuid",
  "severity": "Critical",
  "summary": "Customer payment deducted but order not placed",
  "recommended_team": "payment_ops",
  "timestamp": "2024-01-15T10:30:00Z",
  "action_required": "Immediate investigation required"
}
```

**Subscription Management**:
- Support team members subscribe via email/SMS
- Dashboard provides subscription management interface
- Configurable notification thresholds (e.g., only Critical, or Critical + High)

## Data Models

### Ticket Input Model

```python
from typing import Literal, Optional
from pydantic import BaseModel, Field

class TicketInput(BaseModel):
    """Raw ticket input from user"""
    content: str = Field(..., min_length=1, description="Ticket content")
    format: Literal["text", "json", "csv"] = Field(default="text")
    source: Optional[str] = Field(None, description="Source channel (email, chat, form)")
    metadata: Optional[dict] = Field(None, description="Additional metadata")
```

### Structured Output Model

```python
from datetime import datetime
from typing import Literal
from pydantic import BaseModel, Field, validator

class StructuredTicketOutput(BaseModel):
    """AI-generated structured ticket analysis"""
    ticket_id: str = Field(..., description="Unique ticket identifier (UUID)")
    category: Literal[
        "order_issue",
        "payment_issue",
        "product_quality",
        "delivery_delay",
        "refund_request",
        "account_issue",
        "other"
    ]
    severity: Literal["Critical", "High", "Medium", "Low"]
    product_area: Literal[
        "orders",
        "payments",
        "logistics",
        "catalog",
        "customer_account",
        "general"
    ]
    recommended_team: Literal[
        "order_ops",
        "payment_ops",
        "logistics",
        "product_quality",
        "customer_care"
    ]
    summary: str = Field(..., max_length=200, description="Max 20 words")
    sentiment: Literal["Positive", "Neutral", "Negative"]
    action_suggestion: str
    timestamp: str = Field(..., description="ISO 8601 timestamp")
    raw_content: str = Field(..., description="Original ticket text")
    s3_key: str = Field(..., description="S3 object key for raw ticket")
    
    @validator("summary")
    def validate_summary_length(cls, v):
        word_count = len(v.split())
        if word_count > 20:
            raise ValueError(f"Summary must be max 20 words, got {word_count}")
        return v
    
    @validator("timestamp")
    def validate_iso8601(cls, v):
        try:
            datetime.fromisoformat(v.replace("Z", "+00:00"))
        except ValueError:
            raise ValueError("Timestamp must be valid ISO 8601 format")
        return v
```

### Error Response Model

```python
class ErrorResponse(BaseModel):
    """Error response for failed operations"""
    error_code: str
    error_message: str
    ticket_id: Optional[str] = None
    timestamp: str
    retry_possible: bool = Field(default=False)
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Multiple Input Format Support

*For any* ticket content, the system should accept and process it correctly whether submitted as text, JSON, or CSV format.

**Validates: Requirements 1.1**

### Property 2: Multilingual Input Handling

*For any* ticket text in English, Hindi, or regional Indian languages, the system should process it without errors and preserve the language in the summary output.

**Validates: Requirements 1.3**

### Property 3: Empty Content Rejection

*For any* string composed entirely of whitespace or empty content, the system should reject it during validation and not proceed with processing.

**Valida