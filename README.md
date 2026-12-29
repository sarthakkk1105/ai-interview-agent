# InterviewIQ.AI

### AI-Powered Resume Analysis, Voice-Based Mock Interviews and Performance Analytics

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](client/package.json)
[![Node.js](https://img.shields.io/badge/Node.js-22.13%2B-339933?logo=nodedotjs&logoColor=white)](server/package.json)
[![Express](https://img.shields.io/badge/Express-REST%20API-000000?logo=express)](server/index.js)
[![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white)](server/models)
[![AI](https://img.shields.io/badge/OpenRouter-GPT--4o%20mini-6366F1)](server/services/openrouter.services.js)
[![Firebase](https://img.shields.io/badge/Firebase-Google%20Sign--In-FFCA28?logo=firebase&logoColor=black)](client/src/utils/firebase.js)
[![Razorpay](https://img.shields.io/badge/Razorpay-Payment%20Integration-0F172A?logo=razorpay)](server/controller/payment.controller.js)

**InterviewIQ.AI is a full-stack MERN application that helps job seekers prepare for interviews through personalized, AI-generated questions, voice-based mock interviews, and structured performance feedback.**

The platform extracts relevant information from a candidate's PDF resume, generates interview questions based on their profile and chosen interview mode, conducts a timed interview using browser speech APIs, and evaluates the submitted answers using an LLM. Candidates can review their question-by-question scores, view past sessions, download PDF performance reports, and purchase additional practice credits.

[Quick Start](#quick-start) · [Architecture](#system-architecture) · [AI Workflow](#ai-interview-workflow) · [API Reference](#api-reference) · [Credit System](#credit-and-payment-system)

## Problem Statement

Traditional interview preparation is often generic: candidates practice the same questions regardless of their skills, projects, experience, or target role. They may also have limited access to realistic interview simulations and personalized feedback.

InterviewIQ.AI addresses this by combining resume analysis, conversational practice, timed evaluation, and performance analytics in one web application. Its goal is to make interview preparation more relevant, repeatable, and accessible.

## Key Features

| Feature | Description |
| --- | --- |
| **AI resume analysis** | Upload a text-based PDF resume and infer the candidate's role, experience, skills, and projects. |
| **Personalized mock interviews** | Generate role-specific questions based on candidate profile, resume context, and HR or Technical interview mode. |
| **Voice-based interviewer** | Read questions and feedback aloud through browser speech synthesis, with bundled interviewer animations and subtitles. |
| **Voice and typed answers** | Capture speech-to-text transcripts in supported browsers or enter answers manually. |
| **Timed interview sessions** | Progressive question difficulty, visible countdowns, and automatic submission when time expires. |
| **AI answer evaluation** | Generate feedback and scores for confidence, communication, and correctness from the submitted text. |
| **Performance analytics** | Display overall scores, category breakdowns, and question-level performance using interactive charts. |
| **PDF reports** | Export a downloadable interview performance report using jsPDF and jsPDF AutoTable. |
| **Interview history** | Persist interview sessions and answers in MongoDB and retrieve past sessions and reports. |
| **Credit-based access** | Assign initial practice credits, deduct credits when creating interviews, and support paid credit packs. |
| **Google sign-in** | Use Firebase Authentication for the browser sign-in flow and JWT cookies for backend sessions. |
| **Progress restoration** | Preserve interview state and current answer progress in browser localStorage across page refreshes. |

## System Architecture

The application uses a component-based React frontend, an Express REST API, MongoDB persistence, and dedicated service adapters for external AI and payment providers.

```mermaid
flowchart TD
    subgraph Frontend["Presentation layer - React / Vite"]
        UI["Interview setup, session and reports"]
        Redux["Redux Toolkit user state"]
        Voice["Web Speech API / timer"]
        Charts["Recharts / PDF export"]
        Store["localStorage progress"]
        Login["Google sign-in"]
        Pay["Pricing / Razorpay checkout"]
        UI --> Redux
        UI --> Voice
        UI --> Charts
        UI --> Store
    end

    subgraph Backend["Application layer - Node.js / Express"]
        API["REST API"]
        Auth["Auth controller + JWT middleware"]
        Resume["Multer / PDF.js resume parser"]
        Interview["Interview controller"]
        Payment["Payment controller"]
        AI["OpenRouter service"]
        DB["Mongoose models"]
        API --> Auth
        API --> Resume
        API --> Interview
        API --> Payment
        Resume --> AI
        Interview --> AI
        Auth --> DB
        Interview --> DB
        Payment --> DB
    end

    DB --> Mongo[("MongoDB")]
    UI <-->|"Axios / JSON / multipart"| API
    Login <-->|"Google sign-in"| Firebase["Firebase Authentication"]
    Login -->|"Profile / session request"| API
    AI <-->|"Chat completions"| LLM["OpenRouter - GPT-4o mini"]
    Pay <-->|"Hosted checkout"| RZP["Razorpay"]
    Pay <-->|"Order / verification requests"| API
    Payment <-->|"Server-side order creation"| RZP
```

> **Mobile / tablet:** [Open System Architecture in the interactive diagram viewer](https://mermaid.live/edit#base64:eyJjb2RlIjoiZmxvd2NoYXJ0IFREXG4gICAgc3ViZ3JhcGggRnJvbnRlbmRbXCJQcmVzZW50YXRpb24gbGF5ZXIgLSBSZWFjdCAvIFZpdGVcIl1cbiAgICAgICAgVUlbXCJJbnRlcnZpZXcgc2V0dXAsIHNlc3Npb24gYW5kIHJlcG9ydHNcIl1cbiAgICAgICAgUmVkdXhbXCJSZWR1eCBUb29sa2l0IHVzZXIgc3RhdGVcIl1cbiAgICAgICAgVm9pY2VbXCJXZWIgU3BlZWNoIEFQSSAvIHRpbWVyXCJdXG4gICAgICAgIENoYXJ0c1tcIlJlY2hhcnRzIC8gUERGIGV4cG9ydFwiXVxuICAgICAgICBTdG9yZVtcImxvY2FsU3RvcmFnZSBwcm9ncmVzc1wiXVxuICAgICAgICBMb2dpbltcIkdvb2dsZSBzaWduLWluXCJdXG4gICAgICAgIFBheVtcIlByaWNpbmcgLyBSYXpvcnBheSBjaGVja291dFwiXVxuICAgICAgICBVSSAtLT4gUmVkdXhcbiAgICAgICAgVUkgLS0-IFZvaWNlXG4gICAgICAgIFVJIC0tPiBDaGFydHNcbiAgICAgICAgVUkgLS0-IFN0b3JlXG4gICAgZW5kXG5cbiAgICBzdWJncmFwaCBCYWNrZW5kW1wiQXBwbGljYXRpb24gbGF5ZXIgLSBOb2RlLmpzIC8gRXhwcmVzc1wiXVxuICAgICAgICBBUElbXCJSRVNUIEFQSVwiXVxuICAgICAgICBBdXRoW1wiQXV0aCBjb250cm9sbGVyICsgSldUIG1pZGRsZXdhcmVcIl1cbiAgICAgICAgUmVzdW1lW1wiTXVsdGVyIC8gUERGLmpzIHJlc3VtZSBwYXJzZXJcIl1cbiAgICAgICAgSW50ZXJ2aWV3W1wiSW50ZXJ2aWV3IGNvbnRyb2xsZXJcIl1cbiAgICAgICAgUGF5bWVudFtcIlBheW1lbnQgY29udHJvbGxlclwiXVxuICAgICAgICBBSVtcIk9wZW5Sb3V0ZXIgc2VydmljZVwiXVxuICAgICAgICBEQltcIk1vbmdvb3NlIG1vZGVsc1wiXVxuICAgICAgICBBUEkgLS0-IEF1dGhcbiAgICAgICAgQVBJIC0tPiBSZXN1bWVcbiAgICAgICAgQVBJIC0tPiBJbnRlcnZpZXdcbiAgICAgICAgQVBJIC0tPiBQYXltZW50XG4gICAgICAgIFJlc3VtZSAtLT4gQUlcbiAgICAgICAgSW50ZXJ2aWV3IC0tPiBBSVxuICAgICAgICBBdXRoIC0tPiBEQlxuICAgICAgICBJbnRlcnZpZXcgLS0-IERCXG4gICAgICAgIFBheW1lbnQgLS0-IERCXG4gICAgZW5kXG5cbiAgICBEQiAtLT4gTW9uZ29bKFwiTW9uZ29EQlwiKV1cbiAgICBVSSA8LS0-fFwiQXhpb3MgLyBKU09OIC8gbXVsdGlwYXJ0XCJ8IEFQSVxuICAgIExvZ2luIDwtLT58XCJHb29nbGUgc2lnbi1pblwifCBGaXJlYmFzZVtcIkZpcmViYXNlIEF1dGhlbnRpY2F0aW9uXCJdXG4gICAgTG9naW4gLS0-fFwiUHJvZmlsZSAvIHNlc3Npb24gcmVxdWVzdFwifCBBUElcbiAgICBBSSA8LS0-fFwiQ2hhdCBjb21wbGV0aW9uc1wifCBMTE1bXCJPcGVuUm91dGVyIC0gR1BULTRvIG1pbmlcIl1cbiAgICBQYXkgPC0tPnxcIkhvc3RlZCBjaGVja291dFwifCBSWlBbXCJSYXpvcnBheVwiXVxuICAgIFBheSA8LS0-fFwiT3JkZXIgLyB2ZXJpZmljYXRpb24gcmVxdWVzdHNcInwgQVBJXG4gICAgUGF5bWVudCA8LS0-fFwiU2VydmVyLXNpZGUgb3JkZXIgY3JlYXRpb25cInwgUlpQIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifSwiYXV0b1N5bmMiOnRydWUsInVwZGF0ZURpYWdyYW0iOnRydWV9). Use the viewer’s zoom and pan controls to inspect the original diagram.

### Architectural responsibilities

| Layer | Responsibility |
| --- | --- |
| Presentation | Candidate workflow, resume upload, voice and text input, timers, reports, history, and pricing. |
| State management | Redux holds user data; React state controls the interview; localStorage retains session progress. |
| API and business logic | Express routes and controllers manage authentication, interview generation, answer evaluation, session summaries, and payments. |
| AI service | Centralized OpenRouter wrapper sends prompts and retrieves GPT-4o mini responses. |
| Data storage | Mongoose schemas persist users, interview sessions, embedded questions and scores, and payment records. |
| Reporting | Client-side chart rendering and PDF export consume aggregated interview results returned by the API. |

## AI Interview Workflow

```mermaid
flowchart TD
    A["Sign in"] --> B["Enter role / experience / interview mode"]
    B --> C{"Resume provided?"}
    C -->|Yes| D["Upload PDF - max 5 MB"]
    D --> E["Extract page text with PDF.js"]
    E --> F["OpenRouter: infer role, skills and projects"]
    F --> G["Review and start interview"]
    C -->|No| G
    G --> H["Check available credits"]
    H --> I["Generate up to 5 tailored questions"]
    I --> J["Deduct 50 credits and save session"]
    J --> K["Speak question / start timer"]
    K --> L["Speech transcript or typed answer"]
    L --> M["Evaluate answer using LLM"]
    M --> N["Save scores and feedback"]
    N --> O{"More questions?"}
    O -->|Yes| K
    O -->|No| P["Aggregate final scores"]
    P --> Q["Display analytics / PDF report"]
    Q --> R["Review session in history"]
```

> **Mobile / tablet:** [Open AI Interview Workflow in the interactive diagram viewer](https://mermaid.live/edit#base64:eyJjb2RlIjoiZmxvd2NoYXJ0IFREXG4gICAgQVtcIlNpZ24gaW5cIl0gLS0-IEJbXCJFbnRlciByb2xlIC8gZXhwZXJpZW5jZSAvIGludGVydmlldyBtb2RlXCJdXG4gICAgQiAtLT4gQ3tcIlJlc3VtZSBwcm92aWRlZD9cIn1cbiAgICBDIC0tPnxZZXN8IERbXCJVcGxvYWQgUERGIC0gbWF4IDUgTUJcIl1cbiAgICBEIC0tPiBFW1wiRXh0cmFjdCBwYWdlIHRleHQgd2l0aCBQREYuanNcIl1cbiAgICBFIC0tPiBGW1wiT3BlblJvdXRlcjogaW5mZXIgcm9sZSwgc2tpbGxzIGFuZCBwcm9qZWN0c1wiXVxuICAgIEYgLS0-IEdbXCJSZXZpZXcgYW5kIHN0YXJ0IGludGVydmlld1wiXVxuICAgIEMgLS0-fE5vfCBHXG4gICAgRyAtLT4gSFtcIkNoZWNrIGF2YWlsYWJsZSBjcmVkaXRzXCJdXG4gICAgSCAtLT4gSVtcIkdlbmVyYXRlIHVwIHRvIDUgdGFpbG9yZWQgcXVlc3Rpb25zXCJdXG4gICAgSSAtLT4gSltcIkRlZHVjdCA1MCBjcmVkaXRzIGFuZCBzYXZlIHNlc3Npb25cIl1cbiAgICBKIC0tPiBLW1wiU3BlYWsgcXVlc3Rpb24gLyBzdGFydCB0aW1lclwiXVxuICAgIEsgLS0-IExbXCJTcGVlY2ggdHJhbnNjcmlwdCBvciB0eXBlZCBhbnN3ZXJcIl1cbiAgICBMIC0tPiBNW1wiRXZhbHVhdGUgYW5zd2VyIHVzaW5nIExMTVwiXVxuICAgIE0gLS0-IE5bXCJTYXZlIHNjb3JlcyBhbmQgZmVlZGJhY2tcIl1cbiAgICBOIC0tPiBPe1wiTW9yZSBxdWVzdGlvbnM_XCJ9XG4gICAgTyAtLT58WWVzfCBLXG4gICAgTyAtLT58Tm98IFBbXCJBZ2dyZWdhdGUgZmluYWwgc2NvcmVzXCJdXG4gICAgUCAtLT4gUVtcIkRpc3BsYXkgYW5hbHl0aWNzIC8gUERGIHJlcG9ydFwiXVxuICAgIFEgLS0-IFJbXCJSZXZpZXcgc2Vzc2lvbiBpbiBoaXN0b3J5XCJdIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifSwiYXV0b1N5bmMiOnRydWUsInVwZGF0ZURpYWdyYW0iOnRydWV9). Use the viewer’s zoom and pan controls to inspect the original diagram.

### 1. Resume ingestion and profile extraction

The candidate can upload a PDF resume using a multipart request. Multer stores the incoming file temporarily in `server/public/` and limits uploads to 5 MB. The backend reads each page using `pdfjs-dist`, extracts text, combines the content, and normalizes whitespace.

The extracted text is sent to the model with a prompt requesting structured JSON:

| Field | Purpose |
| --- | --- |
| `role` | Most suitable software-engineering role inferred from the resume |
| `experience` | Candidate's experience level, with Fresher used when no company experience is identified |
| `projects` | Extracted project information |
| `skills` | Relevant technical skills |

The controller removes common Markdown code fences before parsing the JSON. The temporary PDF is deleted after processing or handled errors. Its extracted text can be retained as part of the interview session.

A resume is optional: a candidate may manually supply a role and experience instead.

### 2. Context-aware question generation

The server combines the selected role, experience, interview mode, resume text, projects, and skills into an LLM prompt. It requests five conversational questions in increasing difficulty and converts the response into a maximum of five nonempty lines, assigning time limits before storing the session.

| Question | Difficulty | Time limit |
| --- | --- | ---: |
| Q1 | Easy | 60 seconds |
| Q2 | Easy | 60 seconds |
| Q3 | Medium | 90 seconds |
| Q4 | Medium | 90 seconds |
| Q5 | Hard | 120 seconds |

The prompt requests exactly five questions, but the current parser also accepts fewer nonempty results. Questions are generated at session creation; this version does not generate follow-up questions dynamically from previous answers.

### 3. Voice-based interview experience

- `speechSynthesis` and `SpeechSynthesisUtterance` read the introduction, questions, and feedback.
- `webkitSpeechRecognition` converts candidate speech into text when supported by the browser.
- A text area allows manual answering or editing the transcript.
- Microphone recognition is paused while the interviewer speaks, and a timer controls the answer period.
- The current question, transcript, countdown, and feedback are saved to localStorage.
- At zero time, the client attempts automatic submission. Exit controls stop speech playback and recognition and clear local interview progress.

The interviewer videos are bundled visual assets synchronized with speech playback. No custom speech-recognition, facial-analysis, or voice-generation model is trained by this project.

### 4. AI answer evaluation

The backend sends the question and candidate's answer to GPT-4o mini using a structured evaluation prompt. The requested criteria are:

| Metric | Scale | Meaning |
| --- | --- | --- |
| Confidence | 0–10 | Clarity and apparent confidence inferred from the answer text |
| Communication | 0–10 | Organization, readability, and clarity |
| Correctness | 0–10 | Accuracy, completeness, and relevance to the question |

The prompt requests a rounded mean of those three scores and 10–15 words of feedback. The returned values are parsed and persisted in the interview document. Empty answers or answers reported beyond the time limit receive a score of zero without LLM evaluation.

When the interview is finished, the backend calculates the arithmetic mean of the stored question scores and each category score, marks the session as completed, and returns a report.

```text
Question score (requested from LLM) = round((confidence + communication + correctness) / 3)
Final interview score = sum of stored question scores / number of questions
```

> Evaluation is AI-generated coaching feedback, not a validated hiring assessment. Confidence is inferred from text, not measured from a candidate's actual vocal tone or body language.

## Interview Session Sequence

```mermaid
sequenceDiagram
    participant C as React client
    participant S as Express API
    participant L as OpenRouter / LLM
    participant M as MongoDB

    opt Resume upload
        C->>S: POST /api/interview/resume
        S->>S: Extract and normalize PDF text
        S->>L: Resume-analysis prompt
        L-->>S: Structured candidate profile
        S-->>C: Role, experience, projects, skills, text
    end

    C->>S: POST /api/interview/generate-questions
    S->>M: Check credit balance
    S->>L: Candidate context and question prompt
    L-->>S: Interview questions
    S->>M: Deduct credits and create interview
    S-->>C: Interview ID, questions and credits left

    loop Each question
        C->>C: Speak question, collect answer and track timer
        C->>S: POST /api/interview/submit-answer
        S->>L: Evaluate question and answer
        L-->>S: Scores and feedback
        S->>M: Save answer and evaluation
        S-->>C: Feedback
    end

    C->>S: POST /api/interview/finish
    S->>M: Store overall score and completed status
    S-->>C: Aggregated report
    C->>C: Display charts and export PDF
```

> **Mobile / tablet:** [Open Interview Session Sequence in the interactive diagram viewer](https://mermaid.live/edit#base64:eyJjb2RlIjoic2VxdWVuY2VEaWFncmFtXG4gICAgcGFydGljaXBhbnQgQyBhcyBSZWFjdCBjbGllbnRcbiAgICBwYXJ0aWNpcGFudCBTIGFzIEV4cHJlc3MgQVBJXG4gICAgcGFydGljaXBhbnQgTCBhcyBPcGVuUm91dGVyIC8gTExNXG4gICAgcGFydGljaXBhbnQgTSBhcyBNb25nb0RCXG5cbiAgICBvcHQgUmVzdW1lIHVwbG9hZFxuICAgICAgICBDLT4-UzogUE9TVCAvYXBpL2ludGVydmlldy9yZXN1bWVcbiAgICAgICAgUy0-PlM6IEV4dHJhY3QgYW5kIG5vcm1hbGl6ZSBQREYgdGV4dFxuICAgICAgICBTLT4-TDogUmVzdW1lLWFuYWx5c2lzIHByb21wdFxuICAgICAgICBMLS0-PlM6IFN0cnVjdHVyZWQgY2FuZGlkYXRlIHByb2ZpbGVcbiAgICAgICAgUy0tPj5DOiBSb2xlLCBleHBlcmllbmNlLCBwcm9qZWN0cywgc2tpbGxzLCB0ZXh0XG4gICAgZW5kXG5cbiAgICBDLT4-UzogUE9TVCAvYXBpL2ludGVydmlldy9nZW5lcmF0ZS1xdWVzdGlvbnNcbiAgICBTLT4-TTogQ2hlY2sgY3JlZGl0IGJhbGFuY2VcbiAgICBTLT4-TDogQ2FuZGlkYXRlIGNvbnRleHQgYW5kIHF1ZXN0aW9uIHByb21wdFxuICAgIEwtLT4-UzogSW50ZXJ2aWV3IHF1ZXN0aW9uc1xuICAgIFMtPj5NOiBEZWR1Y3QgY3JlZGl0cyBhbmQgY3JlYXRlIGludGVydmlld1xuICAgIFMtLT4-QzogSW50ZXJ2aWV3IElELCBxdWVzdGlvbnMgYW5kIGNyZWRpdHMgbGVmdFxuXG4gICAgbG9vcCBFYWNoIHF1ZXN0aW9uXG4gICAgICAgIEMtPj5DOiBTcGVhayBxdWVzdGlvbiwgY29sbGVjdCBhbnN3ZXIgYW5kIHRyYWNrIHRpbWVyXG4gICAgICAgIEMtPj5TOiBQT1NUIC9hcGkvaW50ZXJ2aWV3L3N1Ym1pdC1hbnN3ZXJcbiAgICAgICAgUy0-Pkw6IEV2YWx1YXRlIHF1ZXN0aW9uIGFuZCBhbnN3ZXJcbiAgICAgICAgTC0tPj5TOiBTY29yZXMgYW5kIGZlZWRiYWNrXG4gICAgICAgIFMtPj5NOiBTYXZlIGFuc3dlciBhbmQgZXZhbHVhdGlvblxuICAgICAgICBTLS0-PkM6IEZlZWRiYWNrXG4gICAgZW5kXG5cbiAgICBDLT4-UzogUE9TVCAvYXBpL2ludGVydmlldy9maW5pc2hcbiAgICBTLT4-TTogU3RvcmUgb3ZlcmFsbCBzY29yZSBhbmQgY29tcGxldGVkIHN0YXR1c1xuICAgIFMtLT4-QzogQWdncmVnYXRlZCByZXBvcnRcbiAgICBDLT4-QzogRGlzcGxheSBjaGFydHMgYW5kIGV4cG9ydCBQREYiLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9LCJhdXRvU3luYyI6dHJ1ZSwidXBkYXRlRGlhZ3JhbSI6dHJ1ZX0=). Use the viewer’s zoom and pan controls to inspect the original diagram.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, JavaScript (ES modules), Vite, Tailwind CSS |
| Routing and state | React Router DOM, Redux Toolkit, React Redux, localStorage |
| UI and analytics | Motion, React Icons, Recharts, React Circular Progressbar |
| Backend | Node.js, Express 5, JavaScript, REST APIs |
| Database | MongoDB, Mongoose |
| AI integration | OpenRouter Chat Completions API, `openai/gpt-4o-mini`, prompt engineering |
| PDF processing | Multer, pdfjs-dist, jsPDF, jsPDF AutoTable |
| Voice interface | Web Speech API (text-to-speech and browser speech recognition) |
| Authentication | Firebase Google sign-in, JSON Web Tokens, HTTP-only cookies |
| Payments | Razorpay Checkout, Razorpay Node SDK, server-side HMAC-SHA256 verification |
| API / configuration | Axios, CORS, cookie-parser, dotenv |

## Application Modules

| Route | Purpose |
| --- | --- |
| `/` | Home page and feature overview |
| `/auth` | Google sign-in |
| `/interview` | Three-step flow: setup, live practice, and performance report |
| `/history` | Previous interviews and session status |
| `/report/:id` | View the stored performance report for an interview |
| `/pricing` | View practice credit packs and start Razorpay checkout |

## Credit and Payment System

The current implementation grants **100 credits** to a newly created user and deducts **50 credits** for generating an interview. This provides two initial mock interviews at the current rate.

| Plan | Displayed price | Credits |
| --- | ---: | ---: |
| Free | ₹0 | 100 at signup |
| Starter | ₹100 | 150 |
| Pro | ₹500 | 650 |

These are the credit packs defined in [Pricing.jsx](client/src/pages/Pricing.jsx). The app implements one-time credit purchases rather than recurring subscriptions.

### Payment architecture

```mermaid
sequenceDiagram
    participant C as React pricing page
    participant S as Express payment controller
    participant R as Razorpay
    participant M as MongoDB

    C->>S: Request purchase order
    S->>R: Create INR order
    R-->>S: Order details
    S->>M: Record payment as created
    S-->>C: Return order
    C->>R: Open hosted Checkout
    R-->>C: Payment callback
    C->>S: Send payment confirmation
    S->>S: Verify HMAC signature and payment record
    S->>M: Mark paid and increment user credits
    S-->>C: Updated user data
```

> **Mobile / tablet:** [Open Payment Architecture in the interactive diagram viewer](https://mermaid.live/edit#base64:eyJjb2RlIjoic2VxdWVuY2VEaWFncmFtXG4gICAgcGFydGljaXBhbnQgQyBhcyBSZWFjdCBwcmljaW5nIHBhZ2VcbiAgICBwYXJ0aWNpcGFudCBTIGFzIEV4cHJlc3MgcGF5bWVudCBjb250cm9sbGVyXG4gICAgcGFydGljaXBhbnQgUiBhcyBSYXpvcnBheVxuICAgIHBhcnRpY2lwYW50IE0gYXMgTW9uZ29EQlxuXG4gICAgQy0-PlM6IFJlcXVlc3QgcHVyY2hhc2Ugb3JkZXJcbiAgICBTLT4-UjogQ3JlYXRlIElOUiBvcmRlclxuICAgIFItLT4-UzogT3JkZXIgZGV0YWlsc1xuICAgIFMtPj5NOiBSZWNvcmQgcGF5bWVudCBhcyBjcmVhdGVkXG4gICAgUy0tPj5DOiBSZXR1cm4gb3JkZXJcbiAgICBDLT4-UjogT3BlbiBob3N0ZWQgQ2hlY2tvdXRcbiAgICBSLS0-PkM6IFBheW1lbnQgY2FsbGJhY2tcbiAgICBDLT4-UzogU2VuZCBwYXltZW50IGNvbmZpcm1hdGlvblxuICAgIFMtPj5TOiBWZXJpZnkgSE1BQyBzaWduYXR1cmUgYW5kIHBheW1lbnQgcmVjb3JkXG4gICAgUy0-Pk06IE1hcmsgcGFpZCBhbmQgaW5jcmVtZW50IHVzZXIgY3JlZGl0c1xuICAgIFMtLT4-QzogVXBkYXRlZCB1c2VyIGRhdGEiLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9LCJhdXRvU3luYyI6dHJ1ZSwidXBkYXRlRGlhZ3JhbSI6dHJ1ZX0=). Use the viewer’s zoom and pan controls to inspect the original diagram.

The prototype uses server-side Razorpay signature verification and checks whether an order has already been processed. Production payment flows also need server-owned plan validation, order ownership checks, atomic credit updates, idempotency guarantees, and webhook reconciliation. Use Razorpay **test mode** during local development.

## Data Model

MongoDB stores interview questions as embedded subdocuments rather than requiring a separate question collection.

```mermaid
erDiagram
    USERS ||--o{ INTERVIEWS : creates
    USERS ||--o{ PAYMENTS : purchases
    INTERVIEWS ||--o{ QUESTIONS : embeds

    USERS {
        ObjectId _id PK
        string name
        string email
        number credits
    }

    INTERVIEWS {
        ObjectId _id PK
        ObjectId userId FK
        string role
        string experience
        string mode
        string resumeText
        number finalscore
        string status
    }

    QUESTIONS {
        ObjectId _id
        string question
        string difficulty
        number timeLimit
        string answer
        number score
        number confidence
        number communication
        number correctness
        string feedback
    }

    PAYMENTS {
        ObjectId _id PK
        ObjectId userId FK
        string planId
        number amount
        number credits
        string razorpayOrderId
        string razorpayPaymentId
        string status
    }
```

> **Mobile / tablet:** [Open Data Model in the interactive diagram viewer](https://mermaid.live/edit#base64:eyJjb2RlIjoiZXJEaWFncmFtXG4gICAgVVNFUlMgfHwtLW97IElOVEVSVklFV1MgOiBjcmVhdGVzXG4gICAgVVNFUlMgfHwtLW97IFBBWU1FTlRTIDogcHVyY2hhc2VzXG4gICAgSU5URVJWSUVXUyB8fC0tb3sgUVVFU1RJT05TIDogZW1iZWRzXG5cbiAgICBVU0VSUyB7XG4gICAgICAgIE9iamVjdElkIF9pZCBQS1xuICAgICAgICBzdHJpbmcgbmFtZVxuICAgICAgICBzdHJpbmcgZW1haWxcbiAgICAgICAgbnVtYmVyIGNyZWRpdHNcbiAgICB9XG5cbiAgICBJTlRFUlZJRVdTIHtcbiAgICAgICAgT2JqZWN0SWQgX2lkIFBLXG4gICAgICAgIE9iamVjdElkIHVzZXJJZCBGS1xuICAgICAgICBzdHJpbmcgcm9sZVxuICAgICAgICBzdHJpbmcgZXhwZXJpZW5jZVxuICAgICAgICBzdHJpbmcgbW9kZVxuICAgICAgICBzdHJpbmcgcmVzdW1lVGV4dFxuICAgICAgICBudW1iZXIgZmluYWxzY29yZVxuICAgICAgICBzdHJpbmcgc3RhdHVzXG4gICAgfVxuXG4gICAgUVVFU1RJT05TIHtcbiAgICAgICAgT2JqZWN0SWQgX2lkXG4gICAgICAgIHN0cmluZyBxdWVzdGlvblxuICAgICAgICBzdHJpbmcgZGlmZmljdWx0eVxuICAgICAgICBudW1iZXIgdGltZUxpbWl0XG4gICAgICAgIHN0cmluZyBhbnN3ZXJcbiAgICAgICAgbnVtYmVyIHNjb3JlXG4gICAgICAgIG51bWJlciBjb25maWRlbmNlXG4gICAgICAgIG51bWJlciBjb21tdW5pY2F0aW9uXG4gICAgICAgIG51bWJlciBjb3JyZWN0bmVzc1xuICAgICAgICBzdHJpbmcgZmVlZGJhY2tcbiAgICB9XG5cbiAgICBQQVlNRU5UUyB7XG4gICAgICAgIE9iamVjdElkIF9pZCBQS1xuICAgICAgICBPYmplY3RJZCB1c2VySWQgRktcbiAgICAgICAgc3RyaW5nIHBsYW5JZFxuICAgICAgICBudW1iZXIgYW1vdW50XG4gICAgICAgIG51bWJlciBjcmVkaXRzXG4gICAgICAgIHN0cmluZyByYXpvcnBheU9yZGVySWRcbiAgICAgICAgc3RyaW5nIHJhem9ycGF5UGF5bWVudElkXG4gICAgICAgIHN0cmluZyBzdGF0dXNcbiAgICB9IiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifSwiYXV0b1N5bmMiOnRydWUsInVwZGF0ZURpYWdyYW0iOnRydWV9). Use the viewer’s zoom and pan controls to inspect the original diagram.

Source: [server/models/](server/models). User email is unique in the schema; interview and user documents include timestamps. Interview status is `Incomplete` or `completed`, while payment status is `created`, `paid`, or `failed`.

## API Reference

The frontend uses Axios to communicate with the Express server. The following are the routes registered by the current source.

### Authentication and users

| Method | Endpoint | Purpose | JWT required |
| --- | --- | --- | --- |
| POST | `/api/auth/google` | Create or retrieve user and establish backend session | No |
| POST | `/api/auth/logout` | Clear session cookie | No |
| GET | `/api/user/getUser` | Fetch current user profile and credit balance | Yes |

### Interview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/interview/resume` | Parse the uploaded PDF and infer candidate profile |
| POST | `/api/interview/generate-questions` | Generate questions and create a new paid-credit interview session |
| POST | `/api/interview/submit-answer` | Submit a candidate answer and obtain AI feedback |
| POST | `/api/interview/finish` | Calculate final scores and complete the interview |
| GET | `/api/interview/get-interview` | List interviews for the authenticated user |
| GET | `/api/interview/report/:id` | Retrieve question-level scores and aggregated report |

### Payments

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/payment/order` | Create Razorpay order and persist purchase record |
| POST | `/api/payment/verify` | Verify payment signature and update practice credits |

All registered interview and payment routes use JWT authentication middleware. The application should be run locally for demonstration until its authorization and payment integrity controls are hardened.

## Quick Start

### Prerequisites

- Git
- Node.js 22.13+ (or Node.js 24) and npm, compatible with the current lockfile requirements
- A MongoDB database, local or Atlas
- A Firebase web project with Google Authentication enabled
- OpenRouter API key
- Razorpay test-mode key ID and secret
- Browser with Web Speech API support for voice features, or a keyboard for typed answers

### 1. Clone the repository

```bash
git clone https://github.com/sarthakkk1105/ai-interview-agent.git
cd ai-interview-agent
```

### 2. Configure the backend

Create `server/.env`:

```dotenv
PORT=8000
MONGO_URL=mongodb://127.0.0.1:27017/interviewiq
JWT_SECRET=replace_with_a_long_random_secret
OPENROUTER_API_KEY=your_openrouter_api_key
RAZORPAY_KEY_ID=your_razorpay_test_key_id
RAZORPAY_SECRET=your_razorpay_test_key_secret
```

Razorpay credentials are needed at startup because the server initializes its payment service when the modules are loaded. The frontend expects the backend on port **8000**, despite the server's fallback port being 6000.

### 3. Configure the frontend

Create `client/.env`:

```dotenv
VITE_FIREBASE_API_KEY=your_firebase_web_api_key
VITE_RAZORPAY_KEY_ID=your_razorpay_test_key_id
```

Update the remaining Firebase web-app configuration in [client/src/utils/firebase.js](client/src/utils/firebase.js) to match your own project, including the project ID and authentication domain. Enable Google as a sign-in provider and authorize localhost.

Only the Razorpay **key ID** belongs on the frontend. Keep the key secret, JWT secret, database credentials, and OpenRouter key on the server. Never commit real .env values.

### 4. Install dependencies and start the application

**Terminal 1 — backend**

```bash
cd server
npm ci
node index.js
```

The existing backend `npm run dev` script invokes nodemon, which is not declared in the committed dependencies. Running `node index.js` avoids that prerequisite; for development reloads use `node --watch index.js` with a compatible Node version.

**Terminal 2 — frontend**

Open another terminal in the repository root:

```bash
cd client
npm ci
npm run dev
```

| Service | Local URL |
| --- | --- |
| React frontend | http://localhost:5173 |
| Express API | http://localhost:8000 |
| Basic server response | http://localhost:8000/ |

The same commands run in Windows PowerShell, macOS, or Linux. Keep the client's API URL in `client/src/App.jsx` and the server's CORS origin in `server/index.js` aligned if you change ports.

### 5. Test the application

1. Sign in with Google.
2. Start an interview and select a role, experience level, and interview mode.
3. Optionally upload a **text-based** PDF resume and review the inferred profile.
4. Generate a mock interview, allow microphone access if desired, and answer questions.
5. Complete the session, inspect the scores, and download a PDF report.
6. Open History to review the saved interview.
7. Test purchases only using Razorpay test-mode credentials and test checkout.

## Project Structure

```text
ai-interview-agent/
├── client/
│   ├── public/                  # Static assets
│   ├── src/
│   │   ├── assests/             # Feature illustrations and interviewer videos
│   │   ├── components/
│   │   │   ├── Step1setup.jsx    # Setup and resume analysis
│   │   │   ├── Step2interview.jsx# Voice/text interview and timer
│   │   │   ├── Step3repot.jsx    # Charts and PDF report
│   │   │   ├── timer.jsx
│   │   │   └── Navbar.jsx
│   │   ├── pages/               # Home, auth, interview, history, pricing, reports
│   │   ├── redux/               # Store and user slice
│   │   ├── utils/firebase.js    # Firebase authentication setup
│   │   ├── App.jsx              # Routing and backend base URL
│   │   └── main.jsx
│   └── package.json
├── server/
│   ├── config/                  # MongoDB connection and JWT generation
│   ├── controller/              # Auth, users, interviews, payments
│   ├── middleware/              # JWT authentication and PDF uploads
│   ├── models/                  # Mongoose user, interview, payment schemas
│   ├── route/                   # REST route definitions
│   ├── services/                # OpenRouter and Razorpay adapters
│   ├── public/                  # Temporary uploads
│   ├── index.js                 # Express app and server startup
│   └── package.json
├── README.md
└── README2.md                   # Detailed payment and interview design notes
```

## Engineering Highlights

- **Modular service design:** AI calls and payment-provider initialization are separated from route definitions and business controllers.
- **Structured LLM prompting:** Different prompts handle resume extraction, question generation, and answer evaluation.
- **Stateful interview UX:** React state and localStorage support a multi-step, timed interview flow, while Redux manages user information.
- **Database relationships:** Interview and payment records reference user documents; question-level data is embedded in interview documents.
- **Feedback-to-report pipeline:** Model-generated scores are stored at the question level and aggregated into a report using server-side arithmetic.
- **Payment-provider integration:** The application creates Razorpay orders, verifies signatures on the server, records payment status, and updates user credits.

## Development Checks

Run the existing client checks from the repository root:

```bash
cd client
npm run lint
npm run build
```

The repository does not currently include a dedicated automated backend test suite. Recommended integration test coverage includes authentication, PDF parsing, structured AI responses, session ownership, credit deductions, and payment reconciliation. Mock external AI and payment requests for deterministic tests.

## Privacy, Limitations and Future Scope

InterviewIQ.AI is a portfolio and learning prototype. Before public production deployment:

- Verify Firebase identity tokens on the backend and strengthen resource-level authorization and session-cookie configuration.
- Validate LLM output against explicit schemas, improve error handling, and enforce critical timing and credit rules server-side.
- Use authoritative server-side pricing, atomic payment/credit operations, verified webhooks, and non-sensitive logging.
- Improve cross-browser voice support and provide OCR for scanned resumes.
- Establish clear consent, data retention, account deletion, and resume redaction policies. The system sends extracted resume text and candidate answers to an external LLM provider; interview records are stored in MongoDB and current progress can remain in browser localStorage.
- Use practice scores as coaching feedback, not a definitive measure of ability, confidence, or employment suitability.
- Add automated tests, accessibility improvements, and a secure deployment pipeline.

No independently validated evaluation-accuracy metric, production load benchmark, or active deployed demo is claimed.

## Developer

**Sarthak Dehankar**  
B.E. Computer Engineering · MMCOE, Pune

[GitHub Profile](https://github.com/sarthakkk1105) · [Project Repository](https://github.com/sarthakkk1105/ai-interview-agent)

Additional implementation details are available in [README2.md](README2.md).

---

**InterviewIQ.AI — personalized practice, structured feedback, and better-informed interview preparation.**
