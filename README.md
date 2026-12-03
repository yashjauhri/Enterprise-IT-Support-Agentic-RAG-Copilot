# Enterprise IT Support Agentic RAG Copilot

An end-to-end **Forward Deployed Engineer (FDE) project** that transforms an Agentic RAG workflow into a deployable internal IT support application using **LangGraph, FastAPI, Pinecone, Groq, Hugging Face, Tavily, HTML, CSS, and JavaScript**.

The system prioritizes private company knowledge, evaluates retrieved evidence, and uses external web search only when internal information is insufficient.

![Project Screenshot](assets/Screenshot%202026-11-25%20103925.png)

![Project Screenshot](assets/Screenshot%202026-11-25%20103859.png)

![Project Screenshot](assets/Screenshot%202026-11-25%20103806.png)

---

## 1. Business Problem

### Customer

**NovaRetail** — a fictional 3,000-employee retail company.

### Problem

The internal IT team maintains multiple documents covering VPN instructions, password policies, MFA guidelines, software installation procedures, laptop troubleshooting, and service-desk runbooks.

Employees still create repetitive support tickets because:

- They do not know where to find the correct documentation.
- Traditional keyword search returns too many irrelevant results.
- Generic chatbots can generate unsupported answers.
- Internal documentation may be incomplete or outdated.
- Some questions require current information from external vendors.

### Example Scenarios

An employee asks:

> **"How do I connect to the company VPN from home?"**

The answer exists in the private company knowledge base, so the system should retrieve internal documentation without accessing the public internet.

Another employee asks:

> **"What is the latest Microsoft Teams outage guidance?"**

The internal knowledge base may not contain current outage information. The system should recognize insufficient private evidence, perform an external search, evaluate the results, and generate an appropriately sourced response.

### Business Goal

Build an IT Support Copilot that:

1. Searches trusted private knowledge first.
2. Evaluates whether retrieved evidence is sufficient.
3. Uses web search only when private knowledge is insufficient.
4. Rewrites weak queries and retries retrieval when necessary.
5. Generates evidence-grounded answers.
6. Exposes its decision-making trace for transparency and debugging.
7. Allows authorized staff to upload new company documents.

---

## 2. Why This Is an FDE Project

A Forward Deployed Engineer does more than build an LLM notebook. An FDE translates customer problems into practical, usable software solutions.

This project demonstrates the process:

```text
Customer Problem
      |
      v
Discovery & Requirements
      |
      v
Solution Architecture
      |
      v
Data / Knowledge Integration
      |
      v
Agentic RAG Development
      |
      v
API Development
      |
      v
User Interface
      |
      v
Security + Testing
      |
      v
Deployment
      |
      v
Observe + Improve
```

The objective is to demonstrate how an AI workflow can become an application that addresses a realistic enterprise use case.

---

## 3. System Architecture

```text
                   +---------------------+
                   |   Employee / User   |
                   +----------+----------+
                              |
                              v
                   +---------------------+
                   | HTML/CSS/JavaScript |
                   |       Web UI        |
                   +----------+----------+
                              |
                         POST /api/chat
                              |
                              v
                   +---------------------+
                   |       FastAPI       |
                   +----------+----------+
                              |
                              v
                   +---------------------+
                   |     LangGraph       |
                   | Agentic RAG Control |
                   +----------+----------+
                              |
               +--------------+--------------+
               |                             |
               v                             v
       +---------------+             +---------------+
       | Private KB    |             | Tavily Web    |
       | Pinecone      |             | Search        |
       +-------+-------+             +-------+-------+
               |                             |
               +--------------+--------------+
                              |
                              v
                   +---------------------+
                   |      Groq LLM       |
                   | Routing, Grading &  |
                   | Answer Generation  |
                   +---------------------+

       Local Hugging Face MiniLM embeddings
       are used for document and query vectorization.
```

---

## 4. Agentic RAG Workflow

The application uses LangGraph to control the retrieval and decision-making process.

```text
Question
   |
   v
[1] Route Question
   |
   +---- Greeting / Simple Chat ------> Direct Answer
   |
   +---- IT Support Question
                 |
                 v
[2] Retrieve from Private Pinecone KB
                 |
                 v
[3] Grade Private Evidence
          +------+------+
          |             |
         GOOD          WEAK
          |             |
          v             v
    Generate KB    [4] Tavily Web Search
    Answer               |
                         v
                  [5] Grade Web Evidence
                    +----+----+
                    |         |
                   GOOD      WEAK
                    |         |
                    v         v
               Generate   [6] Rewrite Query
               Web Answer       |
                                v
                         Retry Private KB
                                |
                                v
                         Retry Limit Check
                                |
                                v
                       Insufficient Evidence
```

### Why Agentic?

Traditional RAG generally follows:

```text
Question -> Retrieve -> Generate
```

This project introduces conditional decision-making:

```text
Question
   |
   v
Route
   |
   v
Retrieve
   |
   v
Evaluate Evidence
   |
   v
Choose Private KB or Web
   |
   v
Rewrite if Necessary
   |
   v
Retry
   |
   v
Generate Grounded Answer
```

The workflow determines what action to take based on the quality of its current evidence rather than blindly generating an answer from retrieved documents.

---

## 5. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Agent workflow | LangGraph | Stateful routing and conditional decisions |
| LLM | Groq | Routing, evidence grading, rewriting, and answer generation |
| Embeddings | Hugging Face MiniLM | Local 384-dimensional text embeddings |
| Vector database | Pinecone | Private enterprise knowledge retrieval |
| External search | Tavily | Web fallback when internal evidence is insufficient |
| Backend API | FastAPI | REST endpoints and application backend |
| Frontend | HTML, CSS, JavaScript | Employee-facing web interface |
| Document processing | PyPDF, python-docx | Reading supported company documents |
| Configuration | Pydantic Settings | Environment-based application configuration |

### Models and Services

| Component | Configuration |
|---|---|
| LLM provider | Groq |
| LLM model | `openai/gpt-oss-20b` |
| Embedding provider | Hugging Face |
| Embedding model | `sentence-transformers/all-MiniLM-L6-v2` |
| Embedding dimension | 384 |
| Vector database | Pinecone |
| Pinecone index | `enterprise-it-support-minilm` |
| Pinecone namespace | `company-it-kb` |
| Web search provider | Tavily |

**Note:** The `openai/gpt-oss-20b` identifier is the model name configured through Groq. It does not mean this application uses the OpenAI API.

---

## 6. Project Structure

```text
Enterprise-IT-Support-Agentic-RAG-Copilot/
│
├── app/
│   ├── api/
│   │   └── routes.py              # Chat, health and ingestion APIs
│   │
│   ├── core/
│   │   ├── config.py              # Environment configuration
│   │   └── logging.py             # Logging configuration
│   │
│   ├── rag/
│   │   ├── state.py               # LangGraph state and structured decisions
│   │   ├── vectorstore.py         # Pinecone and Hugging Face embeddings
│   │   └── workflow.py            # Complete Agentic RAG graph
│   │
│   ├── services/
│   │   ├── audit.py               # SQLite query audit
│   │   └── ingestion.py           # Document loading and chunking
│   │
│   └── main.py                    # FastAPI application
│
├── data/
│   └── sample_kb/
│       ├── company_it_handbook.md
│       └── service_desk_runbook.md
│
├── static/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── app.js
│
├── templates/
│   └── index.html
│
├── tests/
│   └── test_ingestion.py
│
├── uploads/
│
├── .env.example
├── Dockerfile
├── ingest_sample_kb.py
├── requirements.txt
├── run.py
└── README.md
```

---

## 7. Installation and Setup

### Prerequisites

- Python 3.11 or newer (use a Python version compatible with the installed dependencies).
- Groq API key.
- Pinecone API key.
- Tavily API key.
- Internet connection for API access and initial model downloads.

### Step 1 — Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Enterprise-IT-Support-Agentic-RAG-Copilot
```

### Step 2 — Create a Virtual Environment

```bash
python -m venv venv
```

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
source venv/bin/activate
```

### Step 3 — Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Step 4 — Configure Environment Variables

Create a `.env` file in the project root directory.

```env
# Groq LLM
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=openai/gpt-oss-20b

# External Web Search
TAVILY_API_KEY=your_tavily_api_key_here

# Pinecone Vector Database
PINECONE_API_KEY=your_pinecone_api_key_here
PINECONE_INDEX_NAME=enterprise-it-support-minilm
PINECONE_NAMESPACE=company-it-kb

# Local Hugging Face Embeddings
EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2

# Security
ADMIN_API_KEY=your_secure_admin_key

# Application Settings
APP_ENV=development
```

### Environment Variable Reference

| Variable | Description | Required |
|---|---|---|
| `GROQ_API_KEY` | Groq API key for LLM operations | Yes |
| `GROQ_MODEL` | Groq model identifier | Yes |
| `TAVILY_API_KEY` | Tavily API key for external search | Yes |
| `PINECONE_API_KEY` | Pinecone API key | Yes |
| `PINECONE_INDEX_NAME` | Pinecone index name | Yes |
| `PINECONE_NAMESPACE` | Namespace used for company documents | Optional |
| `EMBEDDING_MODEL` | Hugging Face embedding model | Optional |
| `ADMIN_API_KEY` | Secret key protecting document ingestion | Yes for protected ingestion |
| `APP_ENV` | Application environment | Optional |

Default embedding configuration:

```text
sentence-transformers/all-MiniLM-L6-v2
```

The model produces 384-dimensional embeddings. The Pinecone index must use the same vector dimension.

### Security Notes

- Never commit `.env` to GitHub.
- Add `.env` to `.gitignore`.
- Never expose API keys in frontend JavaScript.
- Use a strong, unique `ADMIN_API_KEY`.
- Restrict access to document ingestion endpoints.
- Use appropriate access controls before deploying with real company documents.

---

## 8. Load Sample Company Knowledge

Run:

```bash
python ingest_sample_kb.py
```

This loads the sample company documents and indexes them into Pinecone.

### Ingestion Pipeline

```text
Company Documents
       |
       v
Load Documents
       |
       v
Split into Chunks
       |
       v
Hugging Face MiniLM
       |
       v
384-Dimensional Embeddings
       |
       v
Pinecone Vector Database
```

The local embedding model is downloaded when first needed and subsequently used for document and query vectorization.

---

## 9. Run the Application

Start the FastAPI application:

```bash
python run.py
```

Open the application:

```text
http://127.0.0.1:8001
```

FastAPI API documentation:

```text
http://127.0.0.1:8001/docs
```

The application uses port `8001` in the current local development configuration.

---

## 10. Demo Scenarios

### Demo A — Private Knowledge Base Success

**Question:**

> How do I connect to the company VPN from home?

Expected workflow:

```text
Router -> KB
Private KB Retrieval
KB Grade -> GOOD
Generate from Private KB
```

**Teaching point:**

The system prioritizes trusted internal company documentation and avoids unnecessary public web searches when sufficient evidence is available.

### Demo B — Company Policy Question

**Question:**

> Can IT support ask me to share my MFA code?

The internal handbook states that employees must never share passwords or MFA codes with support personnel.

Expected workflow:

```text
Router -> KB
Private KB Retrieval
KB Grade -> GOOD
Private KB Answer
```

**Teaching point:**

Retrieval-augmented generation allows the model to answer using company-specific information that is not part of its original training data.

### Demo C — External and Current Information

**Question:**

> What is the latest Microsoft Teams outage guidance?

Expected workflow when the private KB does not contain sufficient information:

```text
Router -> KB
Private KB Retrieval
KB Grade -> WEAK
Tavily Web Search
Web Grade -> GOOD
Generate Web Answer
```

**Teaching point:**

The system can recognize when internal information is insufficient and use an external information source instead.

### Demo D — Query Rewriting

**Question:**

> My work communication app is acting strange after the new update. What should I do?

When the initial retrieval does not provide sufficient evidence, the workflow can rewrite the query and retry retrieval.

Expected workflow:

```text
Question
   |
   v
Private KB Retrieval
   |
   v
Evidence Evaluation
   |
   v
Weak Evidence
   |
   v
Query Rewriting
   |
   v
Retry Retrieval
   |
   v
Final Evidence Evaluation
```

**Teaching point:**

Retrieval failure does not immediately mean the system must give up. Query rewriting can improve retrieval quality, while retry limits prevent uncontrolled loops.

### Demo E — Direct Conversation

**Question:**

> Hello!

Expected workflow:

```text
Router -> DIRECT
Direct Answer
```

**Teaching point:**

Not every message needs vector retrieval or external web search. Simple conversational messages can be handled directly.

---

## 11. Document Upload

The application provides an **Add Company Document** option in the sidebar.

Authorized staff can upload:

- PDF (`.pdf`)
- Text (`.txt`)
- Markdown (`.md`)
- Word documents (`.docx`)

The ingestion process:

```text
Document Upload
       |
       v
File Validation
       |
       v
Text Extraction
       |
       v
Recursive Text Chunking
       |
       v
Hugging Face Embeddings
       |
       v
Pinecone Indexing
       |
       v
Available for Retrieval
```

The document ingestion endpoint is protected using the configured admin API key.

This demonstrates how an enterprise knowledge base can be updated without manually changing the application's Python source code.

---

## 12. API Endpoints

### `GET /api/health`

Checks the application health.

### `POST /api/chat`

Accepts an IT support question and executes the Agentic RAG workflow.

**Request:**

```json
{
  "question": "How do I reset my company password?"
}
```

**Example response:**

```json
{
  "answer": "...",
  "source_used": "private_kb",
  "trace": [
    "Router -> KB",
    "Private KB retrieval -> 4 chunks",
    "KB evidence grade -> GOOD",
    "Answer generation -> PRIVATE KB"
  ],
  "citations": []
}
```

The actual response fields depend on the workflow result.

### `POST /api/ingest`

Uploads a company document and indexes its chunks into Pinecone.

The endpoint requires the admin key through the `X-Admin-Key` request header.

---

## 13. Key Engineering Decisions

### Local Embeddings Instead of Paid Embedding APIs

The project uses:

```text
sentence-transformers/all-MiniLM-L6-v2
```

This produces 384-dimensional embeddings locally, avoiding a separate paid embedding API dependency.

### Groq for LLM Inference

Groq handles the language-model operations, including:

- Question routing.
- Evidence grading.
- Query rewriting.
- Grounded answer generation.

### Private Knowledge Before Web Search

The application prioritizes company documentation and only uses Tavily when internal evidence is insufficient.

This reduces unnecessary external searches and helps maintain a clear distinction between internal and external information.

### LangGraph for Workflow Control

LangGraph manages the application's state, conditional routing, evidence evaluation, and retry behavior.

---

## 14. Future Improvements

Potential next steps include:

- Docker-based deployment.
- Authentication and role-based access control.
- Improved document-level permissions.
- More comprehensive automated tests.
- Retrieval quality evaluation.
- Production monitoring and observability.
- Better source attribution and citation handling.
- Deployment to a cloud environment.

---

## 15. Project Status

The project demonstrates an end-to-end Agentic RAG application with:

- Private knowledge retrieval using Pinecone.
- Local Hugging Face embeddings.
- Groq-powered LLM operations.
- Conditional web fallback using Tavily.
- Query rewriting and retry logic.
- FastAPI backend.
- Interactive web interface.
- Company document ingestion.
- Agent execution trace.

**GitHub repository link coming soon.**

---

*Built as a practical Forward Deployed Engineer project to demonstrate how agentic AI workflows can solve real-world enterprise IT support problems.*
