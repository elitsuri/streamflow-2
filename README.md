# StreamFlow

> Real-time data streaming pipeline with Kafka and sink connectors

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Go, Kafka, PostgreSQL, Docker

## 🏗️ Architecture
Backend service with Go, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/streamflow
cd streamflow

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
