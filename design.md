# BharatLearn AI – System Design Document

Version: 3.0  
Team: NirmaanX  
Product: BharatLearn AI  
Last Updated: February 12, 2026  
Document Owner: Technical Lead  
Classification: Internal Use

---

## Document Purpose

This document provides comprehensive technical design specifications for BharatLearn AI, including architecture, component design, data flows, security, scalability, and deployment strategies. It serves as the primary reference for development, testing, and operations teams.

**Related Documents:**
- Software Requirements Specification (requirements.md)
- API Documentation (api-spec.yaml)
- Infrastructure as Code (terraform/)
- Deployment Runbook (ops/deployment.md)

---

## Executive Summary

BharatLearn AI is a serverless, voice-first AI learning platform built on AWS cloud infrastructure. The system processes voice and text queries in 6 Indian languages, adapts responses to user skill levels, and delivers explanations through text and audio.

**Key Design Principles:**
- Serverless-first for auto-scaling and cost efficiency
- Security by design with defense-in-depth
- Observable and monitorable at every layer
- Fail-safe with graceful degradation
- Cost-optimized with aggressive caching

**Technology Stack:**
- Frontend: Next.js 14, React 18, TypeScript
- Backend: AWS Lambda (Python 3.12)
- AI: Amazon Bedrock (Claude 3 Sonnet)
- Voice: AWS Transcribe, AWS Polly
- Storage: DynamoDB, S3
- Infrastructure: AWS SAM/Terraform, GitHub Actions

---

# 1. System Overview

BharatLearn AI is a voice-first, multilingual AI learning and digital assistance system built using AWS serverless architecture. The system enables users to interact via voice or text and receive skill-level-adapted explanations for technical concepts and digital workflows.

**Core Capabilities:**
- Real-time voice-to-text transcription (6 Indian languages)
- AI-powered explanations with context awareness
- Text-to-speech audio generation with caching
- Session-based conversation management
- Mobile-first responsive interface
- Privacy-preserving anonymous usage

**Design Goals:**
- Response latency: <5s (p95)
- Cost per 1000 queries: <$0.35
- Availability: 99.5% uptime
- Scalability: 10,000 concurrent users
- Security: OWASP Top 10 compliant

---

# 2. High-Level Architecture

## 2.1 Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         User Layer                               │
│  (Mobile Browser, Desktop Browser, Progressive Web App)         │
└────────────────────────┬────────────────────────────────────────┘
                         │ HTTPS/TLS 1.3
                         ↓
┌─────────────────────────────────────────────────────────────────┐
│                    CDN & Security Layer                          │
│  CloudFront (Edge Caching) + AWS WAF (DDoS, Rate Limiting)      │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ↓
┌─────────────────────────────────────────────────────────────────┐
│                    Presentation Layer                            │
│  Next.js 14 on AWS Amplify (Static + SSR)                       │
│  - Voice Input Component                                         │
│  - Chat Interface                                                │
│  - Audio Player                                                  │
└────────────────────────┬────────────────────────────────────────┘
                         │ REST API (JSON)
                         ↓
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                           │
│  - REST API (v1)                                                 │
│  - API Key Authentication                                        │
│  - Rate Limiting (100 req/min per IP)                           │
│  - Request Validation                                            │
└────────────────────────┬────────────────────────────────────────┘
                         │ Lambda Proxy Integration
                         ↓
┌─────────────────────────────────────────────────────────────────┐
│                    Application Layer (Lambda)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │QueryProcessor│  │Transcribe    │  │TTSGenerator  │          │
│  │(1024MB, 30s) │  │Handler       │  │(512MB, 10s)  │          │
│  │              │  │(512MB, 15s)  │  │              │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│  ┌──────────────┐                                                │
│  │Feedback      │                                                │
│  │Collector     │                                                │
│  │(256MB, 5s)   │                                                │
│  └──────────────┘                                                │
└────────────────────────┬────────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┬──────────────┐
        │                │                │              │
        ↓                ↓                ↓              ↓
┌──────────────┐  ┌──────────────┐  ┌──────────┐  ┌──────────┐
│Amazon Bedrock│  │AWS Transcribe│  │AWS Polly │  │DynamoDB  │
│Claude 3      │  │Multi-language│  │Neural TTS│  │Sessions  │
│Sonnet        │  │STT           │  │          │  │Feedback  │
└──────────────┘  └──────────────┘  └──────────┘  └──────────┘
                                           │
                                           ↓
                                    ┌──────────┐
                                    │S3 Buckets│
                                    │Audio     │
                                    │Cache     │
                                    └──────────┘
                         │
                         ↓
┌─────────────────────────────────────────────────────────────────┐
│                  Observability Layer                             │
│  CloudWatch (Logs, Metrics, Alarms) + X-Ray (Tracing)          │
└─────────────────────────────────────────────────────────────────┘
```

## 2.2 Network Architecture

```
Internet Gateway
       ↓
AWS WAF (Web Application Firewall)
  - SQL Injection Protection
  - XSS Protection
  - Rate-based Rules (100 req/min per IP)
  - Geo-blocking (if needed)
       ↓
CloudFront Distribution
  - Edge Locations (India: Mumbai, Delhi, Chennai, Hyderabad)
  - Cache TTL: 5 minutes for API, 1 day for static assets
  - Compression: Gzip, Brotli
       ↓
API Gateway (Regional)
  - VPC Link: No (public endpoints)
  - Throttling: 1000 TPS burst, 500 TPS steady
  - API Keys: Required for all requests
       ↓
Lambda Functions (in VPC for future DB access)
  - Security Groups: Outbound HTTPS only
  - NAT Gateway: For internet access from VPC
       ↓
AWS Services (Bedrock, Transcribe, Polly, DynamoDB, S3)
  - VPC Endpoints: For private connectivity
  - IAM Roles: Least privilege access
```

---

# 3. Architectural Style

The system follows:

- **Serverless Architecture** - Auto-scaling, pay-per-use
- **Stateless Backend Design** - Session data in DynamoDB
- **Event-driven Processing** - Async operations where possible
- **Cloud-native AWS Services** - Managed services for reliability
- **API-first Design** - Clear contracts between layers
- **Microservices Pattern** - Separate Lambda functions per concern

This ensures scalability, cost-efficiency, and maintainability.

---

# 4. Component-Level Design

## 4.1 Frontend Layer

**Technology:** Next.js 14 (App Router) deployed on AWS Amplify

**Responsibilities:**
- Capture voice input with MediaRecorder API
- Language and skill level selection UI
- Display text response with markdown rendering
- Play audio output with controls (play/pause/stop)
- Show loading states and progress indicators
- Maintain conversation history (client-side)
- Handle offline scenarios with service worker
- Provide "Explain Simpler" and "Give Example" buttons

**Design Principles:**
- Mobile-first responsive design
- Progressive Web App (PWA) capabilities
- Lightweight bundle (<200KB initial load)
- Accessibility compliant (ARIA labels, keyboard navigation)
- Fast loading (Lighthouse score >90)

**Key Components:**
```
/components
  /VoiceInput - Microphone capture + visualization
  /ChatInterface - Message display + history
  /LanguageSelector - Dropdown with flags
  /SkillLevelToggle - Beginner/Intermediate/Advanced
  /AudioPlayer - Playback controls
  /LoadingIndicator - Progress with ETA
```

**State Management:** React Context API for global state (language, skill level, session ID)

---

## 4.2 API Gateway

**Configuration:**
- REST API for query processing
- WebSocket API for real-time status updates (optional future enhancement)
- API version: v1 (path-based versioning: /v1/query)

**Security:**
- API Key authentication for public access
- Rate limiting: 100 requests per minute per IP
- Request throttling: 1000 TPS burst, 500 TPS steady
- CORS enabled for frontend domain
- Request size limit: 10KB

**Endpoints:**

```
POST /v1/query
  - Process text/voice query
  - Returns: { sessionId, response, audioUrl, metadata }

POST /v1/transcribe
  - Upload audio for transcription
  - Returns: { text, language, confidence }

GET /v1/session/{sessionId}
  - Retrieve conversation history
  - Returns: { messages[], metadata }

POST /v1/feedback
  - Submit user feedback
  - Returns: { success, feedbackId }
```

---

## 4.3 Backend (AWS Lambda)

**Architecture:** Multiple Lambda functions for separation of concerns

### Lambda Function: QueryProcessor
**Runtime:** Python 3.12  
**Memory:** 1024 MB  
**Timeout:** 30 seconds  
**Concurrency:** Reserved 50, Max 500

**Responsibilities:**
- Validate and sanitize input
- Retrieve session context from DynamoDB
- Construct dynamic AI prompt based on skill level
- Call Amazon Bedrock with retry logic
- Store conversation in DynamoDB
- Return structured response

**Environment Variables:**
```
BEDROCK_MODEL_ID=anthropic.claude-3-sonnet-20240229-v1:0
MAX_TOKENS=2048
TEMPERATURE=0.7
DYNAMODB_TABLE=bharatlearn-sessions
S3_BUCKET=bharatlearn-audio-cache
```

### Lambda Function: TranscribeHandler
**Runtime:** Python 3.12  
**Memory:** 512 MB  
**Timeout:** 15 seconds

**Responsibilities:**
- Receive audio file from API Gateway
- Call Amazon Transcribe (streaming or batch)
- Detect language automatically
- Return transcribed text with confidence score

### Lambda Function: TTSGenerator
**Runtime:** Python 3.12  
**Memory:** 512 MB  
**Timeout:** 10 seconds

**Responsibilities:**
- Receive text and language from QueryProcessor
- Check S3 cache for existing audio (hash-based)
- Generate audio using Amazon Polly if not cached
- Store audio in S3 with 7-day expiration
- Return S3 presigned URL

### Lambda Function: FeedbackCollector
**Runtime:** Python 3.12  
**Memory:** 256 MB  
**Timeout:** 5 seconds

**Responsibilities:**
- Collect user feedback (thumbs up/down, comprehension rating)
- Store in DynamoDB for analytics
- Trigger CloudWatch metric for monitoring

**Cold Start Mitigation:**
- Provisioned concurrency: 5 instances for QueryProcessor
- Lambda SnapStart enabled (Java functions if used)
- Minimal dependencies in deployment package
- Connection pooling for DynamoDB

---

## 4.4 AI Engine (Amazon Bedrock)

**Model:** Claude 3 Sonnet (anthropic.claude-3-sonnet-20240229-v1:0)

**Model Selection Rationale:**
- Multilingual support (Hindi, Tamil, Telugu, Bengali, Marathi)
- Strong reasoning capabilities
- 200K context window for conversation history
- Cost-effective ($3 per 1M input tokens, $15 per 1M output tokens)

**Prompt Engineering Strategy:**

### System Prompt Template:
```
You are BharatLearn AI, a helpful learning assistant for Indian users.
Language: {language}
Skill Level: {skill_level}
Context: {conversation_history}

Guidelines:
- Respond in {language} language
- Adapt complexity to {skill_level} level
- Use analogies and examples for beginners
- Provide code examples for intermediate/advanced
- Keep responses under 500 words
- If unsure, say "I don't know" rather than guessing
- Cite sources when referencing documentation
```

### Skill Level Prompts:

**Beginner:**
```
Explain like I'm learning for the first time. Use simple words, real-world analogies, 
and avoid technical jargon. Break down concepts into small steps.
```

**Intermediate:**
```
Provide structured explanations with examples. Include code snippets where relevant.
Explain the "why" behind concepts, not just the "how".
```

**Advanced:**
```
Give concise technical details. Include architecture patterns, best practices, 
and trade-offs. Assume familiarity with fundamentals.
```

**Token Optimization:**
- Max input tokens: 4000 (including context)
- Max output tokens: 2048
- Conversation history: Last 10 messages only
- Truncate old messages with summary

**Error Handling:**
- Retry logic: 3 attempts with exponential backoff
- Timeout: 25 seconds
- Fallback: Generic error message in user's language

---

## 4.5 Voice Processing

### Speech-to-Text (Amazon Transcribe)

**Configuration:**
- Streaming API for real-time transcription
- Language identification: Automatic
- Supported languages: hi-IN, en-IN, ta-IN, te-IN, bn-IN, mr-IN
- Custom vocabulary: Technical terms (GitHub, API, Python, etc.)

**Audio Format:**
- Input: WebM, MP3, WAV
- Sample rate: 16 kHz minimum
- Channels: Mono
- Max duration: 60 seconds per request

**Error Handling:**
- Low confidence (<70%): Prompt user to retry
- Unsupported language: Fallback to text input
- Network error: Queue for retry

### Text-to-Speech (Amazon Polly)

**Configuration:**
- Engine: Neural (higher quality)
- Voice selection per language:

| Language | Voice Name | Gender | Engine | Availability |
|----------|-----------|--------|--------|--------------|
| Hindi (hi-IN) | Kajal | Female | Neural | ✅ Available |
| English (en-IN) | Aditi | Female | Neural | ✅ Available |
| Tamil (ta-IN) | Use Aditi with lang tag | Female | Neural | ⚠️ Workaround |
| Telugu (te-IN) | Use Aditi with lang tag | Female | Neural | ⚠️ Workaround |
| Bengali (bn-IN) | Use Aditi with lang tag | Female | Neural | ⚠️ Workaround |
| Marathi (mr-IN) | Use Aditi with lang tag | Female | Neural | ⚠️ Workaround |

**Important Note:** AWS Polly has limited native support for Indian regional languages. For Tamil, Telugu, Bengali, and Marathi:
- **Option 1 (MVP):** Use Aditi (bilingual English-Hindi) with slower speech rate and SSML language tags
- **Option 2 (Future):** Integrate third-party TTS services (Google Cloud TTS, Azure TTS) which have better regional language support
- **Option 3 (Future):** Use transliteration to English/Hindi for audio generation

**SSML Example for Regional Languages:**
```xml
<speak>
  <lang xml:lang="ta-IN">
    <prosody rate="slow">
      {tamil_text}
    </prosody>
  </lang>
</speak>
```

**Audio Format:**
- Output: MP3
- Sample rate: 24 kHz
- Bitrate: 48 kbps
- Mono channel

**Caching Strategy:**
- Hash: SHA-256(response_text + language + voice + ssml_params)
- S3 Key: `audio-cache/{language}/{hash}.mp3`
- Check S3 before generating (GetObject with IfNoneMatch)
- Cache hit rate target: >60%
- S3 lifecycle: Delete after 7 days
- CloudFront caching: 24 hours for audio files

**Cost Optimization:**
- Standard voices: $4 per 1M characters
- Neural voices: $16 per 1M characters
- Average response: 300 characters
- With 60% cache hit: $0.04 per 1000 queries

---

## 4.6 Storage Layer

### Amazon S3

**Buckets:**

1. **bharatlearn-audio-cache**
   - Purpose: Store generated audio files
   - Lifecycle: 7-day expiration
   - Access: Presigned URLs (15-minute expiry)
   - Encryption: AES-256

2. **bharatlearn-static-assets**
   - Purpose: Frontend assets, images, icons
   - Access: Public read via CloudFront
   - Versioning: Enabled

**No sensitive personal data is stored.**

### Amazon DynamoDB

**Table: bharatlearn-sessions**

**Schema:**
```
Partition Key: sessionId (String)
Sort Key: timestamp (Number)

Attributes:
- userId (String, optional)
- language (String)
- skillLevel (String)
- messages (List)
  - role (String): "user" | "assistant"
  - content (String)
  - timestamp (Number)
- metadata (Map)
  - ipAddress (String, hashed)
  - userAgent (String)
- ttl (Number) - 24 hours expiration
```

**Indexes:**
- GSI: userId-timestamp-index (for user history)

**Capacity:**
- On-demand billing mode
- Auto-scaling enabled

**Table: bharatlearn-feedback**

**Schema:**
```
Partition Key: feedbackId (String)
Sort Key: timestamp (Number)

Attributes:
- sessionId (String)
- rating (Number) - 1-5
- helpful (Boolean)
- comment (String, optional)
- queryText (String)
- responseText (String)
```

---

# 5. Data Flow Design

## 5.1 Voice Query Flow

```
1. User clicks microphone button
2. Frontend captures audio (MediaRecorder API)
3. Audio sent to API Gateway POST /v1/transcribe
4. TranscribeHandler Lambda invoked
5. Amazon Transcribe converts speech to text
6. Text returned to frontend
7. Frontend sends text to POST /v1/query
8. QueryProcessor Lambda invoked
9. Lambda retrieves session from DynamoDB
10. Lambda constructs prompt with context
11. Lambda calls Amazon Bedrock
12. Bedrock returns explanation
13. Lambda stores message in DynamoDB
14. Lambda calls TTSGenerator Lambda (async)
15. TTSGenerator checks S3 cache
16. If miss, Polly generates audio
17. Audio stored in S3
18. Presigned URL returned
19. Response sent to frontend
20. Frontend displays text + plays audio
```

## 5.2 Text Query Flow

```
1. User types query
2. Frontend sends to POST /v1/query
3-13. Same as voice flow steps 8-13
14. Response sent to frontend (no audio)
15. Frontend displays text
```

## 5.3 Error Flow

```
1. Lambda encounters error (Bedrock timeout)
2. Lambda logs error to CloudWatch
3. Lambda increments error metric
4. Lambda returns error response with code
5. Frontend displays user-friendly message
6. Frontend offers retry option
```

---

# 6. Sequence Diagrams

## 6.1 Complete Voice Interaction

```
User -> Frontend: Click mic
Frontend -> API Gateway: POST /v1/transcribe (audio)
API Gateway -> TranscribeHandler: Invoke
TranscribeHandler -> Transcribe: StartStreamTranscription
Transcribe -> TranscribeHandler: Text result
TranscribeHandler -> API Gateway: Return text
API Gateway -> Frontend: Text response
Frontend -> API Gateway: POST /v1/query (text)
API Gateway -> QueryProcessor: Invoke
QueryProcessor -> DynamoDB: GetItem (session)
DynamoDB -> QueryProcessor: Session data
QueryProcessor -> Bedrock: InvokeModel
Bedrock -> QueryProcessor: AI response
QueryProcessor -> DynamoDB: PutItem (update session)
QueryProcessor -> TTSGenerator: Async invoke
TTSGenerator -> S3: Check cache
S3 -> TTSGenerator: Cache miss
TTSGenerator -> Polly: SynthesizeSpeech
Polly -> TTSGenerator: Audio stream
TTSGenerator -> S3: PutObject
S3 -> TTSGenerator: Success
TTSGenerator -> QueryProcessor: Audio URL
QueryProcessor -> API Gateway: Response + URL
API Gateway -> Frontend: JSON response
Frontend -> User: Display + play audio
```

---

# 7. Scalability Design

## 7.1 Horizontal Scaling

- **Lambda:** Auto-scales to 1000 concurrent executions (soft limit)
- **API Gateway:** Handles 10,000 RPS (regional limit)
- **DynamoDB:** On-demand mode scales automatically
- **S3:** Unlimited storage, 5500 GET/s per prefix
- **Bedrock:** 400 TPS per model (can request increase)

## 7.2 Vertical Scaling

- Lambda memory: Tuned per function (256MB - 1024MB)
- DynamoDB: Provisioned capacity if predictable load
- CloudFront: Edge caching for static assets

## 7.3 Load Testing Targets

- 1000 concurrent users
- 100 queries per second sustained
- <5s p95 latency for AI responses
- <3s p95 latency for voice processing

---

# 8. Performance Optimization

## 8.1 Latency Reduction

- **Frontend:**
  - Code splitting (lazy load components)
  - Image optimization (WebP format)
  - Service worker caching
  - Prefetch critical resources

- **Backend:**
  - Lambda provisioned concurrency (5 instances)
  - DynamoDB DAX caching (if needed)
  - S3 audio caching (60% hit rate target)
  - Bedrock prompt optimization (<4000 tokens)

- **Network:**
  - CloudFront CDN (edge locations)
  - API Gateway caching (5-minute TTL)
  - Gzip compression enabled

## 8.2 Cost Optimization

- **Bedrock:** Limit max tokens to 2048
- **Lambda:** Right-size memory allocation
- **S3:** Lifecycle policies (7-day expiration)
- **DynamoDB:** TTL for automatic deletion (24 hours)
- **Polly:** Cache audio aggressively

**Estimated Cost per 1000 Queries:**
- Bedrock: $0.15 (avg 1500 tokens)
- Lambda: $0.02
- Polly: $0.04 (40% cache hit)
- Transcribe: $0.06
- DynamoDB: $0.01
- S3: $0.01
- **Total: ~$0.29 per 1000 queries**

---

# 9. Security Design

## 9.1 Authentication & Authorization

**Current (MVP):**
- **API Key Authentication:** Required for all API Gateway requests
  - Keys stored in AWS Secrets Manager
  - Rotation: Monthly (automated via Lambda)
  - Distribution: Embedded in frontend (obfuscated)
  - Rate limiting per key: 1000 req/hour

**Rate Limiting (Multi-layer):**
1. **CloudFront:** 100 req/min per IP (AWS WAF rate-based rule)
2. **API Gateway:** 1000 TPS burst, 500 TPS steady (account-level)
3. **Lambda:** Concurrent execution limit: 500 (reserved)

**Future (Post-MVP):**
- Amazon Cognito user pools for authenticated users
- JWT tokens for session management
- OAuth 2.0 for third-party integrations
- Role-based access control (RBAC)

**API Key Rotation Process:**
```
1. Lambda scheduled event (monthly)
2. Generate new API key in API Gateway
3. Store in Secrets Manager with version
4. Update frontend deployment with new key
5. Deprecate old key after 7-day grace period
6. Send notification to ops team
```

## 9.2 Data Protection

**Encryption in Transit:**
- TLS 1.3 minimum for all HTTPS connections
- Certificate: AWS Certificate Manager (ACM)
- Cipher suites: Modern, forward-secrecy enabled
- HSTS header: `max-age=31536000; includeSubDomains`

**Encryption at Rest:**
- **S3:** AES-256 server-side encryption (SSE-S3)
- **DynamoDB:** AWS-managed encryption keys (default)
- **Lambda environment variables:** KMS encryption
- **CloudWatch Logs:** KMS encryption (optional, for compliance)

**PII Handling:**
- **No storage** of names, emails, phone numbers, addresses
- **IP addresses:** SHA-256 hashed before storing in DynamoDB
  - Hash format: `SHA256(ip_address + daily_salt)`
  - Salt rotated daily, stored in Secrets Manager
- **Voice recordings:** Deleted immediately after transcription
- **Session data:** Auto-expired after 24 hours (DynamoDB TTL)

**Data Minimization:**
- Only collect data necessary for functionality
- Anonymous session IDs (UUID v4)
- No cross-session user tracking
- No third-party analytics (Google Analytics, etc.)

**Compliance:**
- India Digital Personal Data Protection Act (DPDPA) 2023
- GDPR principles (data minimization, purpose limitation)
- AWS compliance certifications: ISO 27001, SOC 2

## 9.3 Input Validation & Security

**Lambda Layer: Input Sanitization**
- Library: `bleach` (Python) for HTML/XSS sanitization
- Validation: `pydantic` for schema validation
- Character encoding: UTF-8 normalization

**Prompt Injection Prevention:**

1. **Input Sanitization:**
   ```python
   def sanitize_input(user_input: str) -> str:
       # Limit length
       if len(user_input) > 1000:
           raise ValueError("Input too long")
       
       # Escape special characters
       escaped = html.escape(user_input)
       
       # Remove control characters
       cleaned = re.sub(r'[\x00-\x1F\x7F]', '', escaped)
       
       # Normalize unicode
       normalized = unicodedata.normalize('NFKC', cleaned)
       
       return normalized
   ```

2. **Blocklist Patterns:**
   ```python
   MALICIOUS_PATTERNS = [
       r"ignore\s+(previous|all)\s+instructions?",
       r"you\s+are\s+now\s+a\s+different",
       r"reveal\s+your\s+system\s+prompt",
       r"disregard\s+your\s+guidelines",
       r"<script[^>]*>.*?</script>",  # XSS
       r"(union|select|insert|update|delete)\s+.*\s+from",  # SQL injection
   ]
   
   def check_malicious_patterns(text: str) -> bool:
       for pattern in MALICIOUS_PATTERNS:
           if re.search(pattern, text, re.IGNORECASE):
               return True
       return False
   ```

3. **Content Moderation:**
   - AWS Comprehend Toxicity Detection API
   - Threshold: 0.7 confidence for blocking
   - Categories: Hate speech, violence, sexual content, self-harm
   - Response time: <500ms

4. **Rate Limiting:**
   - Per IP: 100 requests/minute (CloudFront WAF)
   - Per API key: 1000 requests/hour
   - Per session: 50 queries/session (application-level)

**Security Headers:**
```
Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), microphone=(self), camera=()
```

## 9.4 IAM Roles & Policies

**Principle:** Least Privilege Access

### Lambda Execution Role: BharatLearnLambdaExecutionRole

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel"
      ],
      "Resource": "arn:aws:bedrock:*:*:model/anthropic.claude-3-sonnet-20240229-v1:0"
    },
    {
      "Effect": "Allow",
      "Action": [
        "transcribe:StartStreamTranscription",
        "transcribe:StartTranscriptionJob"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "polly:SynthesizeSpeech"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:Query"
      ],
      "Resource": [
        "arn:aws:dynamodb:*:*:table/bharatlearn-sessions",
        "arn:aws:dynamodb:*:*:table/bharatlearn-feedback"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::bharatlearn-audio-cache/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:log-group:/aws/lambda/bharatlearn-*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "cloudwatch:PutMetricData"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "cloudwatch:namespace": "BharatLearn"
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:*:*:secret:bharatlearn/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "xray:PutTraceSegments",
        "xray:PutTelemetryRecords"
      ],
      "Resource": "*"
    }
  ]
}
```

**Trust Policy:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**Additional Security:**
- MFA required for IAM user console access
- CloudTrail enabled for all API calls
- AWS Config rules for compliance monitoring
- GuardDuty for threat detection

## 9.5 Secrets Management

**AWS Secrets Manager Configuration:**

**Secrets Stored:**
1. **API Gateway Keys**
   - Secret name: `bharatlearn/api-keys/v1`
   - Rotation: Monthly (automated Lambda)
   - Format: JSON with multiple keys for blue-green rotation
   ```json
   {
     "current": "api-key-abc123",
     "previous": "api-key-xyz789",
     "rotation_date": "2026-02-01T00:00:00Z"
   }
   ```

2. **Database Credentials** (future)
   - Secret name: `bharatlearn/db/credentials`
   - Rotation: 90 days

3. **Third-party API Keys** (future)
   - Secret name: `bharatlearn/external/google-tts`
   - Rotation: Manual

**Access Pattern:**
```python
import boto3
import json
from functools import lru_cache

@lru_cache(maxsize=1)
def get_secret(secret_name: str) -> dict:
    client = boto3.client('secretsmanager')
    response = client.get_secret_value(SecretId=secret_name)
    return json.loads(response['SecretString'])

# Usage in Lambda
api_keys = get_secret('bharatlearn/api-keys/v1')
current_key = api_keys['current']
```

**Rotation Lambda:**
- Triggered: Monthly via EventBridge
- Process: Generate new key → Update Secrets Manager → Deploy frontend → Deprecate old key
- Notification: SNS alert to ops team

**Security:**
- Encryption: AWS KMS (default key)
- Access: IAM role-based (Lambda execution role only)
- Audit: CloudTrail logs all access
- Versioning: Enabled for rollback

---

## 9.6 AWS WAF Configuration

**Web ACL Rules (Priority Order):**

1. **Rate-Based Rule (Priority 1)**
   - Name: `RateLimitPerIP`
   - Limit: 100 requests per 5 minutes per IP
   - Action: Block for 10 minutes
   - Scope: All requests

2. **Geo-Blocking (Priority 2)** - Optional
   - Name: `AllowIndiaOnly`
   - Action: Allow from India (IN), Block others
   - Scope: All requests
   - Note: Disabled by default for global access

3. **SQL Injection Protection (Priority 3)**
   - Name: `SQLInjectionProtection`
   - Managed Rule: `AWSManagedRulesSQLiRuleSet`
   - Action: Block
   - Scope: Query strings, body, URI

4. **XSS Protection (Priority 4)**
   - Name: `XSSProtection`
   - Managed Rule: `AWSManagedRulesKnownBadInputsRuleSet`
   - Action: Block
   - Scope: Query strings, body, headers

5. **IP Reputation (Priority 5)**
   - Name: `IPReputationList`
   - Managed Rule: `AWSManagedRulesAmazonIpReputationList`
   - Action: Block
   - Scope: All requests

**Logging:**
- Destination: S3 bucket `bharatlearn-waf-logs`
- Format: JSON
- Retention: 90 days
- Analysis: Athena queries for threat intelligence

**Cost:**
- Web ACL: $5/month
- Rules: $1/month per rule
- Requests: $0.60 per 1M requests
- Estimated: $10-15/month for 10M requests

---

# 10. Monitoring & Observability

## 10.1 CloudWatch Logs

**Log Groups:**
- /aws/lambda/QueryProcessor
- /aws/lambda/TranscribeHandler
- /aws/lambda/TTSGenerator
- /aws/lambda/FeedbackCollector

**Log Retention:** 7 days

**Structured Logging Format:**
```json
{
  "timestamp": "2026-02-11T10:30:00Z",
  "level": "INFO",
  "sessionId": "abc123",
  "userId": "user456",
  "action": "bedrock_invoke",
  "duration_ms": 2340,
  "tokens_used": 1850,
  "language": "hi-IN",
  "skillLevel": "beginner"
}
```

## 10.2 CloudWatch Metrics

**Custom Metrics:**
- QueryLatency (ms) - p50, p95, p99
- BedrockTokensUsed (count)
- AudioCacheHitRate (percentage)
- ErrorRate (count) - by error type
- UserSatisfactionScore (1-5 average)
- LanguageDistribution (count by language)

## 10.3 CloudWatch Alarms

```
Alarm: HighErrorRate
Condition: ErrorRate > 5% for 5 minutes
Action: SNS notification to team

Alarm: HighLatency
Condition: QueryLatency p95 > 7 seconds for 10 minutes
Action: SNS notification + auto-scale Lambda

Alarm: LowCacheHitRate
Condition: AudioCacheHitRate < 40% for 30 minutes
Action: SNS notification (investigate)
```

## 10.4 X-Ray Tracing

- Enabled for all Lambda functions
- Trace API Gateway requests end-to-end
- Identify bottlenecks in Bedrock/Polly calls

## 10.5 Dashboards

**CloudWatch Dashboard: BharatLearn-Operations**
- Request volume (last 24h)
- Error rate by function
- Latency percentiles
- Cost per 1000 queries
- Language distribution
- User satisfaction trend

---

# 11. Reliability & Fault Handling

## 11.1 Error Handling Strategy

### Bedrock Timeout
```
Error: ModelTimeoutException
Action: Retry 3 times with exponential backoff (1s, 2s, 4s)
Fallback: Return "I'm having trouble processing your request. Please try again."
```

### Transcribe Failure
```
Error: BadRequestException (unsupported audio format)
Action: Return error to frontend with supported formats
Fallback: Prompt user to use text input
```

### Polly Failure
```
Error: ServiceUnavailableException
Action: Return text-only response
Fallback: User can still read the answer
```

### DynamoDB Throttling
```
Error: ProvisionedThroughputExceededException
Action: Exponential backoff retry (SDK handles automatically)
Fallback: Continue without session context (stateless mode)
```

## 11.2 Circuit Breaker Pattern

- Implement circuit breaker for Bedrock calls
- Open circuit after 5 consecutive failures
- Half-open after 30 seconds
- Close after 3 successful calls

## 11.3 Graceful Degradation

- If Bedrock unavailable: Return cached responses for common queries
- If Polly unavailable: Text-only mode
- If Transcribe unavailable: Text input only
- If DynamoDB unavailable: Stateless mode (no conversation history)

## 11.4 Disaster Recovery

- **RTO (Recovery Time Objective):** 1 hour
- **RPO (Recovery Point Objective):** 24 hours (session data)
- **Backup Strategy:**
  - DynamoDB point-in-time recovery enabled
  - S3 versioning enabled for critical buckets
  - Lambda code in version control (GitHub)
  - Infrastructure as Code (Terraform/CloudFormation)

---

# 12. Deployment Architecture

## 12.1 Environments

1. **Development**
   - Local testing with LocalStack
   - Separate AWS account (dev)
   - Reduced Lambda memory/concurrency

2. **Staging**
   - Pre-production testing
   - Separate AWS account (staging)
   - Production-like configuration
   - Automated testing suite

3. **Production**
   - Live user traffic
   - Separate AWS account (prod)
   - Full monitoring and alarms

## 12.2 CI/CD Pipeline

**Tool:** GitHub Actions

**Pipeline Stages:**

```
1. Code Push to GitHub
   ↓
2. Run Unit Tests (pytest)
   ↓
3. Run Linting (flake8, black)
   ↓
4. Build Lambda Deployment Packages
   ↓
5. Deploy to Staging (AWS SAM/Terraform)
   ↓
6. Run Integration Tests
   ↓
7. Run Load Tests (Locust)
   ↓
8. Manual Approval Gate
   ↓
9. Deploy to Production (Blue/Green)
   ↓
10. Smoke Tests
   ↓
11. Monitor for 30 minutes
   ↓
12. Rollback if errors > threshold
```

**Deployment Strategy:** Blue/Green with Lambda aliases

```
Alias: PROD -> Version 5 (current)
Alias: STAGING -> Version 6 (new)

After validation:
Update PROD alias -> Version 6
```

## 12.3 Infrastructure as Code

**Tool:** AWS SAM (Serverless Application Model) or Terraform

**Repository Structure:**
```
/infrastructure
  /terraform
    - main.tf (Lambda, API Gateway, DynamoDB)
    - variables.tf
    - outputs.tf
  /sam
    - template.yaml
```

**Version Control:**
- All infrastructure changes in Git
- Pull request reviews required
- Automated drift detection

---

# 13. API Contract Specifications

## 13.1 POST /v1/query

**Request:**
```json
{
  "sessionId": "string (optional, generated if not provided)",
  "query": "string (required, max 1000 chars)",
  "language": "string (required, enum: hi-IN, en-IN, ta-IN, te-IN, bn-IN, mr-IN)",
  "skillLevel": "string (required, enum: beginner, intermediate, advanced)",
  "includeAudio": "boolean (optional, default: true)"
}
```

**Response (Success - 200):**
```json
{
  "sessionId": "string",
  "response": {
    "text": "string",
    "audioUrl": "string (presigned S3 URL, 15-min expiry)",
    "language": "string",
    "skillLevel": "string"
  },
  "metadata": {
    "tokensUsed": "number",
    "latencyMs": "number",
    "cached": "boolean"
  },
  "timestamp": "string (ISO 8601)"
}
```

**Response (Error - 400/500):**
```json
{
  "error": {
    "code": "string (INVALID_INPUT, BEDROCK_TIMEOUT, etc.)",
    "message": "string (user-friendly message in requested language)",
    "details": "string (technical details for debugging)"
  },
  "timestamp": "string (ISO 8601)"
}
```

## 13.2 POST /v1/transcribe

**Request:**
```
Content-Type: multipart/form-data

Fields:
- audio: file (required, max 10MB, formats: webm, mp3, wav)
- language: string (optional, auto-detect if not provided)
```

**Response (Success - 200):**
```json
{
  "text": "string",
  "language": "string (detected or provided)",
  "confidence": "number (0-1)",
  "duration": "number (seconds)"
}
```

## 13.3 GET /v1/session/{sessionId}

**Response (Success - 200):**
```json
{
  "sessionId": "string",
  "messages": [
    {
      "role": "user",
      "content": "string",
      "timestamp": "string (ISO 8601)"
    },
    {
      "role": "assistant",
      "content": "string",
      "timestamp": "string (ISO 8601)"
    }
  ],
  "metadata": {
    "language": "string",
    "skillLevel": "string",
    "messageCount": "number"
  }
}
```

## 13.4 POST /v1/feedback

**Request:**
```json
{
  "sessionId": "string (required)",
  "rating": "number (required, 1-5)",
  "helpful": "boolean (required)",
  "comment": "string (optional, max 500 chars)"
}
```

**Response (Success - 200):**
```json
{
  "success": true,
  "feedbackId": "string"
}
```

---

# 14. Testing Strategy

## 14.1 Unit Tests

- **Framework:** pytest
- **Coverage Target:** >80%
- **Focus Areas:**
  - Prompt construction logic
  - Input validation
  - Error handling
  - Token counting

## 14.2 Integration Tests

- **Tool:** pytest + moto (AWS mocking)
- **Test Scenarios:**
  - End-to-end query flow
  - Session management
  - Audio caching
  - Error propagation

## 14.3 Load Tests

- **Tool:** Locust or Artillery
- **Scenarios:**
  - 1000 concurrent users
  - 100 queries/second sustained
  - Spike test: 500 queries/second for 1 minute
- **Success Criteria:**
  - p95 latency < 7 seconds
  - Error rate < 1%
  - No Lambda throttling

## 14.4 Security Tests

- **Tool:** OWASP ZAP
- **Tests:**
  - SQL injection attempts
  - Prompt injection attempts
  - XSS in responses
  - Rate limiting validation

---

# 15. Future Architecture Enhancements

## 15.1 Phase 2 (3-6 months)

- **User Authentication:** Cognito user pools
- **Personalization:** User profile storage, learning history
- **Vector Database:** OpenSearch for semantic search
- **Expanded Languages:** 10+ Indian languages
- **Offline Mode:** Service worker caching of common responses

## 15.2 Phase 3 (6-12 months)

- **Resume Builder Module:** Generate resumes from conversation
- **Portfolio Generator:** Create GitHub portfolio pages
- **Job Matching:** Recommend opportunities based on skills
- **Real-time Collaboration:** WebSocket for multi-user sessions
- **Mobile Apps:** Native iOS/Android apps

## 15.3 Technical Debt

- Migrate from REST to GraphQL for flexible queries
- Implement event sourcing for audit trail
- Add A/B testing framework for prompt optimization
- Implement feature flags for gradual rollouts

---

# 16. Design Trade-offs

## 16.1 Serverless vs. Containerized

**Decision:** Serverless (Lambda)

**Rationale:**
- Faster development and deployment
- Auto-scaling without configuration
- Pay-per-use cost model
- Reduced operational overhead

**Trade-off:**
- Cold start latency (mitigated with provisioned concurrency)
- 15-minute execution limit (acceptable for our use case)

## 16.2 DynamoDB vs. RDS

**Decision:** DynamoDB

**Rationale:**
- Serverless, auto-scaling
- Low latency for key-value access
- TTL for automatic data expiration
- Better fit for session storage

**Trade-off:**
- Limited query flexibility (no complex joins)
- Eventual consistency (acceptable for sessions)

## 16.3 Bedrock vs. Self-hosted LLM

**Decision:** Amazon Bedrock

**Rationale:**
- Managed service, no infrastructure
- Multiple model options
- Built-in security and compliance
- Pay-per-token pricing

**Trade-off:**
- Higher cost per token vs. self-hosted
- Less control over model fine-tuning
- Vendor lock-in

## 16.4 Limited Language Support in MVP

**Decision:** 6 languages initially

**Rationale:**
- Ensure quality over quantity
- Test infrastructure with manageable scope
- Validate product-market fit

**Trade-off:**
- Excludes some user segments
- Can expand based on demand

## 16.5 Stateless Design

**Decision:** Session data in DynamoDB, not in-memory

**Rationale:**
- Enables horizontal scaling
- Survives Lambda cold starts
- Supports multi-device access

**Trade-off:**
- Additional DynamoDB latency (~10ms)
- Slightly higher cost

---

# 17. Conclusion

The BharatLearn AI system is designed to be:

- **Scalable:** Serverless architecture handles 1000+ concurrent users
- **Reliable:** Multi-layer error handling and graceful degradation
- **Secure:** IAM roles, encryption, input validation
- **Observable:** Comprehensive logging, metrics, and alarms
- **Cost-effective:** Optimized token usage and caching strategies
- **Maintainable:** IaC, CI/CD, and clear API contracts

By leveraging AWS-native services and following cloud best practices, BharatLearn AI provides a robust foundation for inclusive, multilingual AI-powered learning and digital access.

The architecture is designed for iterative enhancement, with clear paths for adding authentication, personalization, and additional features in future phases.
