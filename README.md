#WEALTH 💰

AI-Powered Personal Finance Assistant

Understand Your Money. Build Your Wealth.

WEALTH is an AI-powered personal finance application designed to help individuals manage, monitor, and understand their financial activities through intelligent automation and data-driven insights.

The application combines personal finance management with Artificial Intelligence to transform financial data into meaningful insights and actionable recommendations.

📌 Project Overview

Information

Details

Product Name

WEALTH

Product Type

Personal Finance Management

Platform

Responsive Web Application

Application Language

Bahasa Indonesia

Development Status

In Development

Primary AI

Google Gemini API

Frontend

Next.js, React, TypeScript

Styling

Tailwind CSS

Backend

Python, FastAPI

Database

PostgreSQL

ORM

SQLAlchemy

Version Control

Git & GitHub

🎯 Product Vision

To become an AI-powered personal finance assistant that helps individuals understand their financial situation, make better financial decisions, and build healthier financial habits.

✨ Core Features

WEALTH is built around four main pillars:

1. TRACK — Record Your Money

Income transactions.

Expense transactions.

Transfer transactions.

Transaction history.

Transaction categorization.

Manual transaction input.

AI-powered natural language input.

2. MANAGE — Manage Your Finances

Financial dashboard.

Multiple financial accounts.

Account balance management.

Income and expense summaries.

Financial reports.

3. ANALYZE — Understand Your Finances

AI Financial Assistant.

Spending analysis.

Category-based reports.

Financial pattern analysis.

Data-driven insights.

Natural language financial queries.

4. IMPROVE — Improve Your Financial Habits

Budget recommendations.

Financial habit evaluation.

Savings recommendations.

Personalized financial suggestions.

Note: The initial MVP focuses on TRACK, MANAGE, and ANALYZE. Advanced IMPROVE features are planned for future development.

🏗️ System Architecture

WEALTH uses a separated frontend and backend architecture.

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

Frontend

Responsible for:

User interface.

User interactions.

Dashboard visualization.

Form handling.

API communication.

Backend

Responsible for:

Business logic.

Authentication.

Transaction management.

Financial calculations.

Data validation.

AI integration.

API endpoints.

Database

Responsible for storing:

Users.

Financial accounts.

Transactions.

Categories.

AI Layer

Responsible for:

Natural language understanding.

Transaction information extraction.

Financial question answering.

Financial insights.

Calling authorized backend tools.

Important principle: AI is not the source of financial truth. All financial calculations must be performed and validated by the backend.
MVP Priorities

User Registration & Login

Financial Dashboard

Transaction CRUD

Income & Expense Categories

Account Management

Account Balance

Financial Reports

AI Natural Language Input

Transaction Confirmation

AI Financial Assistant

🧠 Development Philosophy

WEALTH follows these principles:

Data Accuracy First — All financial calculations must be accurate and handled by the backend.

AI as an Assistant — AI helps users understand financial data but does not replace the financial calculation engine.

User Control — Financial changes require user validation and confirmation.

Security First — Every user's financial data must remain isolated.

Simplicity — Build features that solve real problems without unnecessary complexity.

Incremental Development — Build, test, and improve the application step by step.
