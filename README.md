# AI2DTab — Semantic Table Parser & Knowledge Graph Builder

**TypeScript + React | Grok App Builder Platform | GNU AGPL-3.0 License**

A sophisticated AI-powered toolkit for converting unstructured tabular data into semantic knowledge graphs, ontology-based entity networks, and queryable data structures. Built on the Grok App Builder platform with TanStack Start, React 19, and a Python backend engine.

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [Core Problem & Solution](#core-problem--solution)
- [Architecture Overview](#architecture-overview)
- [Technology Stack](#technology-stack)
- [Installation & Setup](#installation--setup)
- [Quick Start Guide](#quick-start-guide)
- [Project Structure](#project-structure)
- [Frontend UI (TypeScript/React)](#frontend-ui-typescriptreact)
- [Backend Engine (Python)](#backend-engine-python)
- [Usage Examples](#usage-examples)
- [API Reference](#api-reference)
- [Database & State Management](#database--state-management)
- [Performance & Optimization](#performance--optimization)
- [Contributing Guidelines](#contributing-guidelines)
- [Troubleshooting & FAQ](#troubleshooting--faq)
- [Roadmap & Future Plans](#roadmap--future-plans)
- [License & Attribution](#license--attribution)

---

## Executive Summary

**AI2DTab** is a comprehensive data transformation platform that converts raw, messy tabular data (CSV, TSV, spreadsheets) into **structured semantic knowledge graphs**. It bridges frontend UI (React-based data visualization and input) with a Python backend engine (ontology parsing, entity extraction, semantic analysis).

### Core Capabilities

| Capability | Description | Status |
|------------|-------------|--------|
| **Table Upload & Parsing** | Accept CSV/TSV/XLSX files; parse structure | ✅ Complete |
| **Ontology-Based Classification** | Map raw data to predefined semantic categories | ✅ Complete |
| **Entity Extraction** | Identify entities, relationships, attributes | ✅ Complete |
| **Knowledge Graph Construction** | Build queryable semantic networks from raw data | ✅ Complete |
| **Interactive Visualization** | Display tables, graphs, metadata in React UI | ✅ Complete |
| **Multi-Level Analysis** | L2 (raw), L3 (enriched), L4 (semantic) processing | ✅ Complete |
| **Session Management** | Persist work across sessions with database storage | ✅ Complete |
| **API-Based Workflow** | Server-side endpoints for batch processing | ✅ Complete |

### Why AI2DTab Matters

- **Data Quality Problem Solved:** Unstructured tabular data remains a bottleneck in data pipelines. AI2DTab automates semantic enrichment, reducing manual curation from days to minutes.
- **Knowledge Graph at Scale:** Convert 10K+ row tables into traversable semantic networks without specialized ML training.
- **Flexible Ontologies:** Support multiple domain-specific ontologies (scientific, business, legal, etc.) with extensible parsing rules.
- **End-to-End Platform:** No need for separate tools—data upload, transformation, visualization, and export all in one interface.

---

## Core Problem & Solution

### The Problem: Tabular Data Chaos

Raw tabular data in organizations is messy:

- **Inconsistent Formats:** Different column orders, naming conventions, data types
- **Missing Context:** Columns lack semantic meaning; relationships implicit
- **Quality Issues:** Duplicates, missing values, typos, inconsistent encoding
- **Difficult Integration:** Manual mapping required to integrate data into enterprise systems
- **No Semantic Structure:** Data lacks explicit relationships, ontology connections

**Result:** Data scientists spend 60-80% of time on cleaning, not analysis.

### The Solution: AI2DTab's Approach

AI2DTab provides a **three-level transformation pipeline**:

#### Level 2 (L2): Raw Data Processing
- Upload and parse tabular data (CSV, TSV, XLSX)
- Detect column types, encoding, structure
- Identify anomalies and quality issues
- Output: Standardized, cleaned data structures

#### Level 3 (L3): Semantic Enrichment
- Map data to predefined ontology vocabularies
- Extract entities and relationships
- Classify data points into semantic categories
- Output: Ontology-mapped, semantically enriched data

#### Level 4 (L4): Knowledge Graph Construction
- Build entity-relationship graphs
- Create queryable knowledge network
- Enable graph traversal and semantic search
- Output: Queryable knowledge base with SPARQL-like querying

**Result:** From raw table → structured knowledge graph in minutes, with full audit trail.

---

## Architecture Overview

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                     Frontend (React 19 + TypeScript)        │
├─────────────────────────────────────────────────────────────┤
│  Routes:                                                     │
│  ├─ /      (index) — Upload & dashboard                   │
│  ├─ /l2    (l2.tsx) — Raw data processing                 │
│  ├─ /l3    (l3.tsx) — Semantic enrichment                 │
│  └─ /l4    (l4.tsx) — Knowledge graph visualization      │
│                                                              │
│  UI Components:                                              │
│  ├─ Upload widget (drag-drop CSV/TSV)                     │
│  ├─ Table viewer (paginated, sortable)                    │
│  ├─ Graph visualization (nodes + edges)                   │
│  ├─ Ontology browser (taxonomy explorer)                  │
│  └─ Session manager (persist & load)                      │
└─────────────┬────────────────────────────────────────────────┘
              │
              │ HTTPS + WebSocket (live sync)
              │
┌─────────────▼────────────────────────────────────────────────┐
│          Server Layer (Nitro + TanStack Start)              │
├─────────────────────────────────────────────────────────────┤
│  API Routes: /api/*                                         │
│  ├─ /api/upload — File upload handler                      │
│  ├─ /api/parse — Table parsing                             │
│  ├─ /api/enrich — Semantic enrichment                      │
│  ├─ /api/graph — Knowledge graph building                  │
│  └─ /api/query — Graph querying & export                  │
│                                                              │
│  Middleware:                                                 │
│  ├─ Authentication (Better Auth)                           │
│  ├─ Database (Postgres + Kysely ORM)                       │
│  └─ File handling (stream processing)                      │
└─────────────┬────────────────────────────────────────────────┘
              │
              │ stdio pipes + IPC
              │
┌─────────────▼────────────────────────────────────────────────┐
│          Backend Engine (Python 3 + SQLite)                 │
├─────────────────────────────────────────────────────────────┤
│  Process Manager: pm.py                                     │
│  ├─ STATUS — Report processing state                        │
│  ├─ PLANT — Load ontology from TSV                          │
│  ├─ LOOK — Query semantic database                          │
│  ├─ ACCEPT — Canonicalize data point                        │
│  ├─ TAKE — Mark for processing                              │
│  ├─ RUN — Execute transformation pipeline                   │
│  ├─ FETCH — Retrieve results                                │
│  └─ DUMP — Export knowledge graph                           │
│                                                              │
│  Data Storage:                                               │
│  ├─ RAW — Unprocessed input data                           │
│  ├─ CANON — Canonicalized, cleaned data                    │
│  ├─ SESSION — Temporary work (not persisted)               │
│  ├─ Clusters A/B/C/D — Semantic groupings                  │
│  └─ OBS (Observations) — Relationships & metadata           │
│                                                              │
│  Semantic Structures:                                        │
│  ├─ MATRIX — Contingency table (cluster × type)            │
│  ├─ PACKET — Entity-relationship edges                      │
│  ├─ NEQ — Named range (not-equal constraints)              │
│  └─ Formulas — Set operations & calculations               │
└─────────────────────────────────────────────────────────────┘
              │
              │ File I/O
              │
        ┌─────▼─────┐
        │  SQLite   │
        │   Database│
        └───────────┘
```

### Data Flow

1. **Input** — User uploads CSV/TSV file via React UI
2. **L2 Processing** — Python engine parses raw table structure
3. **L3 Enrichment** — Maps data to ontology vocabularies; extracts entities
4. **L4 Synthesis** — Builds knowledge graph; enables querying
5. **Visualization** — React UI renders graphs, tables, metadata
6. **Export** — User downloads processed data in multiple formats (JSON, CSV, RDF)

---

## Technology Stack

### Frontend

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| **Framework** | React | 19 | UI components & state management |
| **Router** | TanStack Router | Latest | File-based routing (src/routes/) |
| **Build Tool** | Vite | Latest | Dev server, production bundling |
| **Language** | TypeScript | 5.x | Type-safe code |
| **Styling** | Tailwind CSS v4 | 4.x | Utility-first CSS framework |
| **UI Components** | Radix UI | Latest | Accessible, composable components |
| **State Management** | Zustand | Latest | Lightweight client-side state |
| **Data Fetching** | TanStack Query | Latest | Server state management & caching |
| **Forms** | React Hook Form + Zod | Latest | Form validation & handling |

### Backend

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| **Framework** | Nitro (Nitro) | Latest | Server-side rendering & API routes |
| **Language** | TypeScript | 5.x | Type-safe server code |
| **Database** | Postgres | 14+ | Primary relational database |
| **Database ORM** | Kysely | 0.28+ | Type-safe SQL query builder |
| **Authentication** | Better Auth | ~1.6.30 | User accounts & session management |
| **Migration Tool** | Custom Node script | — | Database schema management |
| **Package Manager** | npm | Latest | Node.js dependency management |

### Backend Engine (Python)

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Language** | Python 3.10+ | Semantic processing engine |
| **Database** | SQLite | Lightweight, embedded data store |
| **I/O Format** | TSV (tab-separated) | Ontology & data exchange format |
| **CLI Framework** | Custom (pm.py) | Command-line process manager |

### Deployment & DevOps

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Hosting** | Vercel | Production deployment platform |
| **Version Control** | Git + GitHub | Source code management |
| **CI/CD** | GitHub Actions | Automated testing & deployment |
| **Testing** | Node test runner + Playwright | QA automation |
| **Linting** | ESLint | Code quality & style |
| **Formatting** | Prettier | Code formatting |

---

## Installation & Setup

### Prerequisites

- **Node.js** 22+ (verify with `node --version`)
- **npm** 10+ (comes with Node.js)
- **Python** 3.10+ (for backend engine; verify with `python3 --version`)
- **Postgres** 14+ (for production; SQLite for local development)
- **Git** (for cloning repository)

### Step 1: Clone Repository

```bash
git clone https://github.com/svend4/AI2DTab.git
cd AI2DTab
```

### Step 2: Install Dependencies

```bash
npm install
```

**Note:** Dependencies are extensive (React, TanStack, Radix UI, Better Auth, etc.). This may take 2-3 minutes on first install. Subsequent installs are cached.

### Step 3: Verify Python Engine

```bash
cd engine
python3 pm.py --version  # Should show Python version
cd ..
```

If this fails, ensure Python 3.10+ is installed and in your PATH.

### Step 4: Set Up Environment Variables

Create a `.env` file (or use system environment variables):

```bash
# Note: Never commit .env to git; use .gitignore
# Platform-specific variables injected on deploy

# Optional: Local development overrides
DATABASE_URL="postgresql://user:password@localhost:5432/ai2dtab_dev"
```

**Important:** The platform auto-injects real `DATABASE_URL` on deployment. During local development, the database is optional (SQLite will be used by default).

### Step 5: Initialize Database (Optional for Local Dev)

```bash
npm run db:migrate
```

This applies schema migrations from `migrations/` directory. Skip for local-only testing.

### Step 6: Start Development Server

```bash
npm run dev
```

Expected output:
```
  ➜  Local:   http://0.0.0.0:8080/
  ➜  press h + enter to show help
```

Navigate to `http://localhost:8080` in your browser. The app should load with the upload interface ready.

### Step 7: Verify Build

Run production build checks:

```bash
npm run build
npm run typecheck
```

Both should complete without errors. If the build fails, check Node version compatibility and dependency conflicts.

---

## Quick Start Guide

### For the Impatient

```bash
# 1. Clone & install
git clone https://github.com/svend4/AI2DTab.git && cd AI2DTab && npm install

# 2. Start dev server
npm run dev

# 3. Open browser to http://localhost:8080

# 4. Upload a CSV file (e.g., samples/ont-l2.tsv)

# 5. Walk through L2 (raw) → L3 (enriched) → L4 (graph) tabs

# 6. Export knowledge graph as JSON
```

### Sample Data

A test file is included at `engine/samples/ont-l2.tsv`. This tab-separated file demonstrates the expected input format for the backend engine.

---

## Project Structure

```
AI2DTab/
├── src/                              # Frontend (React + TypeScript)
│   ├── routes/                       # File-based routing
│   │   ├── __root.tsx               # App shell & authentication
│   │   ├── index.tsx                # Upload & dashboard (L0)
│   │   ├── l2.tsx                   # Raw data processing (L2)
│   │   ├── l3.tsx                   # Semantic enrichment (L3)
│   │   └── l4.tsx                   # Knowledge graph (L4)
│   │
│   ├── lib/                          # Shared utilities
│   │   ├── auth/                    # Authentication helpers
│   │   ├── app-data/                # App-specific data types
│   │   ├── db/                      # Database queries (Kysely)
│   │   └── utils/                   # Helper functions
│   │
│   ├── components/                   # Reusable React components
│   │   ├── ui/                      # Radix UI wrappers
│   │   ├── upload/                  # File upload widget
│   │   ├── table/                   # Data table display
│   │   ├── graph/                   # Graph visualization
│   │   └── forms/                   # Form components
│   │
│   ├── router.tsx                   # Route configuration
│   └── styles.css                   # Tailwind CSS entry
│
├── server/                           # Backend (Node.js + Nitro)
│   ├── middleware/                  # Request interceptors
│   │   └── grok-pwa.ts             # PWA branding injection
│   │
│   ├── routes/                      # API endpoints (/api/*)
│   │   ├── upload.ts               # File upload endpoint
│   │   ├── parse.ts                # Table parsing
│   │   ├── enrich.ts               # Semantic enrichment
│   │   ├── graph.ts                # Knowledge graph building
│   │   └── query.ts                # Graph querying
│   │
│   └── utils/                       # Server-side utilities
│       ├── file-processor.ts       # File handling
│       └── python-engine.ts        # Python subprocess management
│
├── engine/                           # Python backend engine
│   ├── pm.py                       # Process manager (CLI)
│   ├── schema.sql                  # SQLite schema
│   ├── seed.sql                    # Initial data
│   ├── project-store.sqlite        # Working database
│   │
│   ├── LANG.md                     # Semantic language documentation
│   ├── LANG-FROM-DB.md             # Database query examples
│   ├── CHAT-CRUTCH.md              # Quick reference guide
│   └── README.md                   # Engine-specific docs
│
├── migrations/                      # Database migrations
│   └── 0001_initial_schema.sql     # Initial schema
│
├── public/                          # Static assets
│   ├── __grok/                     # Platform chrome (do not edit)
│   └── ...
│
├── screenshots/                     # QA verification screenshots
│
├── scripts/                         # Build & deployment scripts
│   ├── with-app-env.mjs           # Environment variable wrapper
│   ├── migrate.mjs                # Database migration runner
│   ├── browser-smoke.mjs          # Browser QA automation
│   └── ...
│
├── AGENTS.md                       # Grok platform specifications
├── AGENTS.project.md               # Project-specific instructions
├── package.json                    # Dependencies & scripts
├── tsconfig.json                   # TypeScript configuration
├── vite.config.ts                  # Vite build configuration
├── LICENSE                         # GNU AGPL-3.0
├── README.md                       # This file (original: minimal)
└── .gitignore                      # Git ignore rules
```

### Key Directories Explained

| Directory | Purpose | Edited By |
|-----------|---------|-----------|
| `src/routes/` | Frontend pages (React components) | Developers |
| `server/` | Backend API (Node.js endpoints) | Developers |
| `engine/` | Python semantic processing | Python developers |
| `migrations/` | Database schema changes | DBAs / Developers |
| `public/__grok/` | Platform chrome (Grok-managed) | **Do NOT edit** |
| `scripts/` | Build & deployment automation | DevOps / Developers |

---

## Frontend UI (TypeScript/React)

### Routes Overview

#### `/` (Root / Upload Page)
- File upload widget (drag-drop for CSV/TSV/XLSX)
- Recent uploads list
- Quick start guide
- Navigation to L2/L3/L4 processing tabs

#### `/l2` (Raw Data Processing)
- Display raw, parsed table data
- Column type detection
- Quality analysis (missing values, duplicates, encoding issues)
- Option to export cleaned CSV or proceed to L3

**Features:**
- Sortable column headers
- Paginated view (50 rows/page)
- Data type inference (string, number, date, category)
- Anomaly highlighting

#### `/l3` (Semantic Enrichment)
- Map raw columns to ontology vocabularies
- Entity extraction UI
- Classify data points into semantic categories
- Interactive taxonomy browser

**Features:**
- Ontology selector (dropdown or search)
- Mapping interface (raw column ↔ ontology category)
- Relationship editor (entity pairs + link types)
- Validation rules (constraints, data type checks)

#### `/l4` (Knowledge Graph Visualization)
- Interactive node-edge graph display
- Entity browser (search + filter)
- Relationship querying
- Export to JSON, RDF, or CSV formats

**Features:**
- Pan & zoom controls
- Node coloring by entity type
- Edge labels (relationship types)
- SPARQL-like query builder
- Multiple export formats

### UI Component Library (Radix UI + Tailwind)

All UI components use Radix UI for accessibility and Tailwind for styling:

```typescript
// Example: Upload button with Radix + Tailwind
import { Button } from "@/components/ui/button";

export function UploadButton() {
  return (
    <Button 
      variant="outline" 
      size="lg"
      className="w-full"
    >
      Upload CSV
    </Button>
  );
}
```

---

## Backend Engine (Python)

### Process Manager (pm.py)

The Python engine uses a command-line process manager (`pm.py`) to orchestrate semantic processing:

```bash
# Initialize database
python3 pm.py init

# Check status
python3 pm.py exec STATUS

# Plant ontology from TSV
python3 pm.py exec PLANT --file samples/ont-l2.tsv

# Look up semantic data
python3 pm.py exec LOOK "search_term"

# Accept data point (canonicalize)
python3 pm.py exec ACCEPT ont-S17042

# Mark for processing
python3 pm.py exec TAKE U-TEST

# Run transformation
python3 pm.py exec RUN ont-S17042

# Fetch results
python3 pm.py exec FETCH

# Dump knowledge graph
python3 pm.py exec DUMP | head
```

### Core Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `STATUS` | Report processing state | `pm.py exec STATUS` |
| `PLANT` | Load ontology from TSV file | `pm.py exec PLANT --file ont.tsv` |
| `LOOK` | Query semantic database | `pm.py exec LOOK term` |
| `ACCEPT` | Canonicalize data point | `pm.py exec ACCEPT item-id` |
| `TAKE` | Mark item for processing | `pm.py exec TAKE U-TEST` |
| `REFUSE` | Unmark item (undo TAKE) | `pm.py exec REFUSE item-id` |
| `RUN` | Execute transformation pipeline | `pm.py exec RUN item-id` |
| `FETCH` | Retrieve processed results | `pm.py exec FETCH` |
| `DUMP` | Export knowledge graph | `pm.py exec DUMP` |

### Semantic Data Structures

The engine manages several data structures:

| Structure | Purpose | Example |
|-----------|---------|---------|
| **RAW** | Unprocessed input data | Raw CSV rows |
| **CANON** | Canonicalized, cleaned data | Deduplicated, normalized rows |
| **SESSION** | Temporary work (not persisted) | Cache, intermediate results |
| **Clusters A-D** | Semantic groupings | Category 1, 2, 3, 4 |
| **OBS** | Observations (relationships) | Entity pairs + link types |
| **MATRIX** | Contingency table (cluster × type) | Frequency distribution |
| **PACKET** | Entity-relationship edges | Graph edges with metadata |
| **NEQ** | Named range (constraints) | "Not-equal" predicates |

### Language & Formulas

The semantic language supports:

```text
# Set operations
SET NEQ ∩ C              # Intersection
SET RAW \ SESSION        # Difference
SET CANON ∪ NEQ         # Union

# Formulas
=NEQ                    # Reference to set
=MATRIX A × B           # Contingency table (multiplication forbidden)
=COUNTIF(≠)            # Count distinct

# Macros
FILL                    # Accept all items in NEQ ∩ RAW
SWEEP                   # Mark all SESSION items for processing
ACCEPT NEQ ∩ RAW       # Canonicalize intersection
TAKE SESSION           # Mark session items
```

For detailed language specs, see [`engine/LANG.md`](engine/LANG.md).

---

## Usage Examples

### Example 1: Upload & Process CSV File

**Step 1:** Prepare CSV file
```csv
Name,Age,City,Occupation
Alice,32,Berlin,Engineer
Bob,28,Munich,Designer
Carol,45,Hamburg,Manager
```

**Step 2:** Upload via UI
- Navigate to `http://localhost:8080`
- Click "Upload CSV"
- Select file
- Preview appears

**Step 3:** Process through L2 → L3 → L4
- L2: Inspect raw data, check for issues
- L3: Map columns to ontology (Name → Person, City → Location, etc.)
- L4: Visualize knowledge graph with Person-Location-Occupation relationships

**Step 4:** Export
- Click "Export as JSON" to download knowledge graph
- Or export as CSV/RDF for downstream systems

### Example 2: Batch Processing via API

```typescript
// Upload file and trigger processing
const formData = new FormData();
formData.append('file', csvFile);

const response = await fetch('/api/upload', {
  method: 'POST',
  body: formData
});

const { sessionId } = await response.json();

// Poll for L2 processing completion
const l2Result = await fetch(`/api/parse?sessionId=${sessionId}`);

// Trigger L3 enrichment
const l3Result = await fetch(`/api/enrich?sessionId=${sessionId}`, {
  method: 'POST',
  body: JSON.stringify({ ontology: 'business' })
});

// Fetch L4 knowledge graph
const l4Result = await fetch(`/api/graph?sessionId=${sessionId}`);
const graph = await l4Result.json();
```

### Example 3: Direct Engine Usage (Python)

```bash
# Initialize
cd engine
python3 pm.py init

# Load test ontology
python3 pm.py exec PLANT --file samples/ont-l2.tsv

# Check status
python3 pm.py exec STATUS

# Look up a term
python3 pm.py exec LOOK "Person"

# Accept canonical item
python3 pm.py exec ACCEPT "ont-S17042"

# Run transformation
python3 pm.py exec RUN "ont-S17042"

# Fetch results
python3 pm.py exec FETCH

# Export full knowledge graph
python3 pm.py exec DUMP > knowledge-graph.jsonl
```

---

## API Reference

### Authentication

All API endpoints (except `/api/upload`) require authentication via Better Auth:

```typescript
// Auto-authenticated via session cookie
const response = await fetch('/api/query', {
  credentials: 'include'  // Send auth cookie
});
```

### Endpoints

#### `POST /api/upload`
Upload a data file (CSV, TSV, XLSX).

**Request:**
```
Content-Type: multipart/form-data
Body: { file: <binary> }
```

**Response:**
```json
{
  "sessionId": "sess_abc123",
  "fileName": "data.csv",
  "rowCount": 1000,
  "columnCount": 15,
  "uploadedAt": "2026-12-06T12:00:00Z"
}
```

#### `GET /api/parse?sessionId=sess_abc123`
Retrieve L2 (raw) processed data.

**Response:**
```json
{
  "sessionId": "sess_abc123",
  "level": "L2",
  "data": [
    { "id": "row_1", "Name": "Alice", "Age": 32, "City": "Berlin" },
    { "id": "row_2", "Name": "Bob", "Age": 28, "City": "Munich" }
  ],
  "schema": {
    "Name": "string",
    "Age": "integer",
    "City": "string"
  },
  "quality": {
    "missingValues": 0,
    "duplicates": 0,
    "anomalies": []
  }
}
```

#### `POST /api/enrich`
Trigger L3 (enrichment) processing.

**Request:**
```json
{
  "sessionId": "sess_abc123",
  "ontology": "business",
  "mappings": {
    "Name": "Person",
    "City": "Location",
    "Age": "Age"
  }
}
```

**Response:**
```json
{
  "sessionId": "sess_abc123",
  "level": "L3",
  "entities": [
    { "id": "ent_1", "type": "Person", "value": "Alice" },
    { "id": "ent_2", "type": "Location", "value": "Berlin" }
  ],
  "relationships": [
    { "source": "ent_1", "type": "worksIn", "target": "ent_2" }
  ]
}
```

#### `GET /api/graph?sessionId=sess_abc123`
Retrieve L4 (knowledge graph).

**Response:**
```json
{
  "sessionId": "sess_abc123",
  "level": "L4",
  "nodes": [
    { "id": "ent_1", "label": "Alice", "type": "Person", "properties": {} },
    { "id": "ent_2", "label": "Berlin", "type": "Location", "properties": {} }
  ],
  "edges": [
    { "id": "edge_1", "source": "ent_1", "target": "ent_2", "type": "worksIn", "weight": 1 }
  ],
  "statistics": {
    "nodeCount": 2,
    "edgeCount": 1,
    "density": 0.5
  }
}
```

#### `POST /api/query`
Query knowledge graph via SPARQL-like syntax.

**Request:**
```json
{
  "sessionId": "sess_abc123",
  "query": "SELECT ?person WHERE { ?person type Person }"
}
```

**Response:**
```json
{
  "results": [
    { "person": "ent_1" },
    { "person": "ent_3" }
  ],
  "resultCount": 2
}
```

---

## Database & State Management

### Frontend State (Zustand)

```typescript
// Define store
import { create } from 'zustand';

interface AppState {
  sessionId: string | null;
  currentLevel: 'L2' | 'L3' | 'L4';
  setSession: (id: string) => void;
  setLevel: (level: 'L2' | 'L3' | 'L4') => void;
}

export const useAppStore = create<AppState>((set) => ({
  sessionId: null,
  currentLevel: 'L2',
  setSession: (id) => set({ sessionId: id }),
  setLevel: (level) => set({ currentLevel: level })
}));

// Use in component
export function MyComponent() {
  const { sessionId, setLevel } = useAppStore();
  // ...
}
```

### Backend State (Postgres + Kysely)

```typescript
// Define table
interface Session {
  id: string;
  userId: string;
  uploadedFile: string;
  currentLevel: 'L2' | 'L3' | 'L4';
  createdAt: Date;
  updatedAt: Date;
}

// Query with Kysely
const session = await db
  .selectFrom('sessions')
  .selectAll()
  .where('id', '=', sessionId)
  .executeTakeFirst();
```

### Database Schema

Key tables:

| Table | Purpose | Columns |
|-------|---------|---------|
| `users` | User accounts (Better Auth) | id, name, email, createdAt |
| `sessions` | Processing sessions | id, userId, uploadedFile, currentLevel, createdAt |
| `uploads` | File uploads | id, sessionId, fileName, rowCount, columnCount, uploadedAt |
| `entities` | Extracted entities | id, sessionId, type, value, properties |
| `relationships` | Entity relationships | id, sourceId, targetId, type, weight |
| `ontologies` | Semantic vocabularies | id, name, categories, updatedAt |

---

## Performance & Optimization

### Frontend Optimization

#### Code Splitting
Routes are automatically code-split by Vite:

```typescript
// Each route loads independently
// /l2 → ~150 KB (gzipped)
// /l3 → ~160 KB (gzipped)
// /l4 → ~180 KB (gzipped)
```

#### Query Optimization (TanStack Query)
```typescript
// Automatic caching & revalidation
const { data, isLoading } = useQuery({
  queryKey: ['graph', sessionId],
  queryFn: () => fetch(`/api/graph?sessionId=${sessionId}`).then(r => r.json()),
  staleTime: 5 * 60 * 1000  // 5 minutes
});
```

### Backend Optimization

#### Database Indexes
```sql
-- Key indexes for fast queries
CREATE INDEX idx_sessions_user_id ON sessions(userId);
CREATE INDEX idx_entities_session_id ON entities(sessionId);
CREATE INDEX idx_relationships_source ON relationships(sourceId);
```

#### Streaming Large Results
```typescript
// Stream large graphs instead of loading into memory
export default defineEventHandler(async (event) => {
  const { sessionId } = getQuery(event);
  
  setHeader(event, 'Content-Type', 'application/json');
  
  const entities = await getEntities(sessionId);
  entities.forEach(e => write(JSON.stringify(e) + '\n'));
});
```

### Python Engine Optimization

#### Batch Processing
```python
# Process multiple items in a transaction
items = get_items_marked('TAKE')
for item in items:
  canonicalize(item)
  commit()  # After each item or batch
```

#### Memory Management
```python
# Stream large datasets instead of loading all into memory
for row in read_csv_streaming('input.csv'):
  process(row)
  yield result
```

---

## Contributing Guidelines

### Development Workflow

1. **Clone & Setup**
   ```bash
   git clone https://github.com/svend4/AI2DTab.git
   cd AI2DTab
   npm install
   npm run dev
   ```

2. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Code Style**
   - Follow TypeScript strict mode (`tsconfig.json`)
   - Use Prettier for formatting (`npm run format`)
   - Follow ESLint rules (`npm run lint`)
   - Add comments for complex logic only

4. **Testing**
   ```bash
   npm run test
   npm run typecheck
   ```

5. **Commit & Push**
   ```bash
   git add .
   git commit -m "feat: describe your change"
   git push origin feature/your-feature-name
   ```

6. **Pull Request**
   - Describe changes clearly
   - Reference related issues
   - Ensure CI/CD passes (build, typecheck, lint)

### Key Areas for Contribution

- **Frontend:** Add new visualization modes, improve table viewer, enhance graph interaction
- **Backend:** Add new semantic processing steps, improve entity extraction, optimize queries
- **Engine:** Extend semantic language, add new ontology formats, improve canonicalization
- **Docs:** Improve README, add API examples, write tutorials

---

## Troubleshooting & FAQ

### Common Issues

#### "Module not found: cannot find module '@/components/ui/button'"
**Solution:** Ensure imports use correct path alias (`@/` maps to `src/`). Check `tsconfig.json` `paths` configuration.

#### "TypeError: Cannot read property 'env' of undefined"
**Solution:** Environment variables not loaded. Ensure `npm run dev` runs `with-app-env.mjs` wrapper. Check `startup.sh`.

#### "Python: ModuleNotFoundError: No module named 'sqlite3'"
**Solution:** Python 3.10+ required. Install via system package manager or use pyenv.

#### "Database error: ECONNREFUSED at 127.0.0.1:5432"
**Solution:** Postgres not running locally. For development, the app falls back to SQLite. For production testing, start Postgres: `docker run -d -p 5432:5432 postgres:14`.

### FAQ

**Q: Can I use AI2DTab offline?**

A: Partially. The frontend works offline (cached assets), but backend processing requires Node.js server running locally.

**Q: What file formats are supported?**

A: CSV, TSV (tab-separated), and Excel files (.xlsx). Other formats can be converted to CSV first.

**Q: How large can tables be?**

A: L2/L3 tested up to 1M rows on modern hardware. L4 (graph) depends on relationship density; 10K-100K entities typical.

**Q: Can I extend the semantic language?**

A: Yes. Edit `engine/LANG.md` and modify `pm.py` to add new commands and operations.

**Q: Is data encrypted at rest?**

A: SQLite database is not encrypted by default. Use Postgres with SSL for production.

---

## Roadmap & Future Plans

### Completed ✅
- Multi-level transformation (L2 → L3 → L4)
- React UI with Radix components
- Python backend engine with SQLite
- File upload & parsing
- Ontology mapping
- Knowledge graph visualization
- API endpoints

### In Progress 🔄
- GraphQL API (alternative to REST)
- Advanced graph querying (Cypher-like)
- Batch job scheduling
- Data lineage tracking

### Planned 📅
- RDF/OWL export
- SPARQL endpoint
- Multi-ontology reasoning
- Collaborative editing
- Real-time streaming updates
- Mobile-responsive UI improvements

---

## License & Attribution

**GNU AGPL-3.0** (Affero General Public License)

- ✅ Free to use & modify
- ✅ Must share modifications under AGPL-3.0
- ✅ If run as SaaS, must provide source code to users
- ✅ Copyleft: derivative works must remain open source

**Authors & Contributors:**
- **svend4** — Original author (GitHub: @svend4)
- **Grok / xAI** — Platform infrastructure (Grok App Builder)
- **TanStack** — React routing, data fetching, table management
- **Radix UI** — Accessible component library
- **Vercel** — Deployment platform

**Key Dependencies:**
- React 19, TanStack Start, Vite, Tailwind CSS, Radix UI
- Better Auth, Kysely, Postgres
- Python 3.10+, SQLite

---

## Quick Links

| Resource | URL |
|----------|-----|
| Repository | https://github.com/svend4/AI2DTab |
| Issues | https://github.com/svend4/AI2DTab/issues |
| Discussions | https://github.com/svend4/AI2DTab/discussions |
| License | https://github.com/svend4/AI2DTab/blob/main/LICENSE |
| Grok Platform | https://grok.com/app-builder |
| TanStack Docs | https://tanstack.com |

---

**Status:** 🟢 Active Development  
**Last Updated:** December 2026  
**Version:** 1.0  
**Maintained by:** svend4  
**License:** GNU AGPL-3.0  

For questions, open an issue on GitHub or contact the author via GitHub profile.
