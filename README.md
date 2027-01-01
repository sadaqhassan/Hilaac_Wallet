# Hilaac Wallet

**A Secure, Scalable and Reliable Digital Wallet System**

Hilaac Wallet is a digital financial wallet platform designed to support secure money transfers, wallet management, transaction tracking, and reliable financial operations.

The project is being developed using Go (Golang) as its primary backend programming language, with a focus on security, performance, scalability, and clean software architecture.

---

## Project Goals

- Build a secure digital wallet platform.
- Support reliable financial transactions.
- Maintain accurate account balances.
- Implement a consistent financial ledger.
- Provide scalable backend infrastructure.
- Ensure transaction integrity and auditability.

## Technology Stack

| Technology | Purpose |
|---|---|
| Go (Golang) | Backend development |
| PostgreSQL 17 | Primary database |
| Redis 8 | Caching and temporary data |
| NATS 2.11 | Event-driven messaging |
| Docker | Containerization |
| Docker Compose | Infrastructure management |
| REST API | Backend communication |

## Architecture

```text
                 HILAAC WALLET
                       |
                 Go Backend API
                       |
          +------------+------------+
          |            |            |
      PostgreSQL     Redis         NATS
          |            |            |
       Database      Cache       Messaging
```

## Core Features

### Wallet Management
- User wallet creation.
- Account balance management.
- Wallet information.
- Multi-wallet support (planned).

### Financial Transactions
- Money transfers between wallets.
- Deposit operations.
- Withdrawal operations.
- Transaction history.
- Transaction validation.
- Atomic financial operations.

### Security
- Secure authentication and authorization.
- Password hashing.
- JWT-based authentication.
- Input validation.
- API rate limiting.
- Audit logging.
- Protection against duplicate transactions.

### Infrastructure
- Docker-based development environment.
- PostgreSQL persistent storage.
- Redis caching.
- NATS event messaging.
- Health check endpoints.
- Structured application logging.

## Project Structure

```text
Hilaac_Wallet/
│
├── server/
│   ├── cmd/
│   │   └── api/
│   │       └── main.go
│   │
│   ├── internal/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── wallet/
│   │   ├── transactions/
│   │   ├── ledger/
│   │   └── infrastructure/
│   │
│   ├── migrations/
│   ├── pkg/
│   ├── go.mod
│   └── go.sum
│
├── compose.yaml
└── README.md
```

*Note: This represents the planned project structure.*

## Getting Started

### Prerequisites

Install the following tools:

- Go
- Docker
- Docker Compose
- Git

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd Hilaac_Wallet
```

### 2. Start Infrastructure

```bash
docker compose up -d
```

### 3. Check Running Containers

```bash
docker compose ps
```

### 4. View Logs

```bash
docker compose logs -f
```

### 5. Stop Services

```bash
docker compose down
```

To stop containers without deleting persistent database data, do not use `-v`.

## Environment Configuration

Create a `.env` file for local development.

```env
APP_PORT=8080

DATABASE_URL=postgres://hilaac:YOUR_PASSWORD@localhost:5432/hilaac?sslmode=disable

REDIS_ADDR=localhost:6370

NATS_URL=nats://localhost:4222
```

Never commit real passwords, API keys, or production secrets to GitHub.

## Development Roadmap

- [x] Docker environment setup
- [x] PostgreSQL container setup
- [x] Redis container setup
- [x] NATS container setup
- [ ] Go backend initialization
- [ ] HTTP server and routing
- [ ] Health check endpoints
- [ ] PostgreSQL integration
- [ ] Database migrations
- [ ] User authentication
- [ ] Wallet management
- [ ] Double-entry ledger
- [ ] Money transfer system
- [ ] Transaction history
- [ ] Redis integration
- [ ] NATS integration
- [ ] Automated testing
- [ ] Security testing
- [ ] Production deployment

## Financial Integrity

Financial operations must prioritize correctness and consistency.

The system is intended to implement:

- Double-entry bookkeeping.
- Database transactions.
- Atomic balance updates.
- Idempotency for financial requests.
- Immutable transaction records.
- Audit trails.

## Testing

Run Go tests:

```bash
go test ./...
```

Run tests with race detection:

```bash
go test -race ./...
```

## Project Status

**Currently under active development.**

Hilaac Wallet is being developed as a practical fintech engineering project, with a focus on learning and implementing production-oriented backend engineering principles.

## License

To be determined.

---

**Hilaac Wallet**

*Building secure and reliable digital financial infrastructure.*

Developed with Go ❤️
