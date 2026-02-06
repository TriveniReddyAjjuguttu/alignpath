System Architecture Overview

The application follows a simple, modular full-stack architecture designed for scalability and clarity.

High-Level Flow
User → Frontend (Next.js) → Backend (Node.js + Express)
     → Database (PostgreSQL) / GenAI (OpenAI)

Frontend (Next.js)

Responsibilities

Resume upload UI

Job description input

Display skill gaps, DSA roadmap, and readiness score

Resume preview and editing

Frontend communicates with backend only through APIs.

Backend (Node.js + Express)

Responsibilities

Handle API requests

Parse resume and job description

Calculate skill gaps

Generate DSA roadmap

Manage resume versions

Call GenAI services when required

Backend contains all business logic.

GenAI Layer (Planned)

Used for

Resume skill extraction

Job description understanding

Ethical resume bullet rewriting

Not used for

Creating fake experience

Making final decisions

GenAI acts as an assistant, not a controller.

Database (PostgreSQL)

Stores

Users

Resumes (multiple versions)

Job descriptions

Skill gap results

DSA progress

Design Principles

Clear separation of frontend and backend

Deterministic logic first, AI second

Modular services for easy future expansion

Ethical and explainable AI usage