# AI Software Development Agency

This notebook builds an **AI Software Development Agency** using LangGraph. It takes a software requirement and automatically generates a development plan.

## Project Overview

The system behaves like a team of AI software agents. It analyzes a requirement, classifies the project type, routes it to the correct architect, and produces backend, database, QA, review, and final reports.

## Tech Stack

- Python
- Google Colab
- LangGraph
- LangChain
- Gemini API

## Installation

```python
pip install -U langchain
pip install -U langchain-google-genai
pip install langgraph langchain-google-genai langchain-core
```

## Required API Key

Store your Gemini API key in Google Colab secrets:

```text
GEMINI_API_KEY
```

## State Design

The workflow uses `SoftwareAgencyState` with fields such as:

- `user_requirement`
- `requirement_analysis`
- `project_type`
- `architecture_plan`
- `backend_plan`
- `database_plan`
- `qa_plan`
- `review_report`
- `final_report`

## Agents Used

1. **Requirement Analyzer Agent**
   - Extracts project name, features, users, complexity, and business goal.

2. **Project Classifier Agent**
   - Classifies the project as AI, Web, or Enterprise.

3. **AI Architect Agent**
   - Creates AI-focused architecture for ML, LLM, RAG, or chatbot projects.

4. **Frontend Architect Agent**
   - Creates web-focused architecture for websites, portfolios, and ecommerce apps.

5. **Enterprise Architect Agent**
   - Creates enterprise architecture for ERP, hospital, bank, college, or university systems.

6. **Backend Agent**
   - Designs backend services, APIs, authentication, and server logic.

7. **Database Agent**
   - Designs database schema, entities, relationships, and storage plan.

8. **QA Agent**
   - Creates testing strategy and quality assurance plan.

9. **Reviewer Agent**
   - Reviews all generated plans.

10. **Final Report Agent**
   - Combines everything into one final development report.

## Conditional Routing

The notebook uses conditional edges to route the project:

```text
AI keywords → AI Architect
Website / Ecommerce keywords → Frontend Architect
ERP / Hospital / College keywords → Enterprise Architect
```

## Workflow

```text
User Requirement
    ↓
Requirement Analyzer
    ↓
Project Classifier
    ↓
Conditional Architect Routing
    ↓
Backend Agent
    ↓
Database Agent
    ↓
QA Agent
    ↓
Reviewer Agent
    ↓
Final Report
```

## Example Input

```text
Build an AI interview assistant
```

Other examples:

```text
Build a College ERP
Build an E-commerce Platform
Build a Healthcare Management System
```

## Output

The final output is a complete software development plan including architecture, backend, database, QA, review, and final recommendations.

## Use Cases

- Software planning automation
- LangGraph conditional workflow practice
- Multi-agent system learning
- Project documentation generation
- Hackathon project planning
