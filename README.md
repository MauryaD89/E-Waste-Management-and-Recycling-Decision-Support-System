# EcoCycle AI — E-Waste Management & Recycling Decision Support System

An AI-powered full-stack decision support system designed to assist individuals, recyclers, and organizations with electronic waste (e-waste) classification, safe disposal pathways, material recovery insights, and regulatory compliance using Retrieval-Augmented Generation (RAG) and the Google Gemini API.

---

## Key Features

- **AI-Powered E-Waste Classification & Guidance:** Leverages Google Gemini models to identify electronic components, assess hazardous materials, and recommend optimal recycling or refurbishment pathways.
- **Regulatory & Compliance RAG Pipeline:** Dedicated Python microservice utilizing FAISS vector embeddings to retrieve accurate, context-grounded e-waste management rules and compliance guidelines.
- **Role-Based Decision Support:** Structured workflows for consumers, collection centers, and compliance administrators with local authentication and JWT session management.
- **Full-Stack Type-Safe Architecture:** Shared TypeScript schemas across client and server ensure reliable data validation and clean API contracts.
- **Security Threat Modeling:** Includes OWASP Threat Dragon models (`ThreatDragonModels/`) documenting system trust boundaries, data flows, and security mitigations.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, TypeScript, Vite, Tailwind CSS, shadcn/ui (`components.json`) |
| **Backend API** | Node.js, TypeScript (`tsconfig.server.json`), JWT Authentication |
| **AI & RAG Service** | Python, FAISS Vector Store (`rag/`), Google Gemini API (`gemini-2.5-flash-lite`) |
| **Database** | SQLite (`data/database.sqlite`) |
| **Security & Modeling** | OWASP Threat Dragon (`ThreatDragonModels/`) |

---

## Project Structure

```text
E-Waste-Management-and-Recycling-Decision-Support-System/
├── client/                  # React + TypeScript + Vite frontend application
├── server/                  # Node.js + TypeScript backend API & Gemini orchestration
├── rag/                     # Python RAG microservice & FAISS vector index pipeline
├── shared/                  # Shared TypeScript types, constants, and validation schemas
├── scripts/                 # Utility, seeding, and setup scripts
├── data/                    # Local SQLite database storage (gitignored)
├── ThreatDragonModels/      # System architecture & security threat models
├── .env.example             # Root server environment template
└── package.json             # Project scripts and Node dependencies
