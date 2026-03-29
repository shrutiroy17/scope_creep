Scope Creep Analyzer (SCA)

##  Overview

Scope Creep Analyzer (SCA) is a **decision-support web application** designed to analyze and control scope changes in software projects.

It helps project teams evaluate the **impact of change requests** on:

*  Cost
*  Schedule
*  Risk
*  Dependencies (including hidden “Ghost Scope”)

The system ensures **data-driven decision-making** before approving changes, preventing uncontrolled scope creep.

---

##  Problem Statement

In real-world projects:

* Scope changes are added informally
* Impact analysis is done manually
* Hidden dependencies are often ignored
* Decisions rely on intuition instead of data

This leads to:

* Budget overruns
* Missed deadlines
* Increased technical debt
* Client dissatisfaction

SCA solves this by providing **automated impact and risk analysis**.

---

##  Key Features

###  Authentication & Roles

* Role-based access:

  * Project Manager (Full Access)
  * Developer (Read-only)
  * Tester (Read-only)

###  Project Baseline Upload

* Upload structured project baseline (modules + dependencies)
* Version-controlled baseline snapshots

###  Change Request System

* Submit structured change requests with:

  * Title & description
  * Affected module
  * Estimated cost & time
  * Priority inputs

###  Dependency Analysis

* Uses graph traversal (DFS/BFS)
* Identifies:

  * Direct dependencies
  * Indirect dependencies

###  Ghost Scope Detection

* NLP-based detection of hidden/unmentioned work
* Identifies additional impacted modules automatically

###  Impact Analysis Engine

Calculates:

* Cost increase (%)
* Schedule delay (days)
* Risk level (Low / Medium / High)

###  Dashboard & Visualization

* Graphs for cost, delay, risk
* Tables for impacted modules

###  Approval Workflow

* Draft → Submitted → Under Analysis → Review → Accepted / Rejected

###  Change Log & Version Tracking

* Track all change requests
* Compare with baseline versions

---

##  System Architecture

```
Frontend (Next.js Dashboard)
        ↓
API Routes (Node.js Orchestrator)
        ↓
Impact Engine (Business Logic)
        ↓
Python NLP Service (Ghost Scope Detection)
        ↓
PostgreSQL Database
```

---

## 🛠️ Tech Stack

### Frontend

* Next.js
* Tailwind CSS

### Backend

* Node.js (API Routes)
* FastAPI (Python for NLP)

### Database

* PostgreSQL (Prisma / Drizzle ORM)

### Other Tools

* Git & GitHub
* VS Code
* REST APIs

---


This project is developed as part of **Software Engineering & Project Management (21CSC303J)**.
