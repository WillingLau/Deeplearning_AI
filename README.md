# 🧠 Intelligent Document Q&A System

<div align="center">

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/Python-3.9+-green.svg)
![React](https://img.shields.io/badge/React-18.3-61DAFB.svg)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688.svg)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED.svg)

**🚀 An Intelligent Document Q&A System Powered by RAG (Retrieval-Augmented Generation)**

*Make your documents talk! Upload documents and get instant intelligent answers* ✨

</div>

---

## 📖 Table of Contents

- [✨ Key Features](#-key-features)
- [🏗️ System Architecture](#️-system-architecture)
- [🛠️ Tech Stack](#️-tech-stack)
- [🚀 Quick Start](#-quick-start)
- [📁 Project Structure](#-project-structure)
- [🔧 Configuration](#-configuration)
- [📚 API Documentation](#-api-documentation)
- [🎯 Core Features Explained](#-core-features-explained)
- [❓ FAQ](#-faq)
- [🤝 Contributing](#-contributing)

---

## ✨ Key Features

### 🎯 Intelligent Q&A
- **Context-Aware Conversations** - Powered by RAG technology for accurate, document-based answers
- **Streaming Responses** - Real-time streaming output for a ChatGPT-like experience
- **Smart Question Suggestions** - Automatically generates related follow-up questions

### 📄 Multi-Format Document Support
- 📕 **PDF** - Intelligent parsing of complex PDF layouts
- 📘 **Word (DOCX)** - Full support for Word document parsing
- 📗 **Excel (XLSX)** - Smart table data processing
- 📙 **PowerPoint (PPTX)** - Presentation content extraction
- 📝 **TXT/Markdown** - Plain text and rich text formats

### 🔍 Deep Document Understanding
- **OCR Recognition** - Extract text from images within documents
- **Layout Analysis** - Smart recognition of document structure (titles, paragraphs, tables, figures)
- **Table Structure Recognition (TSR)** - Accurate parsing of complex table structures

### 💬 Session Management
- **Multi-Session Support** - Easily manage multiple independent conversations
- **History Tracking** - Complete conversation history preservation
- **Citation Tracing** - Every answer can be traced back to its source in the document

---

## 🏗️ System Architecture

```mermaid
graph TB
    subgraph Frontend["🖥️ Frontend (React + TypeScript)"]
        UI[User Interface]
        Chat[Chat Component]
        Upload[Document Upload]
    end
    
    subgraph Backend["⚙️ Backend (FastAPI)"]
        API[RESTful API]
        Auth[Authentication]
        Session[Session Management]
    end
    
    subgraph Core["🧠 Core Engine"]
        RAG[RAG Retrieval Engine]
        DeepDoc[DeepDoc Parser]
        LLM[Large Language Model]
    end
    
    subgraph Storage["💾 Data Storage"]
        PG[(PostgreSQL)]
        ES[(Elasticsearch)]
        Redis[(Redis)]
    end
    
    UI --> API
    Chat --> API
    Upload --> API
    API --> Auth
    API --> Session
    API --> RAG
    RAG --> DeepDoc
    RAG --> LLM
    RAG --> ES
    Session --> PG
    API --> Redis
```

---

## 🛠️ Tech Stack

### Backend Technologies
| Technology        | Purpose                 | Version |
| ----------------- | ----------------------- | ------- |
| **FastAPI**       | Web Framework           | 0.115.0 |
| **DashScope**     | Alibaba Cloud LLM       | -       |
| **Elasticsearch** | Vector Search Engine    | 8.11.3  |
| **PostgreSQL**    | Relational Database     | 15      |
| **Redis**         | Cache & Session Storage | 7       |
| **LlamaIndex**    | RAG Framework           | -       |

### Frontend Technologies
| Technology     | Purpose              | Version |
| -------------- | -------------------- | ------- |
| **React**      | UI Framework         | 18.3    |
| **TypeScript** | Programming Language | 5.7     |
| **Vite**       | Build Tool           | 6.1     |
| **Ant Design** | UI Component Library | 5.24    |
| **Valtio**     | State Management     | 2.1     |

### Core Capabilities
| Module         | Features                                             |
| -------------- | ---------------------------------------------------- |
| **DeepDoc**    | Deep document parsing (OCR, Layout Recognition, TSR) |
| **RAG Engine** | Retrieval-Augmented Generation engine                |
| **Embedding**  | Text vectorization (Alibaba Cloud DashScope)         |
| **Rerank**     | Search result reranking                              |

---

## 🚀 Quick Start

### 📋 Prerequisites

- 🐳 Docker and Docker Compose
- 💾 At least **4GB** available memory
- 💿 **10GB** available disk space
- 🔑 Alibaba Cloud DashScope API Key

### 📦 Setup Steps

#### 1️⃣ Clone the Repository
```bash
git clone https://github.com/WillingLau/Intelligent_Document_QA_System.git
cd Intelligent_Document_QA_System
```

#### 2️⃣ Configure Environment Variables

```bash
# Navigate to backend directory
cd backend

# Copy environment template
cp .env.example .env

# Edit .env file to set your API Key
```

Set the following in your `.env` file:
```env
DASHSCOPE_API_KEY="your-api-key-here"
```

#### 3️⃣ Configure NLTK Data Path

Edit `docker-compose.yml` and modify the NLTK mount path:
```yaml
volumes:
  - /your/path/to/nltk_data:/usr/local/nltk_data
```

#### 4️⃣ Start Backend Services

```bash
# From the backend directory
docker compose up -d --build

# Check service status
docker compose ps

# View logs
docker compose logs -f swxy_api
```

#### 5️⃣ Start Frontend

```bash
# Navigate to frontend directory
cd ../frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

#### 6️⃣ Access the Application

🌐 Open your browser: **http://localhost:5181/**

📚 API Documentation: **http://localhost:8000/docs**

---

## 📁 Project Structure

```
Deeplearning_AI/
├── 📂 backend/                    # Backend services
│   ├── 📂 app/                    # Main application code
│   │   ├── 📂 router/             # API routes
│   │   │   ├── chat_rt.py         # Chat-related endpoints
│   │   │   ├── user_rt.py         # User authentication endpoints
│   │   │   └── history_rt.py      # History endpoints
│   │   ├── 📂 service/            # Business logic layer
│   │   │   └── 📂 core/           # Core functionality
│   │   │       ├── chat.py        # Chat service
│   │   │       ├── file_parse.py  # File parsing
│   │   │       ├── 📂 rag/        # RAG engine
│   │   │       └── 📂 deepdoc/    # Deep document parsing
│   │   ├── 📂 models/             # Data models
│   │   ├── 📂 schemas/            # Pydantic schemas
│   │   └── 📂 utils/              # Utility functions
│   ├── docker-compose.yml         # Docker orchestration config
│   ├── init.sql                   # Database initialization script
│   └── .env.example               # Environment variables template
│
├── 📂 frontend/                   # Frontend application
│   ├── 📂 src/
│   │   ├── 📂 pages/              # Page components
│   │   │   ├── 📂 chat/           # Chat page
│   │   │   ├── 📂 login/          # Login page
│   │   │   └── 📂 repository/     # Knowledge base page
│   │   ├── 📂 components/         # Shared components
│   │   │   ├── 📂 markdown/       # Markdown renderer
│   │   │   ├── 📂 sender/         # Message sender component
│   │   │   └── 📂 page-layout/    # Page layout
│   │   ├── 📂 api/                # API call wrappers
│   │   ├── 📂 store/              # State management
│   │   ├── 📂 router/             # Route configuration
│   │   └── 📂 assets/             # Static assets
│   ├── package.json
│   └── vite.config.ts
│
└── README.md                      # This document
```

---

## 🔧 Configuration

### Backend Environment Variables (.env)

| Variable             | Description                     | Example                                             |
| -------------------- | ------------------------------- | --------------------------------------------------- |
| `DASHSCOPE_API_KEY`  | Alibaba Cloud DashScope API Key | `sk-xxx`                                            |
| `DASHSCOPE_BASE_URL` | DashScope API URL               | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| `ELASTIC_PASSWORD`   | Elasticsearch password          | `infini_rag_flow`                                   |
| `MEM_LIMIT`          | ES memory limit                 | `8073741824`                                        |
| `TIMEZONE`           | Timezone setting                | `Asia/Shanghai`                                     |

### Service Ports

| Service           | Port | Description              |
| ----------------- | ---- | ------------------------ |
| **Frontend**      | 5181 | Frontend dev server      |
| **Backend API**   | 8000 | Backend API service      |
| **PostgreSQL**    | 5432 | Database (internal)      |
| **Elasticsearch** | 9200 | Search engine (internal) |
| **Redis**         | 6379 | Cache service (internal) |

---

## 📚 API Documentation

### Core API Endpoints

#### 🔐 Authentication

```http
POST /api/auth/login
POST /api/auth/register
```

#### 💬 Chat Management

```http
POST /api/chat/session          # Create new session
POST /api/chat/message          # Send message (streaming)
GET  /api/chat/history          # Get conversation history
```

#### 📄 Document Processing

```http
POST /api/chat/upload           # Upload document
POST /api/chat/quick-parse      # Quick parse document
GET  /api/chat/parsed-content   # Get parsed content
```

> 💡 **Tip**: For complete API documentation, visit http://localhost:8000/docs

---

## 🎯 Core Features Explained

### 1. RAG (Retrieval-Augmented Generation)

```mermaid
sequenceDiagram
    participant User as 👤 User
    participant API as ⚙️ API
    participant RAG as 🧠 RAG Engine
    participant ES as 📚 Elasticsearch
    participant LLM as 🤖 LLM
    
    User->>API: Ask question
    API->>RAG: Process query
    RAG->>ES: Vector search for relevant docs
    ES-->>RAG: Return relevant chunks
    RAG->>LLM: Build prompt + context
    LLM-->>RAG: Stream generated answer
    RAG-->>API: Stream response
    API-->>User: Display answer in real-time
```

### 2. DeepDoc Document Parser

DeepDoc is the core document processing engine, providing:

- **🔤 OCR Recognition** - Deep learning-based text recognition
- **📐 Layout Analysis** - Identifies 10 layout elements (titles, paragraphs, tables, figures, etc.)
- **📊 Table Structure Recognition (TSR)** - Handles complex table structures

### 3. Intelligent Q&A Workflow

1. **Document Upload** → Automatic document content parsing
2. **Vectorization** → Generate embeddings using DashScope
3. **Index Storage** → Store in Elasticsearch
4. **Query Retrieval** → Semantic similarity-based content retrieval
5. **Answer Generation** → LLM generates accurate answers with context
6. **Citation Annotation** → Automatic source attribution

---

## ❓ FAQ

<details>
<summary><b>🔴 Port 8000 is already in use?</b></summary>

Modify the port mapping in `docker-compose.yml`:
```yaml
ports:
  - "8001:8000"  # Change 8000 to another port
```
</details>

<details>
<summary><b>🔴 Elasticsearch fails to start?</b></summary>

Elasticsearch requires at least 1GB of memory. Ensure:
```bash
# Check Docker memory configuration
docker info | grep Memory

# Increase virtual memory limit (Linux)
sudo sysctl -w vm.max_map_count=262144
```
</details>

<details>
<summary><b>🔴 First startup is very slow?</b></summary>

First startup requires:
- Downloading Docker images (~2GB)
- Initializing Elasticsearch indices
- Downloading HuggingFace models

Please be patient! Subsequent startups will be much faster.
</details>

<details>
<summary><b>🔴 How to view service logs?</b></summary>

```bash
# View all service logs
docker compose logs

# Follow API logs in real-time
docker compose logs -f swxy_api

# View specific service logs
docker compose logs gsk_pg
docker compose logs es01
docker compose logs redis
```
</details>

<details>
<summary><b>🔴 How to reset the database?</b></summary>

```bash
# Stop services and remove volumes (⚠️ This deletes all data)
docker compose down -v

# Restart services
docker compose up -d --build
```
</details>

---

## 🔨 Development & Debugging

### Access Containers

```bash
# Enter API container
docker compose exec swxy_api bash

# Access database
docker compose exec gsk_pg psql -U postgres -d gsk
```

### Rebuild Services

```bash
# Rebuild and restart
docker compose up --build -d

# Rebuild only API service
docker compose build swxy_api
docker compose up -d swxy_api
```

### Frontend Development

```bash
cd frontend

# Development mode
npm run dev

# Lint code
npm run lint

# Production build
npm run build
```

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. **Fork** this repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a **Pull Request**

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**If you find this project helpful, please give it a ⭐️ Star!**

## 👨‍💻 Author
Made with ❤️ by **WeiLin Liu**

</div>
