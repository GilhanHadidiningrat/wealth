# WEALTH 💰

### AI-Powered Personal Finance Assistant

**Understand Your Money. Build Your Wealth.**

WEALTH is an AI-powered personal finance application designed to help individuals manage, monitor, and understand their financial activities through intelligent automation and data-driven insights.

The application combines personal finance management with Artificial Intelligence to transform financial data into meaningful insights and actionable recommendations.

---

## 📌 Project Overview

| Information | Details |
|---|---|
| Product Name | WEALTH |
| Product Type | Personal Finance Management |
| Platform | Responsive Web Application |
| Application Language | Bahasa Indonesia |
| Development Status | In Development |
| Primary AI | Google Gemini API |
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Version Control | Git & GitHub |

---

## 🎯 Product Vision

To become an AI-powered personal finance assistant that helps individuals understand their financial situation, make better financial decisions, and build healthier financial habits.

---

## ✨ Core Features

WEALTH is built around four main pillars:

### 1. TRACK — Record Your Money

- Income transactions
- Expense transactions
- Transfer transactions
- Transaction history
- Transaction categorization
- Manual transaction input
- AI-powered natural language input

### 2. MANAGE — Manage Your Finances

- Financial dashboard
- Multiple financial accounts
- Account balance management
- Income and expense summaries
- Financial reports

### 3. ANALYZE — Understand Your Finances

- AI Financial Assistant
- Spending analysis
- Category-based reports
- Financial pattern analysis
- Data-driven insights
- Natural language financial queries

### 4. IMPROVE — Improve Your Financial Habits

- Budget recommendations
- Financial habit evaluation
- Savings recommendations
- Personalized financial suggestions

> **Note:** The initial MVP focuses on TRACK, MANAGE, and ANALYZE. Advanced IMPROVE features are planned for future development.

---

## 🏗️ System Architecture

WEALTH uses a separated frontend and backend architecture.

```text
                  USER
                   |
                   v
          NEXT.JS FRONTEND
          React + TypeScript
                   |
              HTTP / REST
                   |
                   v
            FASTAPI BACKEND
                 Python
                   |
          +--------+--------+
          |                 |
          v                 v
      POSTGRESQL        GEMINI API
       DATABASE          AI LAYER
          |                 |
          +--------+--------+
                   |
                   v
             APPLICATION
```

### Frontend

Responsible for:

- User interface
- User interactions
- Dashboard visualization
- Form handling
- API communication

### Backend

Responsible for:

- Business logic
- Authentication
- Transaction management
- Financial calculations
- Data validation
- AI integration
- API endpoints

### Database

Responsible for storing:

- Users
- Financial accounts
- Transactions
- Categories

### AI Layer

Responsible for:

- Natural language understanding
- Transaction information extraction
- Financial question answering
- Financial insights
- Calling authorized backend tools

> **Important principle:** AI is not the source of financial truth. All financial calculations must be performed and validated by the backend.

---

## 🚀 MVP Priorities

The initial development focuses on the following features:

- [ ] User Registration & Login
- [ ] Financial Dashboard
- [ ] Transaction CRUD
- [ ] Income & Expense Categories
- [ ] Account Management
- [ ] Account Balance
- [ ] Financial Reports
- [ ] AI Natural Language Input
- [ ] Transaction Confirmation
- [ ] AI Financial Assistant

---

## 🧠 Development Philosophy

WEALTH follows these principles:

1. **Data Accuracy First** — All financial calculations must be accurate and handled by the backend.

2. **AI as an Assistant** — AI helps users understand financial data but does not replace the financial calculation engine.

3. **User Control** — Financial changes require user validation and confirmation.

4. **Security First** — Every user's financial data must remain isolated.

5. **Simplicity** — Build features that solve real problems without unnecessary complexity.

6. **Incremental Development** — Build, test, and improve the application step by step.

---

## 📁 Project Structure

The planned repository structure:

```text
wealth/
├── README.md
├── .gitignore
├── .env.example
│
├── docs/
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   └── API.md
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── hooks/
│   ├── lib/
│   ├── services/
│   ├── types/
│   └── public/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── main.py
│   └── tests/
│
├── database/
│   ├── migrations/
│   └── seeds/
│
└── learning-journal/
    ├── README.md
    └── week-01.md
```

*Note: This is the planned structure. Directories will be created incrementally as development progresses.*

---

## 🔐 Security Principles

- Never commit API keys, passwords, or private credentials.
- Store sensitive environment variables in `.env` files.
- Use `.env.example` to document required environment variables without exposing secrets.
- Validate all financial inputs on the backend.
- Enforce authentication and user data isolation.
- Require user confirmation before saving AI-generated transaction data.

---

## 📚 Documentation

Project documentation will be maintained in the `docs/` directory.

- [Product Requirements Document](docs/PRD.md)
- [System Architecture](docs/ARCHITECTURE.md)
- [API Documentation](docs/API.md)

---

## 📖 Learning Journal

This repository also documents the software engineering learning journey behind WEALTH.

The learning journal records:

- Technical concepts learned
- Technologies and tools explored
- Implementation decisions
- Problems encountered and solutions
- Lessons learned during development

---

## 🛠️ Development Status

<sub>Project status: In Development</sub>

WEALTH is currently under active development. Features, architecture, and documentation may evolve as the project progresses.

---

## 👨‍💻 Author

Developed as a personal software engineering project, combining application development, AI integration, and continuous learning.

**WEALTH — Understand Your Money. Build Your Wealth.**
