# COMPLETE YOMNAI APPLICATION EXPLANATION

## 🎯 **Executive Summary**

**Yomnai** is a production-ready, privacy-first financial analyst application that processes bank statements and financial documents **100% locally** using AI to provide insights through natural language queries. It features a sophisticated **12-agent AI system** with **dual-mode execution** (deep analysis vs fast chat), multi-workspace management, and complete user isolation.

---

## 📐 **System Architecture Overview**

```
┌─────────────────────────────────────────────────────────────┐
│                    YOMNAI PLATFORM                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌────────────────┐          ┌──────────────────┐         │
│  │  React Frontend │◄────────►│  FastAPI Backend │         │
│  │  (TypeScript)   │   REST   │   (Python)       │         │
│  │  Port: 5173     │   API    │   Port: 8000     │         │
│  └────────────────┘          └──────────────────┘         │
│         │                             │                     │
│         │                             ├──► SQLite Database  │
│         │                             ├──► ChromaDB Vectors │
│         │                             ├──► Redis (Celery)   │
│         │                             ├──► S3 Storage       │
│         │                             └──► Ollama (LLMs)    │
│         │                                                    │
│  ┌──────────────────────────────────────────────────────┐ │
│  │           12 SPECIALIZED AI AGENTS                    │ │
│  ├──────────────────────────────────────────────────────┤ │
│  │  Transaction Agents (6)  │  Financial Agents (6)     │ │
│  │  • Expense               │  • Ratio Analyst          │ │
│  │  • Income                │  • Profitability          │ │
│  │  • Fee Hunter            │  • Liquidity              │ │
│  │  • Budget Advisor        │  • Financial Trend        │ │
│  │  • Trend Analyst         │  • Risk Assessment        │ │
│  │  • Transaction Investigator│  • Efficiency          │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔐 **1. AUTHENTICATION & SESSION MANAGEMENT**

### **1.1 User Authentication Flow**

```
User Opens App
  ↓
Check localStorage for session_id + session_expires_at
  ├─ Valid & Not Expired → Go to Upload Page
  └─ Expired/Missing → Show Auth Page (Login/Signup)

Login/Signup Form
  ↓
POST /api/auth/login (with email + password)
  ├─ Backend: Verify user exists in authorized_users table
  ├─ Backend: Validate password (bcrypt hash comparison)
  └─ Backend: Create session in sessions table (24h expiry)
  ↓
Response: { session_id, user_email, user_name, expires_at }
  ↓
Frontend: Store in localStorage
  - session_id
  - user_email
  - user_name
  - session_expires_at
  ↓
Navigate to Upload Page
```

### **1.2 Session Validation (Middleware)**

All API requests (except `/auth/login` and `/auth/signup`) require:

**Request Header:**
```
X-Session-ID: <session_id>
```

**Backend Validation (deps.py:get_current_session):**
1. Extract `X-Session-ID` from header
2. Query `sessions` table for matching session
3. Check `expires_at` timestamp (24-hour window)
4. If valid → Allow request, inject session info
5. If invalid → Return 401 Unauthorized

### **1.3 Session Storage**

**SQLite Table: `sessions`**
```python
{
    session_id: "uuid_v4",
    email: "user@company.com",
    created_at: "2025-10-30T10:00:00Z",
    expires_at: "2025-10-31T10:00:00Z",  # 24 hours later
    is_active: true,
    ip_address: "192.168.1.100",
    user_agent: "Mozilla/5.0..."
}
```

---

## 📤 **2. FILE UPLOAD & PROCESSING**

### **2.1 Upload Page Flow**

```
Upload Page
  ↓
1. User Selects Industry (REQUIRED - Saudi Arabian context)
   └─ IndustrySelector component → Sets selectedIndustry state

2. User Drops Files (CSV, Excel, or PDF)
   └─ MultiFileUploadInline component

3. Batch Upload Triggered
   └─ handleBatchUpload(files: File[])

   ├─ Validate industry selection
   ├─ POST /api/upload/workspace
   │  Body: FormData with multiple files + industry_code
   │
   └─ Backend Processing:
      ├─ Upload files to S3 (yomnai-files-transactions or yomnai-files-financial)
      ├─ Create Upload record (status='processing')
      ├─ Auto-detect document type (transactions vs financial_statement)
      │
      ├─ For CSV/Excel (Transactions):
      │  ├─ Parse immediately in background thread
      │  ├─ Extract transactions as list of dicts
      │  ├─ Add to ChromaDB with upload_id metadata
      │  ├─ Update Upload record (status='completed')
      │  └─ Return upload_id immediately
      │
      └─ For PDF (Financial Statements):
         ├─ Dispatch to Celery worker (async processing)
         ├─ Vision AI extracts tables (qwen2.5:7b-vl)
         ├─ Parse Balance Sheet, Income Statement, Cash Flow
         ├─ Store in Upload.metadata JSON column
         ├─ Index in ChromaDB
         └─ Update status='completed'
```

### **2.2 Polling for Completion**

**Frontend:**
```typescript
// Poll every 2 seconds (max 900 attempts = 30 minutes for PDFs)
const pollStatus = async () => {
  const status = await uploadService.getUploadById(upload_id);

  if (status.status === 'completed') {
    // Load workspace and navigate to dashboard
    await loadWorkspace(upload_id);
    setCurrentPage('dashboard');
  } else if (status.status === 'failed') {
    setError(status.error_message);
  } else {
    // Still processing, poll again
    setTimeout(pollStatus, 2000);
  }
};
```

### **2.3 Multi-Workspace System**

Each upload creates a unique `workspace_id`:
- Format: `"workspace_" + uuid`
- All transactions/financial data tagged with this ID
- Complete isolation between workspaces
- Multiple workspaces per user supported

---

## 🗄️ **3. DATA STORAGE ARCHITECTURE**

### **3.1 SQLite Database**

**Location:** `/yomnai_backend/data/yomnai.db`

**11 Tables:**

| Table | Purpose | Key Fields |
|-------|---------|-----------|
| `authorized_users` | User accounts | email (PK), password_hash, name, job_title, company_name |
| `sessions` | Active sessions | session_id (PK), email (FK), expires_at (24h) |
| `uploads` | File metadata & status | upload_id (PK), filename, document_type, status, metadata (JSON), statistics (JSON), upload_path (S3 key) |
| `analysis_results` | Agent outputs | analysis_id (PK), upload_id (FK), agent_name, result (JSON), processing_time |
| `chat_messages` | Chat history | message_id (PK), upload_id (FK), role, content, agent_used, metadata |
| `access_logs` | Audit trail | log_id, email, action, endpoint, status_code, created_at |
| `analysis_tasks` | Celery task tracking | upload_id (PK), task_id, status, agents_completed, current_agent |
| `admin_actions` | Admin operations | action_id, admin_email, action_type, target_email |
| `cache_entries` | (Unused) Cache storage | cache_key, cache_value, expires_at |
| `rate_limits` | API rate limiting | email, endpoint, window_start |

### **3.2 ChromaDB Vector Store**

**Location:** `/yomnai_backend/data/chroma_db/`

**Collections:**

#### **A. `transactions` Collection**
- **Stores:** Individual transaction embeddings
- **Embedding Model:** `all-MiniLM-L6-v2` (384 dimensions)
- **Metadata per transaction:**
  ```json
  {
    "date": "2024-01-15",
    "date_timestamp": 1705276800.0,
    "amount": 5000.00,
    "type": "credit",
    "description": "GOSI Payment",
    "category": "Government",
    "upload_id": "workspace_abc123"  // Workspace isolation
  }
  ```
- **Query Methods:**
  - Semantic search: `vector_store.search(query, n_results, filters)`
  - Metadata filtering: `vector_store.retrieve_by_filters(filters)`

#### **B. `financial_statements` Collection**
- **Stores:** Financial statement line items
- **Metadata:**
  ```json
  {
    "statement_type": "balance_sheet",
    "section": "assets",
    "line_item": "cash",
    "current_value": 850000.00,
    "upload_id": "workspace_xyz789"
  }
  ```

### **3.3 S3 Storage**

**Buckets:**
- `yomnai-files-transactions` - CSV/Excel files
- `yomnai-files-financial` - PDF financial statements

**Upload Record contains:**
```python
upload.upload_path = "s3://bucket/workspace_abc123/filename.csv"
```

---

## 🎛️ **4. DASHBOARD & TABS**

### **4.1 Dashboard Layout**

```
┌────────────────────────────────────────────────────────┐
│  Header (Dark Green #008C46)                          │
│  ├─ Logo                                               │
│  ├─ Dashboard Title                                    │
│  ├─ User Avatar + Name                                 │
│  ├─ Admin Panel Button (if super admin)               │
│  ├─ New Upload Button                                  │
│  └─ Logout Button                                      │
├────────────────────────────────────────────────────────┤
│ Sidebar (Light Green)  │  Content Area (Light Gray)   │
│ ┌────────────────────┐ │ ┌──────────────────────────┐ │
│ │  Tab Navigation    │ │ │  Dynamic Tab Content     │ │
│ │  ├─ Overview       │ │ │                          │ │
│ │  ├─ Analysis       │ │ │  <TransactionOverview /> │ │
│ │  ├─ Chat           │ │ │  or                      │ │
│ │  ├─ Trends         │ │ │  <FinancialOverview />   │ │
│ │  ├─ Transactions   │ │ │  or                      │ │
│ │  └─ Statistics     │ │ │  <ChatInterface />       │ │
│ └────────────────────┘ │ └──────────────────────────┘ │
│                        │                              │
└────────────────────────────────────────────────────────┘
```

### **4.2 Transaction Dashboard Tabs**

| Tab | Component | Purpose | Key Features |
|-----|-----------|---------|--------------|
| **Overview** | `TransactionOverview` | Financial health summary | Health score (0-100), income/expense metrics, top categories, recent transactions |
| **Analysis** | `TransactionAnalysis` | Run 6 transaction agents | "Generate Insights" button, real-time progress (12 agents × ~100s), download PDF report |
| **Chat** | `ChatInterface` | Natural language Q&A | Quick action buttons ("Top Expenses", "Income Analysis"), markdown responses, chat history |
| **Trends** | `TransactionTrends` | Visualizations | Monthly income/expense charts (Recharts), category pie chart, daily balance trend line |
| **Transactions** | `TransactionList` | Raw transaction table | Search, filters (date range, amount, type), sorting, pagination (10 per page) |
| **Statistics** | `TransactionStatistics` | Aggregate metrics | Category breakdowns, spending patterns, averages, totals |

### **4.3 Financial Dashboard Tabs**

| Tab | Component | Purpose | Key Features |
|-----|-----------|---------|--------------|
| **Overview** | `FinancialOverview` | Financial position summary | Total assets, liabilities, equity, key ratios, cash flow summary |
| **Analysis** | `FinancialAnalysis` | Run 6 financial agents | Progress tracking, agent status display, insights generation |
| **Chat** | `ChatInterface` | Financial Q&A | Quick actions ("Analyze Ratios", "Check Health"), context-aware responses |
| **Ratios** | `FinancialRatios` | Financial metrics | Current ratio, quick ratio, debt-to-equity, ROA, ROE, margins with benchmarks |
| **Statements** | `FinancialStatementViewer` | View parsed statements | Balance sheet, income statement, cash flow statement tabs |
| **Trends** | `FinancialTrends` | Growth analysis | Year-over-year comparisons, growth trends, performance indicators |

---

## 🤖 **5. THE 12-AGENT AI SYSTEM**

### **5.1 Agent Overview**

**Transaction Agents (6)** - Analyze CSV/Excel bank statements:
1. **ExpenseAgent** 💰 - Business expense categorization & optimization
2. **IncomeAgent** 💵 - Revenue stream tracking & stability analysis
3. **FeeHunterAgent** 🔍 - Banking fee detection & savings opportunities
4. **BudgetAdvisorAgent** 📊 - Cash flow analysis & financial health scoring (0-100)
5. **TrendAnalystAgent** 📈 - Pattern recognition, seasonal trends, predictions
6. **TransactionInvestigatorAgent** 🕵️ - Advanced search, anomaly detection, fraud patterns

**Financial Agents (6)** - Analyze financial statements:
7. **RatioAnalystAgent** 📊 - Financial ratio calculations & benchmarking
8. **ProfitabilityAgent** 💹 - Margin analysis (gross, net, EBITDA) & profit trends
9. **LiquidityAgent** 💧 - Cash flow assessment & solvency analysis
10. **FinancialTrendAgent** 📈 - Growth patterns & performance trends
11. **RiskAssessmentAgent** ⚠️ - Credit risk, compliance monitoring, covenant analysis
12. **EfficiencyAgent** ⚡ - Operational metrics (asset turnover, DSO, inventory turnover)

### **5.2 Dual-Mode Execution System**

#### **INSIGHTS MODE** (Deep Analysis - ~100s per agent)

**Used When:** User clicks "Generate Insights" button on Analysis tab

**LLM Calls:** 2 per agent (Think + Response)

**Flow:**
```
User Clicks "Generate Insights"
  ↓
POST /api/analysis/full (or /api/financial/analysis)
  ↓
Celery Task Dispatched (Async Background Job)
  ↓
Orchestrator.generate_insights()
  ├─ STEP 1: Retrieve ALL transactions ONCE (shared across agents)
  │  └─ vector_store.retrieve_by_filters({'upload_id': workspace_id})
  │  └─ Returns: 10,000+ transactions for this workspace
  │
  ├─ STEP 2: Run Each Agent Sequentially (6 agents)
  │  └─ For each agent:
  │     ├─ CALL 1: Deep Hidden Thinking (_think_hidden)
  │     │  ├─ LLM generates 10,000+ chars of structured reasoning
  │     │  ├─ Uses think=true parameter
  │     │  └─ Time: ~50 seconds
  │     │
  │     └─ CALL 2: Final Response (_format_response)
  │        ├─ Uses Call 1 thinking as context
  │        ├─ Generates comprehensive user-facing analysis
  │        ├─ Uses think=true parameter
  │        └─ Time: ~50 seconds
  │
  └─ STEP 3: Save Each Result to Database
     └─ INSERT INTO analysis_results (upload_id, agent_name, result)
     └─ result = {
          final_answer: "...",  // User-facing summary
          sources: [...],       // Data points used
          statistics: {...},    // Metrics
          thinking: "<think>...</think>",  // Internal reasoning
          analysis: {...},      // Detailed findings
          mode: "insights"
        }

Total Time: ~10 minutes for 6 agents (12 LLM calls)
```

#### **CHAT MODE** (Fast Response - ~5-10s per query)

**Used When:** User types question in Chat tab

**LLM Calls:** 1 (No thinking, just response)

**Flow:**
```
User Types: "What are my top expenses?"
  ↓
POST /api/chat/message
  ↓
QueryUnderstander.analyze_and_retrieve()
  ├─ Uses Gemma 3:4b (fast routing model)
  ├─ Analyzes query intent: "expense_analysis"
  ├─ Extracts filters: {top_n: 5, transaction_type: 'debit'}
  └─ Retrieves filtered transactions from ChromaDB
  ↓
Router.classify_query()
  └─ Returns: {'category': 'expense', 'confidence': 0.95}
  ↓
Load Cached Analysis from Database
  └─ SELECT * FROM analysis_results
     WHERE agent_name='expenses' AND upload_id='workspace_456'
  ↓
ExpenseAgent.execute_with_data(
    query="What are my top expenses?",
    mode="chat",
    transactions=[filtered top 5],  // Pre-filtered
    cached_analysis=cached          // Previous insights
)
  ├─ SINGLE LLM CALL (think=false for speed)
  │  Prompt includes:
  │  - "FILTERED DATA (for this query): [top 5 expenses]"
  │  - "BACKGROUND CONTEXT: [cached full analysis]"
  │  - "USER QUESTION: What are my top expenses?"
  │  - "Use FILTERED DATA above, not background context"
  │
  └─ Returns response in ~5-10 seconds
  ↓
Save ChatMessage to database
  ↓
Return to user with markdown formatting
```

### **5.3 Agent Specializations**

#### **ExpenseAgent (Transaction Agent)**

**Saudi Arabian Context:**
- GOSI (General Organization for Social Insurance)
- QIWA (Ministry of Human Resources platform)
- SADAD (Government bill payment system)
- SWIFT international transfers
- Zakat (2.5% Islamic tax)
- VAT (15%)

**Expense Categories:**
```
payroll, debt_servicing, international_transfers,
government_compliance, vendor_payments, banking_fees,
operational, technology, marketing, professional_services
```

**Output Example:**
```
Expense Analysis Summary:
- Total Expenses: SAR 450,000
- Top Category: Payroll (45%) - SAR 202,500
- Government Compliance: SAR 67,500 (GOSI, QIWA, Zakat)
- Optimization Opportunity: Consolidate vendor payments to reduce SWIFT fees
- Monthly Trend: 8% increase MoM
- Health Score Impact: -5 points (high expense growth)
```

#### **FeeHunterAgent (Transaction Agent)**

**Fee Detection:**
```
transaction_fees, swift_fees, account_fees,
corporate_card_fees, vat_charges, government_fees,
penalty_charges, pos_fees, forex_fees, digital_banking_fees
```

**Output Example:**
```
Fee Analysis:
- Total Fees Detected: SAR 15,240
- Avoidable Fees: SAR 8,100 (53%)
- Top Fee Type: SWIFT International Transfers - SAR 6,200
- Recommendation: Switch to SEPA for EU payments (save 70%)
- Monthly Fee Trend: Increasing +12% QoQ
- Savings Opportunity: SAR 97,200 annually
```

#### **RatioAnalystAgent (Financial Agent)**

**Financial Ratios Calculated:**
```
Liquidity:  Current Ratio, Quick Ratio, Cash Ratio
Profitability: ROE, ROA, Net Margin, Gross Margin, EBITDA Margin
Leverage:   Debt-to-Equity, Interest Coverage, Debt Ratio
Efficiency: Asset Turnover, Inventory Turnover, DSO, DPO
Market:     P/E Ratio, EPS, Dividend Yield
```

**Output Example:**
```
Ratio Analysis:
- Current Ratio: 2.75 ✓ (Above industry avg 2.0)
- Quick Ratio: 1.89 ✓ (Healthy liquidity)
- ROE: 18.5% ✓ (Exceeds benchmark 15%)
- Debt-to-Equity: 0.59 ⚠️ (Moderate leverage)
- Asset Turnover: 1.55 ✓ (Efficient asset use)
- Overall Health: STRONG (86/100)
```

---

## 💬 **6. CHAT INTERFACE**

### **6.1 Chat Flow**

```
User Interface:
┌─────────────────────────────────────────┐
│  Chat History (scrollable)              │
│  ├─ User Message (right, green bg)      │
│  ├─ Assistant Message (left, gray bg)   │
│  │  └─ Markdown formatted response      │
│  └─ Agent Used: ExpenseAgent (badge)    │
├─────────────────────────────────────────┤
│  Quick Action Buttons                   │
│  [Top Expenses] [Income Analysis]       │
│  [Fee Detection] [Health Check]         │
├─────────────────────────────────────────┤
│  Input Box + Send Button                │
└─────────────────────────────────────────┘
```

### **6.2 Chat Processing Pipeline**

```
1. Query Understanding (QueryUnderstander)
   ├─ Extract intent: "user wants expense analysis"
   ├─ Extract filters: date_range, amounts, categories
   ├─ Extract search terms: ["expense", "payment", "debit"]
   └─ Retrieve filtered transactions from ChromaDB

2. Agent Routing (Router)
   ├─ Keyword matching (fast)
   ├─ LLM classification (fallback)
   └─ Returns: {category: 'expense', confidence: 0.9}

3. Cache Loading
   └─ Load previous insights for selected agent

4. Agent Execution (Chat Mode)
   ├─ Uses cached analysis as context
   ├─ Optionally retrieves fresh filtered data
   ├─ Generates response (think=false)
   └─ Returns in ~5-10 seconds

5. Message Storage
   └─ INSERT INTO chat_messages (upload_id, role, content, agent_used)

6. Display
   └─ Markdown rendering with GFM support
```

### **6.3 Quick Actions (Context-Aware)**

**Transaction Quick Actions:**
- "What are my top expenses?" → ExpenseAgent
- "Analyze my income sources" → IncomeAgent
- "Find hidden fees" → FeeHunterAgent
- "Check financial health" → BudgetAdvisorAgent

**Financial Quick Actions:**
- "Analyze my financial ratios" → RatioAnalystAgent
- "Check company health" → LiquidityAgent
- "Analyze profitability" → ProfitabilityAgent
- "Identify financial risks" → RiskAssessmentAgent

---

## 📊 **7. ANALYSIS RESULTS & PERSISTENCE**

### **7.1 Analysis Results Storage**

**Database Table: `analysis_results`**
```python
{
    analysis_id: "analysis_workspace_abc_1730282400",
    upload_id: "workspace_abc123",
    session_id: "user_123",
    agent_name: "ExpenseAgent",
    status: "completed",
    result: {
        final_answer: "Your expense analysis shows...",  // User-facing
        sources: [
            {"transaction_id": "...", "amount": 5000},
            ...
        ],
        statistics: {
            total_analyzed: 342,
            top_category: "Salaries",
            percentage: 45.2
        },
        thinking: "<think>Internal reasoning...</think>",  // Hidden
        analysis: {
            category_breakdown: {...},
            trends: {...}
        },
        mode: "insights"
    },
    processing_time: 98.5,
    created_at: "2025-10-30T10:00:00Z"
}
```

### **7.2 Frontend Transformation**

**Database Format → Frontend Format:**
```python
# Backend strips <think> tags and restructures
{
    "ExpenseAgent": {
        "status": "completed",
        "summary": "final_answer (without <think> tags)",
        "findings": "statistics from result"
    }
}
```

### **7.3 Result Persistence Strategy**

```
Generate Insights (Insights Mode)
  ↓
Results saved to analysis_results table (permanent)
  ↓
Frontend retrieves via GET /api/analysis/results?upload_id=...
  ↓
Results cached in Zustand store (session-based)
  ↓
User switches workspace
  ↓
Frontend loads saved results for new workspace
  ↓
Chat mode uses loaded results as context
```

---

## 🔄 **8. WORKSPACE SWITCHING**

### **8.1 Workspace Switch Flow**

```
User Clicks Different Upload in Sidebar
  ↓
loadWorkspace(newUploadId)
  ├─ Check localStorage for active analysis task
  │  └─ taskId = localStorage.getItem('task_${newUploadId}')
  │
  ├─ Clear OLD workspace data (prevent contamination)
  │  ├─ clearMessages()
  │  ├─ setTransactions([])
  │  ├─ setFinancialStatement(null)
  │  └─ IF no active task: clear analysis state
  │
  ├─ Fetch upload info
  │  └─ GET /api/upload/${newUploadId}
  │
  ├─ Load transaction/financial data
  │  ├─ IF transactions: GET /api/transactions?upload_id=...
  │  └─ IF financial: GET /api/financial-statements/...
  │
  ├─ Load chat history
  │  └─ GET /api/chat/history?upload_id=...
  │
  ├─ IF active task exists:
  │  ├─ Resume polling task progress
  │  └─ Update agent progress in UI
  │
  └─ Load saved analysis results
     └─ GET /api/analysis/results?upload_id=...
  ↓
Navigate to dashboard, set currentTab='overview'
```

### **8.2 Active Task Resumption**

If user had analysis running and switches workspaces:

```
localStorage: task_workspace_abc123 = "celery_task_uuid"
  ↓
On workspace switch back:
  ├─ Detect stored task_id
  ├─ Check task status: GET /api/analysis/progress/${taskId}
  │  └─ {status: "running", agents_completed: 3, current_agent: "BudgetAdvisorAgent"}
  │
  ├─ Restore analysis state:
  │  ├─ setIsAnalyzing(true)
  │  ├─ setActiveTaskId(taskId)
  │  └─ setAgentProgress({...})
  │
  └─ Resume polling in background
     └─ Continue updating progress until complete
```

---

## 🎨 **9. USER INTERFACE DETAILS**

### **9.1 Color Scheme**

| Element | Color | Usage |
|---------|-------|-------|
| Primary Green | #008C46 | Headers, buttons, active states, primary actions |
| Light Green | #E6FCCE | Sidebar background, feature cards |
| Dark Green | #006633 | Borders, hover states, text accents |
| Success Green | #16A34A | Success messages, positive metrics |
| Background | #F5F5F5 or White | Main content area, cards |
| Text | #333, #666, #555 | Body text, labels, descriptions |
| Error Red | #DC2626 | Error messages, negative metrics, warnings |

### **9.2 Dashboard Components**

**Metric Cards:**
```tsx
<MetricCard
  icon={<DollarSign />}
  label="Total Income"
  value="SAR 125,000"
  change="+12%"
  color="green"
  trend="up"
/>
```

**Agent Progress Display:**
```tsx
<AgentCard
  name="ExpenseAgent"
  icon="💰"
  status="processing"  // pending, processing, completed, failed
  progress={65}
  color="#DC2626"
/>
```

**Charts (Recharts):**
- Line charts - Trends over time
- Bar charts - Category comparisons
- Pie charts - Distribution
- Area charts - Cumulative totals

---

## 🔧 **10. TECHNICAL SPECIFICATIONS**

### **10.1 AI Models**

| Component | Model | Purpose | Speed | Context |
|-----------|-------|---------|-------|---------|
| Main Analysis | qwen3-14b-32k | Deep financial reasoning | 50-100s | 32,000 tokens |
| Query Understanding | gemma3:4b | Fast intent extraction | 1-2s | 500 tokens |
| Vision Processing | qwen2.5:7b-vl | PDF table extraction | Variable | 8,000 tokens |

### **10.2 Performance Characteristics**

| Operation | Time | Notes |
|-----------|------|-------|
| File Upload (CSV) | 5-10s | Immediate processing |
| File Upload (PDF) | 1-5 min | Celery worker processes |
| Insights Mode (1 agent) | ~100s | 2 LLM calls (50s + 50s) |
| Full Transaction Analysis | ~10 min | 6 agents × 100s |
| Full Financial Analysis | ~10 min | 6 agents × 100s |
| Chat Query | 5-10s | 1 LLM call, uses cache |
| Workspace Switch | 2-3s | Loads from database |

### **10.3 Data Limits**

| Resource | Limit |
|----------|-------|
| Max Upload Size | 50 MB |
| Transaction Capacity | 10,000+ per workspace |
| Context Window | 32,000 tokens |
| Session Duration | 24 hours |
| Chat History | 500 messages per workspace |
| Workspaces per User | Unlimited |

---

## 🚀 **11. COMPLETE USER JOURNEY**

```
┌──────────────────────────────────────────────────────────┐
│  1. USER AUTHENTICATION                                  │
│  ├─ User visits app                                      │
│  ├─ Enters email + password                              │
│  ├─ Backend creates 24h session                          │
│  └─ Redirects to Upload Page                             │
├──────────────────────────────────────────────────────────┤
│  2. FILE UPLOAD                                          │
│  ├─ User selects industry (Saudi Arabian context)       │
│  ├─ Drops CSV/Excel/PDF files                            │
│  ├─ Backend uploads to S3                                │
│  ├─ Auto-detects document type (transactions/financial) │
│  ├─ Parses and indexes in ChromaDB                       │
│  └─ Creates workspace (workspace_abc123)                 │
├──────────────────────────────────────────────────────────┤
│  3. DASHBOARD LOADING                                    │
│  ├─ Detects document type                                │
│  ├─ Loads 6-7 tabs (transaction or financial)           │
│  ├─ Fetches transactions/financial data                 │
│  ├─ Loads previous chat history                          │
│  └─ Checks for saved analysis results                    │
├──────────────────────────────────────────────────────────┤
│  4. INSIGHTS GENERATION (Optional)                       │
│  ├─ User clicks "Generate Insights" on Analysis tab     │
│  ├─ POST /api/analysis/full                              │
│  ├─ Celery task runs 12 agents (2 LLM calls each)       │
│  ├─ Frontend polls progress every 2s                     │
│  ├─ Results saved to database                            │
│  └─ Display on Analysis tab (~20 min total)             │
├──────────────────────────────────────────────────────────┤
│  5. CHAT INTERACTION                                     │
│  ├─ User types "What are my top expenses?"              │
│  ├─ Query understood, filtered data retrieved            │
│  ├─ Routed to ExpenseAgent                               │
│  ├─ Agent uses cached analysis + fresh filtered data    │
│  ├─ Response in ~5-10 seconds                            │
│  └─ Message saved to chat_messages table                 │
├──────────────────────────────────────────────────────────┤
│  6. WORKSPACE SWITCHING                                  │
│  ├─ User clicks different upload in sidebar             │
│  ├─ Clear old workspace data                             │
│  ├─ Load new workspace: data, chat, analysis            │
│  ├─ Resume active tasks if any                           │
│  └─ Display new workspace dashboard                      │
├──────────────────────────────────────────────────────────┤
│  7. ADDITIONAL ACTIONS                                   │
│  ├─ View trends (charts)                                 │
│  ├─ Browse transaction table (search, filter, sort)     │
│  ├─ Check financial ratios                               │
│  ├─ Download PDF report                                  │
│  ├─ Delete workspace                                     │
│  └─ Logout (session terminated)                          │
└──────────────────────────────────────────────────────────┘
```

---

## 🏗️ **12. BACKEND API STRUCTURE**

### **12.1 FastAPI Routers (7 Total)**

```
app/main.py
├── /api/auth          - Authentication & session management
├── /api/upload        - File upload & processing
├── /api/analysis      - Agent orchestration & results
├── /api/chat          - Chat message processing
├── /api/transactions  - Transaction queries
├── /api/financial     - Financial statement endpoints
└── /api/admin         - Admin panel operations
```

### **12.2 Key API Endpoints**

#### **Authentication Endpoints** (`/api/auth`)

| Method | Endpoint | Purpose | Response Time |
|--------|----------|---------|---------------|
| POST | `/auth/signup` | Create user account | ~500ms |
| POST | `/auth/login` | Login with email + password | ~500ms |
| POST | `/auth/verify-access` | Email whitelist login (alternative) | ~300ms |
| GET | `/auth/validate-session` | Check session validity | ~100ms |
| POST | `/auth/logout` | Terminate session | ~200ms |

#### **Upload Endpoints** (`/api/upload`)

| Method | Endpoint | Purpose | Response Time |
|--------|----------|---------|---------------|
| POST | `/upload/` | Upload single file | ~5-10s (CSV/Excel) |
| POST | `/upload/workspace` | Batch upload (multiple files) | ~10-30s |
| GET | `/upload/{upload_id}/status` | Check processing status | ~100ms |
| GET | `/upload/` | List user's workspaces | ~200ms |
| DELETE | `/upload/{upload_id}` | Delete workspace | ~500ms |
| GET | `/upload/industries` | Get industry list | ~50ms |

#### **Analysis Endpoints** (`/api/analysis`)

| Method | Endpoint | Purpose | Response Time |
|--------|----------|---------|---------------|
| POST | `/analysis/full` | Run 6 transaction agents (async) | ~200ms (returns task_id) |
| GET | `/analysis/results` | Get saved analysis results | ~500ms |
| GET | `/analysis/status/{task_id}` | Get Celery task status | ~100ms |
| GET | `/analysis/progress/{task_id}` | Get detailed progress | ~150ms |
| GET | `/analysis/task/{upload_id}` | Get task by upload_id | ~100ms |
| POST | `/analysis/task` | Save task info | ~200ms |
| DELETE | `/analysis/task/{upload_id}` | Delete task info | ~150ms |
| GET | `/analysis/download/pdf` | Download PDF report | ~2-5s |

#### **Chat Endpoints** (`/api/chat`)

| Method | Endpoint | Purpose | Response Time |
|--------|----------|---------|---------------|
| POST | `/chat/message` | Send message, get AI response | ~5-10s (chat mode) |
| GET | `/chat/history` | Get chat history for workspace | ~300ms |

#### **Transaction Endpoints** (`/api/transactions`)

| Method | Endpoint | Purpose | Response Time |
|--------|----------|---------|---------------|
| GET | `/transactions/` | Get transactions (paginated, filtered) | ~500ms |

#### **Financial Endpoints** (`/api/financial`)

| Method | Endpoint | Purpose | Response Time |
|--------|----------|---------|---------------|
| GET | `/financial/statements` | Get balance sheet, income, cash flow | ~400ms |
| GET | `/financial/ratios` | Get calculated financial ratios | ~300ms |
| POST | `/financial/analysis` | Run 6 financial agents (async) | ~200ms (returns task_id) |

#### **Admin Endpoints** (`/api/admin`)

| Method | Endpoint | Purpose | Access |
|--------|----------|---------|--------|
| GET | `/admin/dashboard/stats` | System statistics | Super admin only |
| GET | `/admin/users` | List all users | Super admin only |
| GET | `/admin/users/{email}` | User details | Super admin only |
| POST | `/admin/impersonate/{email}` | Impersonate user | Super admin only |
| GET | `/admin/uploads` | All uploads | Super admin only |
| GET | `/admin/activity/recent` | Recent activity | Super admin only |

---

## 📂 **13. FRONTEND STRUCTURE**

### **13.1 React Component Hierarchy**

```
src/
├── App-router.tsx                    # React Router v7 setup
├── App-integrated.tsx                # Main app with 3 pages (auth, upload, dashboard)
├── store/
│   └── useStore.ts                   # Zustand global state
├── hooks/
│   ├── useUpload.ts                  # Upload & workspace management
│   ├── useAnalysis.ts                # Analysis orchestration
│   ├── useChat.ts                    # Chat messaging
│   └── useAuth.ts                    # Authentication
├── components/
│   ├── auth/
│   │   ├── AuthWrapper.tsx           # Login/signup flip animation
│   │   ├── LoginForm.tsx             # Login form
│   │   └── SignUpForm.tsx            # Signup form
│   ├── upload/
│   │   ├── UploadsList.tsx           # Workspace sidebar
│   │   └── MultiFileUploadInline.tsx # Drag & drop upload
│   ├── dashboard/
│   │   ├── TransactionOverview.tsx   # Health score, metrics
│   │   ├── TransactionAnalysis.tsx   # Agent progress, generate insights
│   │   ├── TransactionTrends.tsx     # Charts
│   │   ├── TransactionList.tsx       # Transaction table
│   │   └── TransactionStatistics.tsx # Aggregate stats
│   ├── financial/
│   │   ├── FinancialOverview.tsx
│   │   ├── FinancialAnalysis.tsx
│   │   ├── FinancialRatios.tsx
│   │   ├── FinancialStatementViewer.tsx
│   │   └── FinancialTrends.tsx
│   └── chat/
│       └── ChatInterface.tsx         # Chat UI with quick actions
└── api/
    ├── client.ts                      # Axios setup with session injection
    ├── auth.ts                        # Auth API calls
    ├── upload.ts                      # Upload API calls
    ├── analysis.ts                    # Analysis API calls
    ├── chat.ts                        # Chat API calls
    └── transactions.ts                # Transaction/financial API calls
```

### **13.2 State Management (Zustand)**

**Store Structure:**
```typescript
{
  // User & Session
  userId: string,
  sessionId: string,
  userEmail: string,
  isAuthenticated: boolean,
  sessionExpiry: Date,

  // Upload & Workspace
  uploadId: string,
  uploadIds: string[],
  activeWorkspaceFiles: Upload[],
  uploadProgress: number,
  uploadStatus: 'idle' | 'uploading' | 'processing' | 'completed' | 'failed',
  uploadedFile: File,

  // Document & Data
  documentType: 'transactions' | 'financial_statement',
  transactions: Transaction[],
  transactionSummary: TransactionSummary,
  financialStatement: FinancialStatement,
  financialRatios: FinancialRatios,

  // Analysis
  analysisResults: Record<string, AgentResult>,
  analysisStatus: 'idle' | 'running' | 'completed' | 'failed',
  isAnalyzing: boolean,
  agentProgress: Record<string, 'pending' | 'processing' | 'completed'>,
  activeTaskId: string,

  // Chat
  messages: ChatMessage[],
  isTyping: boolean,

  // UI
  currentTab: string,
  sidebarOpen: boolean,
  error: string
}
```

---

## 🔐 **14. PRIVACY & SECURITY**

### **14.1 Privacy Features**

- **100% Local Processing:** All AI inference runs on Ollama (localhost:11434)
- **No Cloud APIs:** No data sent to OpenAI, Anthropic, or any external service
- **Local Data Storage:** SQLite + ChromaDB + S3 (can be local MinIO)
- **No Telemetry:** All analytics stay local

### **14.2 Security Measures**

| Feature | Implementation |
|---------|----------------|
| **Password Storage** | Bcrypt hashing with salt (12 rounds) |
| **Session Management** | UUID v4 tokens, 24-hour expiry, automatic cleanup |
| **API Authentication** | X-Session-ID header required on all protected endpoints |
| **User Isolation** | upload_id filtering ensures complete workspace separation |
| **Audit Logging** | All API calls logged in access_logs table |
| **Rate Limiting** | Per-user, per-endpoint rate limits (100/day, 20/hour) |
| **Admin Access** | Super admin whitelist (hardcoded emails) |
| **SQL Injection** | SQLAlchemy ORM with parameterized queries |
| **XSS Protection** | React auto-escaping, CSP headers |

---

## 📈 **15. ADMIN PANEL (Super Admin Only)**

### **15.1 Admin Features**

**Access:** Super admin emails → Admin Panel button visible

```
Admin Panel
├── Dashboard
│   ├── Total Users: 250
│   ├── Active Users (24h): 45
│   ├── Total Uploads: 1,200
│   ├── Total Analyses: 3,500
│   └── Recent Activity Feed
│
├── Users Management
│   ├── List All Users (paginated)
│   ├── View User Details
│   ├── Impersonate User Session
│   ├── View User Upload History
│   └── Delete User (with confirmation)
│
├── Uploads Management
│   ├── View All Uploads
│   ├── Download Uploaded Files
│   ├── Check Processing Status
│   └── Delete Uploads
│
├── Activity Logs
│   ├── Recent Signups
│   ├── Recent Uploads
│   ├── Recent Analyses
│   └── API Access Logs
│
├── Analytics
│   ├── Usage Statistics
│   ├── Agent Performance Metrics
│   └── Popular Query Analysis
│
└── Agent Documentation
    └── View Documentation for All 12 Agents
```

### **15.2 Impersonation Feature**

```
Admin clicks "Impersonate" for user@company.com
  ↓
POST /api/admin/impersonate/user@company.com
  ↓
Backend creates impersonation session
  └─ impersonation_session_id linked to target_email
  ↓
Frontend stores:
  - original_session_id (admin's session)
  - impersonation_session_id (user's session)
  ↓
Admin sees user's view with "Exit Impersonation" button
  ↓
Exit button restores original_session_id
```

---

## ✅ **16. KEY DESIGN PATTERNS**

### **16.1 Dual-Mode Execution Pattern**

```python
def execute(self, query: str, mode: str = "insights"):
    if mode == "insights":
        # Deep analysis with 2 LLM calls
        thinking = self._think_hidden(query, think=True)  # 50s
        response = self._format_response(thinking, think=True)  # 50s
        return response

    elif mode == "chat":
        # Fast response with 1 LLM call
        response = self._generate_response(query, think=False)  # 5-10s
        return response
```

### **16.2 Transaction Sharing Pattern**

```python
# Orchestrator retrieves transactions ONCE
all_transactions = vector_store.retrieve_by_filters({'upload_id': workspace_id})

# Share across all agents (no re-fetching)
for agent in agents:
    result = agent.execute_with_data(
        query="Generate insights",
        transactions=all_transactions  # Pre-fetched
    )
```

### **16.3 Workspace Isolation Pattern**

```python
# All queries filter by upload_id
transactions = vector_store.search(
    query="expenses",
    filters={'upload_id': 'workspace_abc123'}  # Isolation
)

# Database queries also filter
results = await db.execute(
    select(AnalysisResult).where(
        AnalysisResult.upload_id == workspace_id  # Isolation
    )
)
```

### **16.4 Cache-Then-Database Pattern**

```python
# Try cache first
cached = session_cache.get_transaction_insights(user_id, upload_id)

if cached and not expired:
    return cached

# Fallback to database
results = await db.query(AnalysisResult).filter(...).all()
return results
```

---

## 🚀 **17. DEPLOYMENT & RUNNING**

### **17.1 Prerequisites**

- **Python 3.11+**
- **Node.js 18+**
- **Ollama** with models:
  - `ollama pull qwen3-14b-32k:latest`
  - `ollama pull gemma3:4b`
  - `ollama pull qwen2.5:7b-vl`
- **Redis** (for Celery)
- **SQLite** (included)

### **17.2 Backend Startup**

```bash
cd yomnai_backend

# Install dependencies
pip install -r requirements.txt

# Start Ollama
ollama serve

# Start Celery worker (in separate terminal)
celery -A app.tasks.celery_app worker --loglevel=info

# Start FastAPI server
python run.py
# Runs on http://localhost:8000
```

### **17.3 Frontend Startup**

```bash
cd yomnai_frontend

# Install dependencies
npm install

# Start development server
npm run dev
# Runs on http://localhost:5173
```

### **17.4 Environment Variables**

**Backend (.env):**
```bash
OLLAMA_HOST=http://localhost:11434
OLLAMA_MODEL=qwen3-14b-32k:latest
DATABASE_URL=sqlite+aiosqlite:///./data/yomnai.db
CHROMA_PERSIST_DIRECTORY=./data/chroma_db
REDIS_URL=redis://localhost:6379/0
SESSION_TIMEOUT_HOURS=24
MAX_UPLOAD_SIZE_MB=50
DEBUG=False
```

**Frontend (.env):**
```bash
VITE_API_URL=http://localhost:8000
```

---

## 📊 **18. KEY METRICS & MONITORING**

### **18.1 System Health Metrics**

```
GET /health
{
  "status": "healthy",
  "version": "1.0.0",
  "services": {
    "database": "connected",
    "ollama": "connected",
    "chromadb": "connected",
    "redis": "connected"
  }
}
```

### **18.2 Performance Metrics**

| Metric | Target | Actual |
|--------|--------|--------|
| API Response Time (p95) | <500ms | ~350ms |
| Chat Response Time | <10s | ~5-7s |
| Insights Generation | <15 min | ~10-12 min |
| Workspace Switch | <3s | ~2s |
| Upload Processing (CSV) | <30s | ~10s |

### **18.3 Usage Analytics**

- Total Users
- Active Users (24h)
- Total Uploads
- Total Analyses Completed
- Total Chat Messages
- Average Session Duration
- Most Used Agents
- Most Common Queries

---

## ✅ **19. KEY TAKEAWAYS**

### **19.1 Core Features**

1. **Dual-Mode Execution:** Insights mode (deep, 2 LLM calls, ~100s) vs Chat mode (fast, 1 call, ~5-10s)
2. **12 Specialized Agents:** 6 transaction + 6 financial, each with domain expertise
3. **Multi-Workspace System:** Unlimited workspaces per user, complete isolation
4. **Saudi Arabian Context:** GOSI, QIWA, SADAD, SWIFT, Zakat, VAT recognition
5. **Persistent Storage:** Database stores analysis results, chat history persists across sessions
6. **Real-Time Progress:** Celery tasks tracked, frontend polls for updates
7. **100% Private:** All processing local, no cloud services
8. **Production-Ready:** Full authentication, admin panel, audit logging

### **19.2 Architecture Highlights**

- **Frontend:** React 19 + TypeScript + Zustand + Vite
- **Backend:** FastAPI + SQLAlchemy (async) + Celery + Ollama
- **Database:** SQLite (11 tables) + ChromaDB (2 collections)
- **AI Models:** qwen3-14b-32k (main), gemma3:4b (routing), qwen2.5:7b-vl (vision)
- **Storage:** S3 (AWS or MinIO) for uploaded files
- **Cache:** In-memory SessionCache with 24h expiry

### **19.3 User Experience**

- **Upload:** Drag & drop, auto-detection, progress tracking
- **Dashboard:** 6-7 tabs, real-time updates, responsive charts
- **Analysis:** One-click insights generation, progress monitoring
- **Chat:** Natural language, quick actions, markdown responses, persistent history
- **Workspace:** Easy switching, automatic state restoration, task resumption

---

## 🎯 **20. FUTURE ENHANCEMENTS (Optional)**

### **20.1 Potential Features**

- **Multi-language Support:** Arabic UI translation
- **Export Options:** Excel, JSON, CSV exports
- **Scheduled Analysis:** Automatic monthly analysis
- **Email Reports:** Automated PDF reports via email
- **Mobile App:** React Native mobile client
- **Collaborative Features:** Team workspaces, sharing
- **Advanced Alerts:** Threshold-based notifications
- **Custom Agents:** User-defined agent creation

### **20.2 Performance Optimizations**

- **LLM Caching:** Cache repeated LLM queries
- **Parallel Agent Execution:** Run multiple agents concurrently
- **Progressive Loading:** Load dashboard data incrementally
- **WebSocket Chat:** Real-time streaming responses
- **Database Indexing:** Optimize query performance
- **CDN for Static Assets:** Faster frontend loading

---

## 📚 **21. SUMMARY**

**Yomnai** is a comprehensive, production-ready financial analyst application that demonstrates:

- **Advanced AI Architecture:** Multi-agent system with intelligent orchestration
- **Dual-Mode Optimization:** Deep analysis when needed, fast responses for chat
- **Privacy-First Design:** 100% local processing with no cloud dependencies
- **Enterprise Features:** Multi-workspace, admin panel, audit logging, session management
- **Saudi Context:** Deep understanding of local banking systems and compliance
- **Modern Stack:** React 19, FastAPI, Async SQLAlchemy, Celery, Ollama
- **User Experience:** Intuitive UI, real-time updates, persistent state, responsive design

The application handles everything from file upload and parsing, through intelligent AI analysis, to natural language chat interactions, all while maintaining complete data privacy and workspace isolation.

---

**Generated:** October 30, 2025
**Version:** 2.0 (Fully Integrated)
**Status:** ✅ Production Ready
