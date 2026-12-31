# Hi, I'm Rushikesh Jadhav

**Java Backend Developer | Spring Boot | Kafka | AWS**

Based in **Pune, India**, open to opportunities in **Europe**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Rushikesh_Jadhav-0A66C2?logo=linkedin)](https://www.linkedin.com/in/rushikesh-jadhav-505086459/)

## Tech stack

Java 21 · Spring Boot · Spring AI / RAG · Apache Kafka · Quarkus · PostgreSQL / pgvector · Docker · AWS · Maven · GitHub Actions

## Featured projects

### 1. [Enterprise Knowledge Assistant — Spring AI RAG](https://github.com/Rushi-Jadhav-30/enterprise-knowledge-assistant-spring-ai)
Grounded question answering over ingested documents: chunking, embeddings, pgvector similarity search, cited sources, and no answer when no relevant context is found. CI and unit tests included.

```mermaid
flowchart LR
    D[Documents] --> I[Ingestion + chunking] --> E[Embeddings] --> V[(pgvector)]
    Q[Question] --> S[Similarity search] --> V
    S --> L[Spring AI chat, grounded prompt] --> A[Answer with sources]
```

### 2. [Order Processing with Apache Kafka](https://github.com/Rushi-Jadhav-30/order-processing-kafka-microservices)
Event-driven orders: REST API publishes `OrderEvent` keyed by `orderId` to `orders.created`; an inventory consumer reserves stock atomically. KRaft Kafka via Docker Compose, tests and CI.

```mermaid
flowchart LR
    C[Client] -->|POST /api/orders| API[OrderController] --> P[Producer]
    P --> K[(Kafka orders.created)] --> IC[InventoryConsumer] --> S[(Stock)]
```

### 3. [Stock Market Simulator](https://github.com/Rushi-Jadhav-30/stock-market-simulator-java)
Simulated listings with bounded price ticks and a portfolio buy/sell API. Clean layered architecture (domain / application / API), typed exceptions, validation, logging, tests and CI. No real trading.

```mermaid
flowchart LR
    C[Client] --> API[Controller + validation] --> PS[PortfolioService]
    API --> MS[MarketService ticks] --> D[Stock domain]
    PS --> MS
```

### 4. [Feedback Feature Application](https://github.com/Rushi-Jadhav-30/Feedback_Feature_Application)
Quarkus REST application with PostgreSQL and Hibernate.

### 5. [Quarkus Database Connection](https://github.com/Rushi-Jadhav-30/Quarkus_Database_connection)
Quarkus CRUD REST API with database persistence, updated to Quarkus 3.20 / Java 21 with CI.

## How I work

Branch → grouped commits → pull request → CI checks → squash merge. READMEs match the code, projects are described honestly as portfolio work, and builds are verified in GitHub Actions before merging.

## Connect

- LinkedIn: https://www.linkedin.com/in/rushikesh-jadhav-505086459/
- GitHub: https://github.com/Rushi-Jadhav-30
