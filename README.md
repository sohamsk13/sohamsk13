# Soham Kulkarni

Software Engineer at BNP Paribas.

I build software end to end: backend services and the data model behind them, the interface people actually use, and increasingly the AI that sits inside it. Three things I've shipped are below, one for each of those.

LinkedIn: https://linkedin.com/in/soham-kulkarni-63b6b3250

## Selected work

**ledgerline** - a double-entry payments ledger in Java 21 and Spring Boot. Idempotent transfers, row-level locking so two spends cannot both pass the funds check, and a transactional outbox so a committed transfer never loses its event. Money is held in minor units, never floating point.
Java 21, Spring Boot 3, PostgreSQL, Flyway, Testcontainers, GitHub Actions.

<img src="https://raw.githubusercontent.com/sohamsk13/ledgerline/main/docs/console.png" alt="ledgerline console: balances, the account directory and the reconciliation check" width="720">

**SpendGuard** - AI expense review. A receipt is read, checked against company policy, scanned for duplicates, edits and split bills, and only the risky claims reach a human, with the clause that flagged them.
NestJS, FastAPI, React, PostgreSQL, Redis.

<img src="https://raw.githubusercontent.com/sohamsk13/spendguard/main/docs/dashboard.png" alt="SpendGuard dashboard" width="720">

**Showly** - BookMyShow-style ticketing, front to back. Live seat maps, timed seat holds, and inventory that cannot be double-booked under concurrency.
Spring Boot, React, TypeScript, PostgreSQL.

<img src="https://raw.githubusercontent.com/sohamsk13/showly/main/screenshots/01-city-picker.png" alt="Showly seat map" width="720">

## At work

At BNP Paribas I build Replay Analysis, a GenAI tool that reads logs and diffs, explains the discrepancy and drafts the incident report. I presented it to managers and VPs across the bank.

## Open source

- excalidraw/excalidraw #9715 - merged: stop a toast re-render from resetting its own timeout.
- forem/forem #21742 - merged: show the current time and timezone when scheduling a post.

## What I work with

**Languages** Java, Python, TypeScript, JavaScript, C++

**Backend** Spring Boot, FastAPI, NestJS, Flask, Node.js

**Frontend** React, Next.js, Angular, Redux, Tailwind

**Data** PostgreSQL, Redis, FAISS, ChromaDB

**AI** LangChain, LangGraph

**Infrastructure** Docker, Kubernetes, AWS, GCP, GitHub Actions, Maven, Gradle
