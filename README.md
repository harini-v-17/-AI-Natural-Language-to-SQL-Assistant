AI-Powered Natural Language-to-SQL Assistant

Ask Questions in Natural Language. Get Database Insights.

📌 About the Project

The AI-Powered Natural Language-to-SQL Assistant is an AI-based application designed to simplify database interaction by allowing users to retrieve information using natural-language questions instead of manually writing SQL queries.

The system uses an AI Agent, Retrieval-Augmented Generation (RAG), and Model Context Protocol (MCP) to understand user questions, retrieve relevant database schema information, generate SQL queries, and execute validated read-only queries against a MySQL database.

The results are presented through a user-friendly web application.

🎯 Problem Statement

Interacting with databases traditionally requires SQL knowledge and an understanding of database structures. This creates difficulties for users who do not have technical expertise.

Our proposed solution aims to bridge this gap by enabling users to interact with databases using simple natural-language questions.

💡 Project Objectives

- Enable users to retrieve database information using natural language.
- Use RAG to retrieve relevant database schema information.
- Generate SQL queries using an AI Agent.
- Use MCP tools for controlled database interaction.
- Enforce read-only query execution for database safety.
- Display results in an understandable format.

⚙️ Proposed Technology Stack

Component| Technologies
Frontend| Streamlit
Backend| Python, FastAPI
AI Agent| LangGraph, Gemini API
RAG| LangChain, Gemini Embeddings, ChromaDB
MCP| MCP Client, FastMCP Server
Database| MySQL
Database Integration| SQLAlchemy

🏗️ System Architecture

The proposed system consists of four major components:

- Frontend: Provides the user interface for entering questions and viewing results.
- Backend & AI Agent: Processes user questions and coordinates the RAG and MCP components.
- RAG Component: Retrieves relevant database schema information.
- MCP Component: Provides controlled tools for validating and executing read-only database queries.

👥 Team Members

Team Member| Role
Harini V (Team Leader)| RAG Component Owner
HARI PRASATH M| MCP Component Owner
JHAYJANANI A| Backend & AI Agent Component Owner
JEEVITHA M| Frontend Component Owner

📂 Repository Structure

AI-Natural-Language-to-SQL-Assistant/
│
├── README.md
│
└── design-review/
    ├── README.md
    ├── project-presentation.pptx
    └── system-architecture.png

📑 Design Review Documents

The following documents describe the proposed project design:

- "Project Presentation" (design-review/project-presentation.pptx)
- "System Architecture" (design-review/system-architecture.png)

🚧 Project Status

Current Status: Design and Planning

The proposed architecture, technical requirements, technology stack, and team responsibilities are being defined before implementation.

🔮 Future Development

The planned development includes:

- MySQL database setup and sample data preparation.
- RAG-based database schema retrieval.
- MCP Server and database tool integration.
- AI Agent and backend development.
- Frontend development and complete system integration.
- Testing and demonstration.

---

Domain: Artificial Intelligence | Database Systems | Natural Language Processing
