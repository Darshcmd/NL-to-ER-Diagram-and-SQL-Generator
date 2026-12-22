
# Multi-Stage NL to ER Diagram and SQL Generator

**A Multi-Stage Question-Driven Framework for Automated Entity-Relationship Modeling and Multi-Dialect SQL Synthesis**  
Developed as part of IEEE-style research work under **Dr. Rishikeshan C. A. (Assistant Professor, School of Computer Science and Engineering, VIT Chennai)**.

Multi-Stage NL to ER Diagram and SQL Generator transforms natural language requirements into Chen-style ER diagrams and SQL DDL statements. The system follows a structured multi-stage pipeline inspired by IEEE research methodology, incorporating ambiguity detection, interactive schema refinement, validation, and multi-dialect SQL generation.

## Live Deployment

Frontend (Vercel):  
https://nl-to-er-diagram-and-sql-generator-icnn9oeac.vercel.app

Backend API (Render):  
https://nl-to-er-diagram-and-sql-generator.onrender.com

## What It Does

- Accepts requirement briefs or uploaded documents as schema context  
- Generates targeted clarifying questions for ambiguous requirements  
- Builds Chen-style ER diagrams from refined schema definitions  
- Supports iterative schema refinement and regeneration  
- Generates SQL for multiple database dialects  
- Performs structural validation and normalization checks  
- Exports validated schema and SQL outputs  
- Supports cloud deployment using Vercel and Render  
- Provides interactive frontend-backend API integration  

![One sentence followed through the pipeline. The words order, payment and shipping select the ecommerce domain. The domain supplies seven entities: address, customer, order, order_item, product, category and payment. The word shipping adds an eighth, shipment. Six relationships join them. In SQL, places becomes a foreign key in orders, and contains becomes the table order_items.](docs/images/sentence-to-sql.png)

*Real output for the example sentence in the input box, run without an API key. Plum marks what the words decide: keywords pick a domain, and the domain brings a fixed set of entities and relationships. Attributes are left out, and the PostgreSQL is an excerpt.*

![One enrollment line split into five values. S001 becomes student_id, CSE201 becomes course_id, Ongoing becomes status, NA becomes a NULL grade, and 2025-06-15 becomes enrolled_at. The two IDs are primary and foreign keys.](docs/images/record-to-row.png)

*Structured academic records take a second path: labelled lines become rows, and NA becomes NULL. This line is from `test_files/test.txt`, parsed as pasted text; uploaded files are cut to 2,000 characters first.*

## Fig. 1(a) At-A-Glance Block Diagram

```mermaid
flowchart LR
    User[User] --> UI[React frontend]
    UI --> Chat[Chat and schema API]
    Chat --> Service[Schema generator]
    Service --> Questions[Clarifying questions]
    Service --> Diagram[Mermaid ER diagram]
    Service --> SQL[SQL DDL]
    Service --> Store[Session store]
    UI --> Review[Validation and export panels]
    Diagram --> Review
    SQL --> Review
````

## Fig. 1(b) Pipeline Block Diagram

```mermaid
flowchart TB
    A[InputPhase] --> B[QuestionsPhase]
    B --> C[MermaidDiagram]
    C --> D[ValidationPanel]
    C --> E[RefinementPhase]
    E --> C
    E --> F[SQLViewer]
```

![The generated Mermaid text has two readers. Line 1 is a comment that holds the whole schema as JSON, and SQL generation and refinement read only that line. The browser draws the other lines as the diagram.](docs/images/mermaid-two-readers.png)

*The Mermaid text for the same sentence. Editing a drawn label does not change the SQL, because the SQL comes from the JSON in line 1.*

## Fig. 1(c) Overall System Block Diagram

```mermaid
flowchart TB
    subgraph Frontend
        InputPhase
        QuestionsPhase
        MermaidDiagram
        RefinementPhase
        ValidationPanel
        SQLViewer
        ChatHistory
    end

    subgraph Backend
        ChatRoutes[backend/app/routes/chat.py]
        FileRoutes[backend/app/routes/files.py]
        SchemaRoutes[backend/app/routes/schema.py]
        Service[backend/app/services/gemini_service.py]
        Sessions[backend/app/services/session_manager.py]
    end

    InputPhase --> ChatRoutes
    QuestionsPhase --> ChatRoutes
    RefinementPhase --> ChatRoutes
    InputPhase --> FileRoutes
    ChatRoutes --> Service
    FileRoutes --> Service
    Service --> Sessions
    Service --> MermaidDiagram
    Service --> SQLViewer
    MermaidDiagram --> ValidationPanel
    SQLViewer --> ChatHistory
```

## Tech Stack

### Frontend

* React.js
* Mermaid.js
* CSS
* Axios

### Backend

* FastAPI
* Pydantic
* Python 3.11
* Gemini API Integration

### Deployment

* Vercel (Frontend)
* Render (Backend)

## Local Setup

### Prerequisites

* Python 3.11+
* Node 18+
* Optional: Docker

### Change the `.env.example` to `.env` file and add GEMINI API KEY

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm start
```

## Production Deployment

### Backend Deployment (Render)

Build Command:

```bash
pip install -r backend/requirements.txt
```

Start Command:

```bash
cd backend && uvicorn main:app --host 0.0.0.0 --port $PORT
```

### Frontend Deployment (Vercel)

Environment Variable:

```env
REACT_APP_API_URL=https://nl-to-er-diagram-and-sql-generator.onrender.com
```

## Environment

Copy `.env.example` to local `.env` files.

### Backend

* GEMINI_API_KEY
* BACKEND_URL
* FRONTEND_URL
* DEBUG

### Frontend

* REACT_APP_API_URL

The system works without an API key. API key usage is optional.

## API Surface

* POST /api/chat/init
* POST /api/chat/confirm-answers
* POST /api/chat/refine
* POST /api/chat/generate-sql
* GET /api/chat/session/{session_id}
* POST /api/files/upload
* POST /api/schema/questions
* POST /api/schema/diagram
* POST /api/schema/sql
* POST /api/schema/refine
* GET /health

## Key Files

* backend/main.py — FastAPI initialization and routing
* backend/app/services/gemini_service.py — ER and SQL generation logic
* frontend/src/components/MainApp.jsx — Application state controller
* frontend/src/components/InputPhase.jsx — Input processing
* frontend/src/components/MermaidDiagram.jsx — ER visualization
* frontend/src/components/SQLViewer.jsx — SQL display

## Documentation

Refer to:

```text
docs/architecture.md
```

for detailed system architecture, pipeline flow, and module explanations.

---

**Authors** <br>
Darsh Soni <br>
Dr. Rishikeshan C. A.<br>
School of Computer Science and Engineering <br>
Vellore Institute of Technology Chennai

---

**IEEE Research Project** <br>
Multi-Stage Question-Driven Framework for Automated <br>
Entity-Relationship Modeling and Multi-Dialect SQL Synthesis
