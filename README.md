<div align="center">

# ♻️ EcoCycle AI — E-Waste Management & Recycling Decision Support System

**An AI-powered full-stack decision support platform for electronic waste classification, hazardous material assessment, material recovery estimation, and regulatory compliance using Retrieval-Augmented Generation (RAG) and Google Gemini.**

![TypeScript](https://img.shields.io/badge/TypeScript-96%25-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-RAG_Service-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-AI-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-Vector_Search-00599C?style=for-the-badge)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)

</div>

---

## 📋 Table of Contents
- [Problem Statement & Solution](#-problem-statement--solution)
- [System Architecture](#-system-architecture)
- [Core Features & Workflows](#-core-features--workflows)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Environment Configuration](#-environment-configuration)
- [Local Setup & Installation](#-local-setup--installation)
- [Security & Threat Modeling](#-security--threat-modeling)
- [Screenshots](#-screenshots)
- [Future Roadmap](#-future-roadmap)

---

## 🎯 Problem Statement & Solution

### The Challenge
Rapid turnover of consumer and enterprise electronics generates complex waste streams containing both **hazardous substances** (lead, mercury, cadmium, brominated flame retardants) and **recoverable precious metals** (gold, copper, palladium, lithium). Individuals, collection centers, and recyclers often struggle to:
1. Identify exact component categories and toxic risk levels of discarded devices.
2. Navigate evolving E-Waste Management Rules, Extended Producer Responsibility (EPR) norms, and safe dismantling guidelines.
3. Decide between refurbishment, component harvesting, or certified hazardous disposal.

### The Solution
**EcoCycle AI** combines **Google Gemini generative reasoning** with a **dedicated Python + FAISS Retrieval-Augmented Generation (RAG) microservice** to deliver grounded, actionable recycling decisions backed by regulatory documentation rather than generic LLM guesses.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    User([👤 User / Recycler / Admin]) -->|HTTPS / UI| Client[⚛️ React + Vite + Tailwind Client]
    Client -->|REST API + JWT Auth| Server[🟢 Node.js + TypeScript Backend]
    
    subgraph Data & Security Layer
        Server <-->|Read / Write| DB[(🗄️ SQLite Database)]
        Shared[📦 Shared TypeScript Schemas] -.->|Type Validation| Client
        Shared -.->|Type Validation| Server
    end

    subgraph AI & Retrieval Engine
        Server -->|Classification & Synthesis| Gemini[✨ Google Gemini API]
        Server -->|Regulatory Context Query| RAG[🐍 Python RAG Microservice]
        RAG <-->|Semantic Similarity Search| FAISS[(🔍 FAISS Vector Index + Metadata)]
    end
