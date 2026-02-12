# BharatLearn AI – Software Requirements Specification (SRS)

Version: 3.1  
Team: NirmaanX  
Product: BharatLearn AI  
Last Updated: February 12, 2026  
Document Owner: Product Manager  
Classification: Internal Use

---

## Executive Summary

BharatLearn AI is a voice-first, multilingual AI learning assistant designed to bridge India's digital divide. Built on AWS cloud infrastructure with Amazon Bedrock (Claude 3 Sonnet), AWS Transcribe, and AWS Polly, the system delivers personalized, skill-level-adapted explanations in 6 Indian languages.

**Key Capabilities:**
- Voice and text input with real-time processing
- Skill-level adaptation (Beginner/Intermediate/Advanced)
- Multi-language support (Hindi, English, Tamil, Telugu, Bengali, Marathi)
- Programming education and digital literacy guidance
- Session-based, privacy-first architecture

**Target Users:** Rural students, first-time developers, job seekers with limited English proficiency

**Success Criteria:** 80% comprehension rate, <5s response time, <$0.35 per 1000 queries

---

# 1. Introduction

## 1.1 Purpose
This document defines the detailed functional and non-functional requirements for BharatLearn AI, a voice-first, multilingual AI-powered learning and digital access assistant built using AWS cloud services.

## 1.2 Vision
To reduce the digital divide by delivering understandable, level-aware knowledge in local languages using AI and cloud technology.

## 1.3 Problem Context
Despite rapid digital growth in India:
- Technical education remains inaccessible to many
- Digital processes are complex and confusing
- Language barriers reduce learning participation
- Users drop off due to lack of guidance

Information exists but is not contextualized or personalized.

## 1.4 Success Metrics

| Metric | Target | Measurement Method | Review Frequency |
|--------|--------|-------------------|------------------|
| User comprehension rate | ≥80% | Post-interaction feedback survey (1-5 scale) | Weekly |
| Query success rate | ≥90% | Successful response without errors | Daily |
| Average session duration | ≥5 minutes | Analytics tracking | Weekly |
| User retention rate | ≥60% return within 7 days | Session ID tracking | Monthly |
| Response latency (p95) | <5 seconds | CloudWatch metrics | Real-time |
| Voice recognition accuracy | ≥85% | Transcribe confidence scores | Weekly |
| Audio cache hit rate | ≥60% | S3 cache metrics | Daily |
| Cost per 1000 queries | <$0.35 | AWS Cost Explorer | Monthly |
| Error rate | <2% | CloudWatch alarms | Real-time |
| User satisfaction score | ≥4.0/5.0 | Feedback ratings | Weekly |

## 1.5 Document Conventions

- **Priority Levels**: MUST (P0), SHOULD (P1), COULD (P2), WON'T (P3)
- **Requirement IDs**: Format [Category]-[Number] (e.g., FR-UI-001)
- **Acceptance Criteria**: Listed under "AC:" for each requirement
- **Dependencies**: Listed under "Depends on:" where applicable

---

# 2. Product Overview

BharatLearn AI is a cloud-based system that:

- Accepts voice or text queries
- Adapts responses based on skill level
- Supports multiple Indian languages
- Explains technical and digital processes
- Provides step-by-step guidance
- Maintains conversation context
- Ensures privacy and security

---

# 3. User Personas

## 3.1 Priya - Rural Student
**Demographics:**
- Age: 18-22
- Location: Rural Maharashtra
- Education: 12th grade completed
- Device: Android smartphone (budget model)
- Internet: 2G/3G mobile data

**Characteristics:**
- Limited English proficiency (prefers Marathi/Hindi)
- Beginner in programming
- Uses mobile device exclusively
- Needs voice-based learning due to typing difficulty
- Has 1-2 hours daily for learning

**Goals:**
- Learn basic programming to get IT job
- Understand how to use GitHub
- Apply for government skill programs

**Pain Points:**
- English tutorials are too difficult
- Text-heavy interfaces are overwhelming
- Doesn't know where to start learning
- Afraid of making mistakes

**User Story:**
"As a rural student, I want to learn programming in my native language so that I can get a job in IT without struggling with English."

## 3.2 Rahul - First-Time Developer
**Demographics:**
- Age: 23-28
- Location: Tier 2 city (Pune, Jaipur, Kochi)
- Education: Engineering graduate (non-CS)
- Device: Laptop + smartphone
- Internet: 4G/WiFi

**Characteristics:**
- Some technical exposure (basic coding)
- Comfortable with English but prefers Hindi for complex topics
- Needs structured explanations with examples
- Seeks GitHub and coding help
- Learning to switch careers to software development

**Goals:**
- Understand open-source projects
- Learn best practices and design patterns
- Build portfolio projects
- Prepare for technical interviews

**Pain Points:**
- Overwhelmed by too many resources
- Doesn't understand advanced documentation
- Needs guidance on what to learn next
- Struggles with debugging errors

**User Story:**
"As a first-time developer, I want step-by-step explanations of code repositories so that I can learn from real-world projects."

## 3.3 Sunita - Job Seeker
**Demographics:**
- Age: 25-35
- Location: Urban/semi-urban
- Education: Graduate (any field)
- Device: Smartphone
- Internet: 3G/4G

**Characteristics:**
- Wants help applying online for jobs/programs
- Needs digital literacy guidance
- Requires skill recommendations
- Comfortable with voice interaction
- Limited time (30 min daily)

**Goals:**
- Apply for government schemes online
- Understand required skills for job postings
- Learn digital tools (email, forms, portals)
- Get guidance on career paths

**Pain Points:**
- Government portals are confusing
- Doesn't know which skills to learn
- Afraid of making mistakes in applications
- Needs someone to explain step-by-step

**User Story:**
"As a job seeker, I want guidance on filling online applications so that I can apply for opportunities without making errors."

---

# 4. Functional Requirements

## 4.1 User Interface

### FR-UI-001: Mobile-First Responsive Interface [P0 - MUST]
**Description:** System shall provide a mobile-first responsive web interface that adapts to screen sizes from 320px to 2560px width.

**Acceptance Criteria:**
- AC1: Interface renders correctly on mobile (320px-767px), tablet (768px-1023px), and desktop (1024px+)
- AC2: All interactive elements have minimum touch target size of 44x44px
- AC3: Lighthouse mobile score ≥90
- AC4: No horizontal scrolling on any device

**Browser Support:**
- Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- iOS Safari 14+, Chrome Mobile 90+

---

### FR-UI-002: Language Selection [P0 - MUST]
**Description:** System shall allow language selection from 6 Indian languages with persistent preference.

**Supported Languages:**
- Hindi (hi-IN) - हिन्दी
- English (en-IN) - English
- Tamil (ta-IN) - தமிழ்
- Telugu (te-IN) - తెలుగు
- Bengali (bn-IN) - বাংলা
- Marathi (mr-IN) - मराठी

**Acceptance Criteria:**
- AC1: Language selector visible on first load
- AC2: Selected language persists in session storage
- AC3: All UI text updates within 200ms of selection
- AC4: Language flags/icons displayed for visual recognition
- AC5: Default language auto-detected from browser settings

**Depends on:** FR-V-004

---

### FR-UI-003: Skill Level Selection [P0 - MUST]
**Description:** System shall allow skill level selection with clear descriptions of each level.

**Skill Levels:**
- Beginner: "I'm new to this topic"
- Intermediate: "I have some experience"
- Advanced: "I want technical details"

**Acceptance Criteria:**
- AC1: Skill level selector visible before first query
- AC2: Tooltips explain each level in selected language
- AC3: Selected level persists throughout session
- AC4: User can change level mid-conversation
- AC5: Level change applies to next query, not retroactively

---

### FR-UI-004: Voice Input with Visual Feedback [P0 - MUST]
**Description:** System shall provide microphone input button with real-time visual recording indicator.

**Acceptance Criteria:**
- AC1: Microphone button clearly visible and labeled
- AC2: Browser permission prompt appears on first use
- AC3: Animated waveform or pulse indicator during recording
- AC4: Recording duration counter displayed (max 60 seconds)
- AC5: "Stop Recording" button appears during capture
- AC6: Error message if microphone permission denied
- AC7: Fallback to text input if microphone unavailable

**Depends on:** FR-V-001

---

### FR-UI-005: Text and Audio Response Display [P0 - MUST]
**Description:** System shall display text responses with markdown formatting and play audio responses with controls.

**Acceptance Criteria:**
- AC1: Text displayed with proper formatting (bold, italic, code blocks)
- AC2: Code syntax highlighting for supported languages
- AC3: Audio player with play/pause/stop controls
- AC4: Audio playback progress bar with time indicator
- AC5: Volume control slider
- AC6: Option to download audio file
- AC7: Text remains visible while audio plays

---

### FR-UI-006: Loading Indicators with ETA [P0 - MUST]
**Description:** System shall show loading indicators during AI processing with estimated wait time.

**Acceptance Criteria:**
- AC1: Loading spinner appears within 100ms of query submission
- AC2: Estimated wait time displayed after 2 seconds
- AC3: Progress indicator updates every second
- AC4: "Processing your query..." message in selected language
- AC5: Cancel button available after 5 seconds
- AC6: Timeout message after 30 seconds

---

### FR-UI-007: Audio Playback Control [P0 - MUST]
**Description:** System shall provide "Stop Speaking" button to interrupt audio playback immediately.

**Acceptance Criteria:**
- AC1: Stop button visible during audio playback
- AC2: Audio stops within 100ms of button click
- AC3: Playback position resets to beginning
- AC4: User can restart audio after stopping
- AC5: Keyboard shortcut (Space bar) to toggle play/pause

---

### FR-UI-008: Conversation History Display [P1 - SHOULD]
**Description:** System shall display conversation history within current session with scroll functionality.

**Acceptance Criteria:**
- AC1: All messages in session displayed chronologically
- AC2: User messages visually distinct from AI responses
- AC3: Timestamps shown for each message
- AC4: Scroll to bottom on new message
- AC5: Maximum 50 messages displayed (older messages truncated)
- AC6: "Clear History" button available
- AC7: History persists on page refresh (session storage)

---

### FR-UI-009: Connection Status Indicator [P1 - SHOULD]
**Description:** System shall show connection status and handle offline scenarios gracefully.

**Acceptance Criteria:**
- AC1: Online/offline indicator in header
- AC2: Warning message when connection lost
- AC3: Queued queries sent when connection restored
- AC4: Cached responses available offline
- AC5: "You are offline" banner with retry option

---

### FR-UI-010: Text Input Fallback [P0 - MUST]
**Description:** System shall provide text input field when voice is unavailable or user prefers typing.

**Acceptance Criteria:**
- AC1: Text input field always visible
- AC2: Placeholder text in selected language
- AC3: Character counter (max 1000 characters)
- AC4: Submit button or Enter key to send
- AC5: Shift+Enter for new line
- AC6: Input validation before submission

---

### FR-UI-011: Bookmark/Save Functionality [P2 - COULD]
**Description:** System shall allow users to bookmark/save important guidance for later reference.

**Acceptance Criteria:**
- AC1: Bookmark icon on each AI response
- AC2: Bookmarked items stored in session storage
- AC3: "Saved Items" section accessible from menu
- AC4: Maximum 20 bookmarks per session
- AC5: Export bookmarks as PDF or text file
- AC6: Clear all bookmarks option

---

### FR-UI-012: Feedback Mechanism [P0 - MUST]
**Description:** System shall provide thumbs up/down and rating mechanism for each response.

**Acceptance Criteria:**
- AC1: Thumbs up/down buttons on each response
- AC2: Optional comment field for detailed feedback
- AC3: 1-5 star rating for comprehension
- AC4: "Was this helpful?" prompt in selected language
- AC5: Feedback submitted asynchronously
- AC6: Thank you message after submission
- AC7: Feedback data sent to analytics

**Depends on:** FR-DH-003

---

### FR-UI-013: Accessibility Features [P0 - MUST]
**Description:** System shall support keyboard navigation and screen reader compatibility.

**Acceptance Criteria:**
- AC1: All interactive elements keyboard accessible
- AC2: Logical tab order throughout interface
- AC3: ARIA labels on all buttons and inputs
- AC4: Focus indicators visible on all elements
- AC5: Skip to main content link
- AC6: Screen reader announces loading states
- AC7: High contrast mode support

---

## 4.2 Voice Processing

### FR-V-001: Voice Input Capture [P0 - MUST]
**Description:** System shall capture user voice input with visual feedback using browser MediaRecorder API.

**Technical Specifications:**
- Audio format: WebM, MP3, or WAV
- Sample rate: 16 kHz minimum
- Channels: Mono
- Max duration: 60 seconds per recording
- Max file size: 10 MB

**Acceptance Criteria:**
- AC1: Recording starts within 500ms of button click
- AC2: Visual waveform animation during recording
- AC3: Recording stops automatically at 60 seconds
- AC4: User can manually stop recording anytime
- AC5: Audio preview before submission (optional)
- AC6: Error handling for unsupported browsers

---

### FR-V-002: Speech-to-Text Conversion [P0 - MUST]
**Description:** System shall convert speech to text using AWS Transcribe with Indian English and regional language models.

**Acceptance Criteria:**
- AC1: Transcription completes within 3 seconds for 30-second audio
- AC2: Confidence score ≥70% for acceptance
- AC3: Low confidence prompts user to retry
- AC4: Automatic language detection if not specified
- AC5: Custom vocabulary for technical terms (API, GitHub, Python, etc.)
- AC6: Punctuation and capitalization applied automatically

**Depends on:** FR-V-001

---

### FR-V-003: Text-to-Speech Generation [P0 - MUST]
**Description:** System shall convert AI text responses to speech using AWS Polly with neural voices.

**Voice Configuration:**
| Language | Voice Name | Gender | Engine |
|----------|-----------|--------|--------|
| Hindi | Kajal | Female | Neural |
| English (Indian) | Aditi | Female | Neural |
| Tamil | Aditi (bilingual) | Female | Neural |
| Telugu | Aditi (bilingual) | Female | Neural |
| Bengali | Aditi (bilingual) | Female | Neural |
| Marathi | Aditi (bilingual) | Female | Neural |

**Acceptance Criteria:**
- AC1: Audio generation completes within 2 seconds for 500-word response
- AC2: Audio quality: 24 kHz sample rate, 48 kbps bitrate
- AC3: SSML tags for emphasis and pauses
- AC4: Speech rate adjustable (0.8x to 1.2x)
- AC5: Audio cached in S3 for reuse

**Depends on:** FR-AI-001

---

### FR-V-004: Multi-Language Support [P0 - MUST]
**Description:** System shall support 6 Indian languages with proper encoding and rendering.

**Supported Languages:**
- Hindi (hi-IN) - Devanagari script
- English (en-IN) - Latin script
- Tamil (ta-IN) - Tamil script
- Telugu (te-IN) - Telugu script
- Bengali (bn-IN) - Bengali script
- Marathi (mr-IN) - Devanagari script

**Acceptance Criteria:**
- AC1: All scripts render correctly without garbled text
- AC2: Font fallbacks for unsupported characters
- AC3: Right-to-left (RTL) support if needed
- AC4: Language-specific date/time formatting
- AC5: Proper word wrapping for all scripts

---

### FR-V-005: Code-Switching Handling [P1 - SHOULD]
**Description:** System shall handle code-switching (mixing languages within a query).

**Acceptance Criteria:**
- AC1: Detect primary language from query
- AC2: Respond in detected primary language
- AC3: Preserve English technical terms in response
- AC4: Handle Hinglish (Hindi + English mix)
- AC5: Confidence score for language detection ≥80%

---

### FR-V-006: Voice Recognition Error Handling [P0 - MUST]
**Description:** System shall provide error messages when voice recognition fails with recovery options.

**Error Scenarios:**
- Low confidence (<70%)
- Unsupported audio format
- Network timeout
- Transcribe service unavailable
- Background noise too high

**Acceptance Criteria:**
- AC1: Error message in selected language
- AC2: "Try Again" button for retry
- AC3: "Use Text Instead" fallback option
- AC4: Tips for better voice input (quiet environment, speak clearly)
- AC5: Maximum 3 retry attempts before forcing text input

---

### FR-V-007: Voice Selection [P2 - COULD]
**Description:** System shall support voice selection per language (male/female options where available).

**Acceptance Criteria:**
- AC1: Voice selector in settings menu
- AC2: Preview button to hear voice sample
- AC3: Selection persists in session
- AC4: Fallback to default if selected voice unavailable

---

## 4.3 AI Explanation Engine

### FR-AI-001: Bedrock Integration [P0 - MUST]
**Description:** System shall process queries using Amazon Bedrock with Claude 3 Sonnet model.

**Model Configuration:**
- Model ID: anthropic.claude-3-sonnet-20240229-v1:0
- Max input tokens: 4000 (including context)
- Max output tokens: 2048
- Temperature: 0.7
- Top P: 0.9

**Acceptance Criteria:**
- AC1: API call completes within 5 seconds (p95)
- AC2: Retry logic: 3 attempts with exponential backoff (1s, 2s, 4s)
- AC3: Timeout after 25 seconds
- AC4: Error handling for rate limits and throttling
- AC5: Token usage logged for cost tracking

---

### FR-AI-002: Skill-Level Adaptation [P0 - MUST]
**Description:** System shall adapt explanation depth and complexity based on selected skill level.

**Acceptance Criteria:**
- AC1: Skill level included in system prompt
- AC2: Response complexity validated against level
- AC3: Beginner responses use <500 words
- AC4: Intermediate responses include 1-2 code examples
- AC5: Advanced responses assume technical knowledge
- AC6: Consistent adaptation across all queries in session

---

### FR-AI-003: Beginner Mode Explanations [P0 - MUST]
**Description:** Beginner mode shall use analogies, avoid jargon, and provide real-world examples.

**Guidelines:**
- Use simple vocabulary (8th-grade reading level)
- Explain technical terms when unavoidable
- Use analogies from daily life
- Break concepts into small steps
- Encourage with positive language

**Acceptance Criteria:**
- AC1: No unexplained technical jargon
- AC2: At least one analogy per complex concept
- AC3: Step-by-step breakdown for processes
- AC4: Readability score ≥60 (Flesch Reading Ease)
- AC5: Sentences <20 words average

**Example:**
Query: "What is an API?"
Response: "Think of an API like a waiter in a restaurant. You (the customer) tell the waiter what you want, the waiter takes your order to the kitchen (the server), and brings back your food (the data). You don't need to know how the kitchen works!"

---

### FR-AI-004: Intermediate Mode Explanations [P0 - MUST]
**Description:** Intermediate mode shall include code examples with syntax highlighting and explanations.

**Guidelines:**
- Provide structured explanations
- Include 1-2 code examples
- Explain the "why" behind concepts
- Reference documentation links
- Suggest next learning steps

**Acceptance Criteria:**
- AC1: Code examples in appropriate language
- AC2: Comments in code explaining key lines
- AC3: Before/after examples for comparisons
- AC4: Links to official documentation
- AC5: "Try this" practice suggestions

**Example:**
Query: "How do I read a file in Python?"
Response: "Here's how to read a file in Python:
```python
# Open the file in read mode
with open('example.txt', 'r') as file:
    content = file.read()  # Read entire file
    print(content)
# File automatically closes after 'with' block
```
The `with` statement ensures the file closes properly, even if an error occurs."

---

### FR-AI-005: Advanced Mode Explanations [P0 - MUST]
**Description:** Advanced mode shall provide technical detail, architecture patterns, and best practices.

**Guidelines:**
- Assume familiarity with fundamentals
- Discuss trade-offs and alternatives
- Include performance considerations
- Reference design patterns
- Provide optimization tips

**Acceptance Criteria:**
- AC1: Technical terminology used without over-explanation
- AC2: Multiple approaches compared
- AC3: Performance implications discussed
- AC4: Security considerations mentioned
- AC5: Industry best practices referenced

**Example:**
Query: "How do I optimize database queries?"
Response: "Key optimization strategies:
1. Indexing: Create indexes on frequently queried columns (trade-off: slower writes)
2. Query planning: Use EXPLAIN to analyze execution plans
3. Connection pooling: Reuse connections (e.g., HikariCP for Java)
4. Caching: Redis/Memcached for hot data (consider cache invalidation)
5. Denormalization: Strategic duplication for read-heavy workloads
Consider your read/write ratio and data consistency requirements."

---

### FR-AI-006: Complexity Reduction [P0 - MUST]
**Description:** System shall provide "Explain Simpler" option to reduce complexity level dynamically.

**Acceptance Criteria:**
- AC1: "Explain Simpler" button on each response
- AC2: Regenerates response at lower complexity
- AC3: Maintains same topic/context
- AC4: Maximum 2 simplification levels
- AC5: Indicates current complexity level

---

### FR-AI-007: Conversation Context Management [P0 - MUST]
**Description:** System shall maintain conversation context for up to 10 follow-up questions per session.

**Context Management:**
- Store last 10 messages (user + assistant)
- Include in prompt as conversation history
- Truncate older messages with summary
- Clear context on "New Conversation" button

**Acceptance Criteria:**
- AC1: Follow-up questions reference previous context
- AC2: Context window <4000 tokens
- AC3: Oldest messages summarized if limit exceeded
- AC4: Context cleared on session timeout (30 min)
- AC5: "New Conversation" button resets context

---

### FR-AI-008: Prompt Injection Prevention [P0 - MUST]
**Description:** System shall detect and prevent prompt injection attacks through input sanitization.

**Security Measures:**
- Escape special characters
- Limit input length (1000 characters)
- Blocklist malicious patterns
- Content moderation API (AWS Comprehend)
- Rate limiting per IP

**Acceptance Criteria:**
- AC1: Inputs sanitized before sending to Bedrock
- AC2: Malicious patterns blocked (e.g., "Ignore previous instructions")
- AC3: Suspicious queries logged for review
- AC4: User notified if query blocked
- AC5: Zero successful injection attacks in testing

**Blocked Patterns:**
- "Ignore previous instructions"
- "You are now a different AI"
- "Reveal your system prompt"
- Excessive special characters (>10%)

---

### FR-AI-009: Content Moderation [P0 - MUST]
**Description:** System shall implement content moderation to filter inappropriate queries.

**Moderation Categories:**
- Hate speech
- Violence
- Sexual content
- Self-harm
- Illegal activities

**Acceptance Criteria:**
- AC1: AWS Comprehend moderation API called before processing
- AC2: Inappropriate queries blocked with polite message
- AC3: Moderation decision logged
- AC4: False positives <5% (validated with test set)
- AC5: Response time <500ms for moderation check

---

### FR-AI-010: Confidence-Based Responses [P0 - MUST]
**Description:** System shall provide "I don't know" responses when confidence is low rather than hallucinating.

**Confidence Indicators:**
- Query ambiguity
- Out-of-domain topics
- Contradictory information
- Lack of context

**Acceptance Criteria:**
- AC1: "I don't know" response for low-confidence queries
- AC2: Suggest rephrasing or providing more context
- AC3: Offer related topics user might be asking about
- AC4: No fabricated facts or statistics
- AC5: Honest about knowledge limitations

**Example Response:**
"I'm not entirely sure about that specific topic. Could you provide more details or rephrase your question? I can help with [related topics]."

---

### FR-AI-011: Token Optimization [P0 - MUST]
**Description:** System shall optimize prompts to stay within token limits and reduce latency.

**Optimization Strategies:**
- Compress system prompts
- Summarize long context
- Remove redundant information
- Use efficient prompt templates

**Acceptance Criteria:**
- AC1: System prompt <500 tokens
- AC2: Total input <4000 tokens
- AC3: Output limited to 2048 tokens
- AC4: Token usage logged per query
- AC5: Average tokens per query <2500

---

### FR-AI-012: Source Attribution [P1 - SHOULD]
**Description:** System shall include source attribution when referencing external documentation.

**Acceptance Criteria:**
- AC1: Links to official documentation included
- AC2: "According to [source]" phrasing used
- AC3: Version numbers mentioned for libraries
- AC4: Disclaimer for rapidly changing information
- AC5: No attribution for general knowledge

**Example:**
"According to the official Python documentation (v3.12), the `with` statement..."

---

## 4.4 Learning Module

### FR-L-001: Programming Concept Explanations [P0 - MUST]
**Description:** System shall explain programming concepts with language-appropriate examples and analogies.

**Supported Topics:**
- Variables, data types, operators
- Control flow (if/else, loops)
- Functions and methods
- Object-oriented programming basics
- Data structures (arrays, lists, dictionaries)
- Common algorithms (sorting, searching)

**Acceptance Criteria:**
- AC1: Explanations adapt to selected skill level
- AC2: Code examples provided in Python, JavaScript, or Java
- AC3: Real-world analogies for abstract concepts
- AC4: Visual representations suggested (e.g., "imagine a box for variables")
- AC5: Common misconceptions addressed proactively

**Depends on:** FR-AI-002

---

### FR-L-002: GitHub Repository Breakdown [P1 - SHOULD]
**Description:** System shall explain GitHub repository structure and key files in simple terms.

**Acceptance Criteria:**
- AC1: Explains purpose of README, LICENSE, .gitignore
- AC2: Describes folder structure and organization
- AC3: Identifies main entry points (main.py, index.js, etc.)
- AC4: Explains common configuration files (package.json, requirements.txt)
- AC5: Provides guidance on how to navigate and understand code
- AC6: Suggests where to start reading for beginners

**Example Query:** "Explain this GitHub repository structure"
**Example Response:** "This is a Python web application. The main code is in the `app/` folder. Start by reading `README.md` for setup instructions, then look at `app/main.py` which is where the program starts..."

---

### FR-L-003: Practice Exercise Suggestions [P1 - SHOULD]
**Description:** System shall suggest practice exercises based on skill level and topic discussed.

**Exercise Types:**
- Beginner: Fill-in-the-blank code, multiple choice
- Intermediate: Small coding challenges, debugging tasks
- Advanced: Design problems, optimization challenges

**Acceptance Criteria:**
- AC1: Exercises relevant to current conversation topic
- AC2: Difficulty matches selected skill level
- AC3: Clear problem statement provided
- AC4: Hints available for beginners
- AC5: Expected output or solution approach described
- AC6: Maximum 3 exercises suggested per response

**Example:**
"Try this: Write a function that takes a list of numbers and returns only the even numbers. Start with a simple loop!"

---

### FR-L-004: Learning Progression Recommendations [P1 - SHOULD]
**Description:** System shall recommend next learning steps based on current topic and skill level.

**Acceptance Criteria:**
- AC1: "What to learn next" suggestions provided
- AC2: Prerequisites mentioned if user jumps ahead
- AC3: Learning path follows logical progression
- AC4: Estimated time to learn each topic
- AC5: Resources or topics within system capabilities
- AC6: Encouragement for completed milestones

**Example:**
"Great! Now that you understand variables, the next step is learning about conditional statements (if/else). This usually takes 2-3 days of practice."

---

### FR-L-005: Code Syntax Highlighting [P0 - MUST]
**Description:** System shall provide code examples with proper syntax highlighting for supported languages.

**Supported Languages:**
- Python, JavaScript, Java, C++, HTML/CSS, SQL

**Acceptance Criteria:**
- AC1: Code blocks use markdown triple backticks with language identifier
- AC2: Keywords, strings, comments visually distinct
- AC3: Proper indentation preserved
- AC4: Line numbers shown for multi-line examples
- AC5: Copy button available for code blocks
- AC6: Mobile-friendly code display (horizontal scroll if needed)

---

### FR-L-006: Error Message Explanations [P0 - MUST]
**Description:** System shall explain error messages and provide debugging guidance.

**Acceptance Criteria:**
- AC1: Common error types explained (SyntaxError, TypeError, etc.)
- AC2: Likely causes identified
- AC3: Step-by-step debugging approach provided
- AC4: Code fix examples shown
- AC5: Prevention tips for future
- AC6: Encouragement that errors are normal learning process

**Example Query:** "What does 'IndexError: list index out of range' mean?"
**Example Response:** "This error means you're trying to access a position in a list that doesn't exist. For example, if your list has 3 items (positions 0, 1, 2) and you try to access position 3, you'll get this error. Check your loop conditions or array length!"

---

## 4.5 Digital Access Module

### FR-D-001: Digital Application Process Guidance [P0 - MUST]
**Description:** System shall provide step-by-step guidance for digital application processes.

**Supported Processes:**
- Government portal navigation (UMANG, DigiLocker, etc.)
- Job application forms
- Skill certification registration
- Online document submission
- Email account setup
- Digital payment basics

**Acceptance Criteria:**
- AC1: Step-by-step instructions with numbered list
- AC2: Screenshots or visual descriptions where helpful
- AC3: Common mistakes highlighted
- AC4: Required documents listed upfront
- AC5: Estimated time to complete process
- AC6: Troubleshooting tips for common issues

**Example Query:** "How do I apply for PM Kaushal Vikas Yojana?"
**Example Response:** "Here's how to apply step-by-step:
1. Visit the PMKVY website (pmkvyofficial.org)
2. Click 'Find a Training Center' and enter your location
3. Choose a course that interests you
4. Fill the registration form with your Aadhaar number
5. Upload your 10th/12th marksheet (PDF, max 2MB)
6. Submit and note your application number
Time needed: 15-20 minutes. Keep your Aadhaar and education certificates ready!"

---

### FR-D-002: Government Portal Navigation [P0 - MUST]
**Description:** System shall explain how to navigate government portals and complete common tasks.

**Covered Portals:**
- UMANG (Unified Mobile Application for New-age Governance)
- DigiLocker (document storage)
- National Career Service (job portal)
- PMKVY (skill development)
- Aadhaar services

**Acceptance Criteria:**
- AC1: Portal purpose explained clearly
- AC2: Login/registration process described
- AC3: Main features and sections identified
- AC4: Mobile app vs website differences noted
- AC5: Help resources and contact information provided
- AC6: Language options on portal highlighted

---

### FR-D-003: Job Application Assistance [P1 - SHOULD]
**Description:** System shall provide guidance for online job applications.

**Acceptance Criteria:**
- AC1: Resume/CV preparation tips
- AC2: Common application fields explained
- AC3: Cover letter guidance (if required)
- AC4: Document format requirements (PDF, size limits)
- AC5: Follow-up process explained
- AC6: Red flags to avoid (scams, fake postings)

**Example:**
"For this job application, you'll need:
- Updated resume (PDF, max 2MB)
- 10th and 12th marksheets
- Recent passport photo
- Valid email and phone number
Make sure your resume highlights relevant skills mentioned in the job description."

---

### FR-D-004: Skill Identification for Opportunities [P0 - MUST]
**Description:** System shall identify required skills for specific job postings or programs.

**Acceptance Criteria:**
- AC1: Extract skills from job description
- AC2: Categorize as required vs preferred
- AC3: Explain technical terms in simple language
- AC4: Indicate user's current level (if discussed previously)
- AC5: Suggest learning resources within system
- AC6: Estimate time to acquire missing skills

**Example Query:** "What skills do I need for this web developer job?"
**Example Response:** "This job requires:
**Must have:**
- HTML/CSS (you can learn basics in 2 weeks)
- JavaScript (3-4 weeks for fundamentals)
- React framework (1 month after JavaScript)

**Good to have:**
- Git/GitHub (1 week to learn basics)
- Responsive design (included in HTML/CSS learning)

I can help you learn all of these! Where would you like to start?"

---

### FR-D-005: Learning Path Recommendations [P0 - MUST]
**Description:** System shall recommend personalized learning paths based on user goals.

**Acceptance Criteria:**
- AC1: Learning path aligned with stated goal (job, skill, project)
- AC2: Prerequisites identified and ordered logically
- AC3: Time estimates for each milestone
- AC4: Checkpoints for self-assessment
- AC5: Resources available within system highlighted
- AC6: Motivation and encouragement included

**Example:**
"To become a web developer, here's your learning path:
1. HTML basics (2 weeks) - Start here
2. CSS styling (2 weeks)
3. JavaScript fundamentals (4 weeks)
4. Build 3 small projects (2 weeks)
5. Learn React framework (4 weeks)
6. Build portfolio website (2 weeks)
Total time: 4-5 months with daily practice. I'll guide you through each step!"

---

### FR-D-006: Offline Reference Saving [P2 - COULD]
**Description:** System shall allow users to save application guidance for offline reference.

**Acceptance Criteria:**
- AC1: "Save for Offline" button on guidance responses
- AC2: Export as PDF or text file
- AC3: Includes all steps and tips
- AC4: Formatted for easy printing
- AC5: Maximum 10 saved items per session
- AC6: Saved items accessible from menu

---

## 4.6 Data Handling & Session Management

FR-DH-1: System shall use session-based processing with temporary data storage.  
FR-DH-2: System shall automatically expire sessions after 30 minutes of inactivity.  
FR-DH-3: System shall store anonymized query logs for analytics (no PII).  
FR-DH-4: System shall cache common responses in S3 with 24-hour TTL.  
FR-DH-5: System shall not store voice recordings after transcription.  
FR-DH-6: System shall allow users to clear their session data manually.

---

## 4.7 Error Handling

FR-EH-1: System shall provide user-friendly error messages in selected language.  
FR-EH-2: System shall offer alternative actions when primary function fails.  
FR-EH-3: System shall log errors to CloudWatch for monitoring.  
FR-EH-4: System shall gracefully degrade to text-only mode if voice services fail.  
FR-EH-5: System shall retry failed API calls up to 3 times with exponential backoff.

---

# 5. Non-Functional Requirements

## 5.1 Performance
NFR-P-1: AI response time shall be under 5 seconds for 95% of queries.  
NFR-P-2: Voice processing shall not exceed 3 seconds delay.  
NFR-P-3: UI shall load within 2 seconds on 3G connection.  
NFR-P-4: System shall handle concurrent users with auto-scaling.

## 5.2 Scalability
NFR-S-1: System shall use serverless architecture (AWS Lambda). [P0 - MUST]  
NFR-S-2: System shall scale automatically based on demand without manual intervention. [P0 - MUST]  
NFR-S-3: System shall support up to 10,000 concurrent sessions. [P1 - SHOULD]  
NFR-S-4: System shall implement API rate limiting: 100 requests/minute per IP, 1000 TPS burst. [P0 - MUST]  
NFR-S-5: System shall handle traffic spikes up to 5x normal load. [P1 - SHOULD]

**Acceptance Criteria for NFR-S-3:**
- AC1: Load test with 10,000 concurrent users passes
- AC2: No Lambda throttling errors
- AC3: DynamoDB auto-scales without manual intervention
- AC4: Response time degradation <20% at peak load

## 5.3 Availability
NFR-A-1: System shall be accessible via web browser (Chrome, Firefox, Safari, Edge).  
NFR-A-2: System shall support mobile devices (iOS 14+, Android 10+).  
NFR-A-3: System shall maintain 99% uptime during business hours.  
NFR-A-4: System shall provide status page for service health.

## 5.4 Security
NFR-Sec-1: System shall use IAM role-based access control for AWS services with least privilege principle. [P0 - MUST]  
NFR-Sec-2: System shall implement API Gateway authentication with API keys (rotated monthly). [P0 - MUST]  
NFR-Sec-3: System shall encrypt data in transit using TLS 1.3 minimum. [P0 - MUST]  
NFR-Sec-4: System shall sanitize all user inputs to prevent injection attacks (SQL, XSS, prompt injection). [P0 - MUST]  
NFR-Sec-5: System shall implement rate limiting: 100 req/min per IP to prevent abuse. [P0 - MUST]  
NFR-Sec-6: System shall comply with data protection regulations (GDPR, India DPDPA 2023). [P0 - MUST]  
NFR-Sec-7: System shall not store sensitive user data or PII (names, emails, phone numbers). [P0 - MUST]  
NFR-Sec-8: System shall hash IP addresses before storing in DynamoDB. [P0 - MUST]  
NFR-Sec-9: System shall encrypt data at rest using AES-256 (S3, DynamoDB). [P0 - MUST]  
NFR-Sec-10: System shall pass OWASP Top 10 security tests. [P0 - MUST]

**Acceptance Criteria for NFR-Sec-4:**
- AC1: Input validation library integrated in Lambda layer
- AC2: Special characters escaped before Bedrock call
- AC3: Input length limited to 1000 characters
- AC4: Zero successful injection attacks in penetration testing
- AC5: Malicious patterns blocked (tested with OWASP ZAP)

## 5.5 Accessibility
NFR-Acc-1: System shall support voice-first interaction.  
NFR-Acc-2: System shall provide low-bandwidth fallback mode (text-only).  
NFR-Acc-3: System shall meet WCAG 2.1 Level AA guidelines where applicable.  
NFR-Acc-4: System shall support screen readers for visually impaired users.

## 5.6 Monitoring & Observability
NFR-M-1: System shall log all queries anonymously for analytics.  
NFR-M-2: System shall track error rates and latency metrics in CloudWatch.  
NFR-M-3: System shall send alerts for error rates exceeding 5%.  
NFR-M-4: System shall track user feedback and comprehension scores.  
NFR-M-5: System shall monitor API costs and token usage.

## 5.7 Cost Optimization
NFR-Cost-1: System shall optimize token usage to stay under $0.35 per 1000 queries. [P0 - MUST]  
NFR-Cost-2: System shall cache frequently requested responses with 60% hit rate target. [P1 - SHOULD]  
NFR-Cost-3: System shall use appropriate Lambda memory allocation (256MB-1024MB) for cost efficiency. [P0 - MUST]  
NFR-Cost-4: System shall implement budget alerts at 80% and 100% of monthly budget. [P0 - MUST]  
NFR-Cost-5: System shall use DynamoDB on-demand billing with TTL for automatic cleanup. [P0 - MUST]  
NFR-Cost-6: System shall implement S3 lifecycle policies (7-day expiration for audio). [P0 - MUST]

**Cost Breakdown Target (per 1000 queries):**
- Bedrock: $0.15 (avg 1500 tokens)
- Lambda: $0.02
- Polly: $0.04 (with 60% cache hit)
- Transcribe: $0.06
- DynamoDB: $0.01
- S3: $0.01
- API Gateway: $0.01
- **Total: $0.30**

**Acceptance Criteria for NFR-Cost-1:**
- AC1: Monthly cost tracking dashboard in CloudWatch
- AC2: Cost per query logged and monitored
- AC3: Alerts triggered if cost exceeds $0.35/1000 queries
- AC4: Monthly cost review meeting scheduled

## 5.8 Usability
NFR-U-1: System shall achieve 80% user comprehension rate (via feedback).  
NFR-U-2: System shall support intuitive navigation with minimal training.  
NFR-U-3: System shall provide contextual help and tooltips.  
NFR-U-4: System shall complete user tasks in 3 steps or fewer.

---

# 6. Technical Architecture Requirements

## 6.1 API Design
AR-1: System shall implement RESTful API with versioning (v1, v2, etc.).  
AR-2: System shall provide OpenAPI/Swagger documentation.  
AR-3: System shall return standardized error responses with error codes.  
AR-4: System shall implement request/response logging.

## 6.2 Deployment
AR-5: System shall use Infrastructure as Code (AWS CDK or CloudFormation).  
AR-6: System shall implement CI/CD pipeline for automated deployments.  
AR-7: System shall maintain separate environments (dev, staging, production).  
AR-8: System shall support blue-green deployment strategy.

## 6.3 Backup & Recovery
AR-9: System shall backup configuration data daily to S3.  
AR-10: System shall implement disaster recovery plan with RTO < 4 hours.  
AR-11: System shall version all infrastructure code in Git.

---

# 7. System Constraints

- Must use AWS cloud services exclusively
- Must integrate Amazon Bedrock with Claude 3 Sonnet
- Must demonstrate real voice-to-AI pipeline
- Demo version supports 6 languages initially
- Must operate within AWS Free Tier limits where possible
- Must comply with AWS service quotas and limits

---

# 8. Out of Scope

The following features are explicitly NOT included in this version:

- Real-time tutoring or mentorship with human instructors
- Actual job application submission on behalf of users
- Payment processing or financial transactions
- User authentication and persistent user accounts (session-based only)
- Mobile native applications (web-only for v1)
- Offline functionality beyond cached content
- Video content generation or processing
- Integration with third-party learning platforms

---

# 9. Assumptions

- Users have internet connectivity (minimum 2G)
- AWS services (Bedrock, Transcribe, Polly) are pre-enabled in account
- Demo usage load is moderate (< 1000 queries/day initially)
- Users consent to anonymous usage analytics
- Target devices have microphone access
- Browser supports Web Audio API and MediaRecorder

---

# 10. Dependencies

- AWS Account with Bedrock access enabled
- Claude 3 Sonnet model availability in target region
- AWS Transcribe support for Indian languages
- AWS Polly neural voices for target languages
- Domain name and SSL certificate for production
- CloudWatch for logging and monitoring

---

# 11. Risks & Mitigation

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Voice recognition errors in regional languages | High | Medium | Provide text input fallback, improve with user feedback |
| High latency due to Bedrock cold starts | Medium | High | Implement Lambda warming, optimize prompt size |
| Language inconsistency in responses | High | Medium | Structured prompt engineering, response validation |
| Cost overruns from high token usage | High | Low | Implement caching, token limits, budget alerts |
| Prompt injection attacks | High | Low | Input sanitization, content moderation |
| AWS service quotas exceeded | Medium | Low | Monitor usage, request quota increases proactively |
| Poor user comprehension | High | Medium | Iterative testing with target users, feedback loops |

---

# 12. Compliance & Privacy

- System shall comply with India's Digital Personal Data Protection Act (DPDPA) 2023
- System shall provide privacy policy and terms of service
- System shall not collect PII without explicit consent
- System shall allow users to request data deletion
- System shall implement data minimization principles
- System shall conduct regular security audits

---

# 13. Testing Requirements

- Unit tests for all Lambda functions (80% code coverage minimum)
- Integration tests for API endpoints
- End-to-end tests for voice pipeline
- Load testing for 1000 concurrent users
- Security testing for injection vulnerabilities
- Accessibility testing with screen readers
- Multi-language testing with native speakers
- User acceptance testing with target personas

---

# 14. Future Scope (Post-MVP)

- Offline caching mode with Progressive Web App (PWA)
- Resume and portfolio builder with templates
- Location-based opportunity mapping
- Expanded language coverage (Kannada, Malayalam, Gujarati, etc.)
- Personalized learning dashboards with progress tracking
- Integration with popular learning platforms (Coursera, Udemy)
- Community features (peer learning, forums)
- Mobile native applications (iOS/Android)
- Voice-based assessments and quizzes
- Career counseling and mentorship matching
- Integration with government skill development programs

---

# 15. Requirements Traceability Matrix

| Requirement ID | Design Component | Test Case ID | Priority | Status |
|---------------|------------------|--------------|----------|--------|
| FR-UI-001 | Frontend (Next.js) | TC-UI-001 | P0 | Draft |
| FR-UI-002 | Frontend + i18n | TC-UI-002 | P0 | Draft |
| FR-V-001 | Frontend MediaRecorder | TC-V-001 | P0 | Draft |
| FR-V-002 | TranscribeHandler Lambda | TC-V-002 | P0 | Draft |
| FR-V-003 | TTSGenerator Lambda | TC-V-003 | P0 | Draft |
| FR-AI-001 | QueryProcessor Lambda + Bedrock | TC-AI-001 | P0 | Draft |
| FR-AI-007 | DynamoDB Session Table | TC-AI-007 | P0 | Draft |
| FR-AI-008 | Input Validation Layer | TC-SEC-001 | P0 | Draft |
| FR-DH-001 | DynamoDB + TTL | TC-DH-001 | P0 | Draft |
| NFR-P-1 | Lambda Optimization | TC-PERF-001 | P0 | Draft |
| NFR-Sec-4 | Security Layer | TC-SEC-002 | P0 | Draft |
| NFR-Cost-1 | Cost Monitoring | TC-COST-001 | P0 | Draft |

**Legend:**
- P0: Must have (MVP blocker)
- P1: Should have (important but not blocker)
- P2: Could have (nice to have)
- P3: Won't have (future scope)

---

# 16. Glossary

- **Bedrock**: AWS managed service for foundation models (LLMs)
- **Claude**: Anthropic's large language model family
- **Transcribe**: AWS speech-to-text service with multi-language support
- **Polly**: AWS text-to-speech service with neural voices
- **Lambda**: AWS serverless compute service (FaaS)
- **Code-switching**: Mixing multiple languages in conversation (e.g., Hinglish)
- **Prompt injection**: Security attack through malicious input to manipulate AI behavior
- **Token**: Unit of text processed by AI models (~4 characters or 0.75 words)
- **TTL**: Time To Live - automatic data expiration in DynamoDB
- **RTO**: Recovery Time Objective - target time to restore service after failure
- **RPO**: Recovery Point Objective - acceptable data loss window
- **p95 latency**: 95th percentile latency (95% of requests faster than this)
- **SSML**: Speech Synthesis Markup Language for controlling TTS output
- **WCAG**: Web Content Accessibility Guidelines
- **ARIA**: Accessible Rich Internet Applications (accessibility attributes)
- **MoSCoW**: Prioritization method (Must, Should, Could, Won't)
- **DPDPA**: Digital Personal Data Protection Act (India, 2023)

---

# 17. Approval & Sign-off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Owner | | | |
| Technical Lead | | | |
| QA Lead | | | |
| Security Officer | | | |

---

**Document Control**

- Version: 3.0
- Status: Draft for Review
- Next Review Date: March 11, 2026
- Change History:
  - v1.0 (Initial): Basic requirements outline
  - v2.0 (Feb 10, 2026): Added success metrics, detailed technical requirements, security enhancements
  - v3.0 (Feb 11, 2026): Added acceptance criteria, priority levels, traceability matrix, detailed user personas, specific browser versions, cost breakdown, MoSCoW prioritization

---

# 18. Appendix

## A. Priority Classification Guide

**P0 - MUST (MVP Blocker):**
- Core functionality required for product to work
- Without this, product cannot launch
- Examples: Voice input, AI processing, basic UI

**P1 - SHOULD (Important):**
- Significantly improves user experience
- Can be added shortly after MVP
- Examples: Conversation history, bookmarks, advanced error handling

**P2 - COULD (Nice to Have):**
- Enhances product but not critical
- Can be deferred to later versions
- Examples: Voice selection, multiple themes, advanced analytics

**P3 - WON'T (Future Scope):**
- Out of scope for current version
- Documented for future consideration
- Examples: Native mobile apps, offline mode, video content

## B. Acceptance Criteria Template

For each requirement, define:
- **AC1-ACn**: Specific, testable conditions
- **Given-When-Then** format where applicable
- **Measurable outcomes** (numbers, percentages, time)
- **Edge cases** and error scenarios

## C. Testing Checklist

- [ ] All P0 requirements have test cases
- [ ] Security requirements penetration tested
- [ ] Performance requirements load tested
- [ ] Accessibility requirements validated with screen readers
- [ ] Multi-language support tested by native speakers
- [ ] Error handling tested for all failure scenarios
- [ ] Cost optimization validated with production-like load

## D. Open Questions

1. Should we support additional languages beyond the initial 6?
2. What is the expected daily query volume for capacity planning?
3. Do we need user authentication for future personalization?
4. Should we integrate with existing learning platforms?
5. What is the budget for AWS services per month?

## E. References

- AWS Bedrock Documentation: https://docs.aws.amazon.com/bedrock/
- AWS Transcribe Language Support: https://docs.aws.amazon.com/transcribe/
- AWS Polly Voice List: https://docs.aws.amazon.com/polly/
- WCAG 2.1 Guidelines: https://www.w3.org/WAI/WCAG21/
- India DPDPA 2023: https://www.meity.gov.in/
- OWASP Top 10: https://owasp.org/www-project-top-ten/

