<div align="center">

# Soham Kulkarni

**Software Engineer at BNP Paribas, Mumbai.**
Java and Spring Boot backends, with GenAI on top.

[LinkedIn](https://linkedin.com/in/soham-kulkarni-63b6b3250) · [Email](mailto:sohamkulkarni1340@gmail.com)

</div>

---

## What I'm building

### [ledgerline](https://github.com/sohamsk13/ledgerline) ![ci](https://github.com/sohamsk13/ledgerline/actions/workflows/ci.yml/badge.svg)
A double-entry payments ledger in Java 21 and Spring Boot. Idempotent transfers, row-level locking so two spends cannot both pass the funds check, and a transactional outbox so a committed transfer never loses its event. Money is `long` minor units, never floating point.
`Java 21 · Spring Boot 3 · PostgreSQL · Flyway · Testcontainers`

### [SpendGuard](https://github.com/sohamsk13/spendguard) · [live demo](https://spendguard-web-sk13.onrender.com)
AI expense review. A receipt is read, checked against company policy, scanned for duplicates, edits and split bills, and only the risky claims reach a human, with the clause that flagged them.
`NestJS · FastAPI · React · PostgreSQL · Redis`

### [Showly](https://github.com/sohamsk13/showly)
BookMyShow-style ticketing. Live seat maps, 10-minute holds, and inventory that cannot be double-booked: twenty threads race for one seat, one wins, nineteen get a 409.
`Spring Boot · React · TypeScript · PostgreSQL`

## At work

At BNP Paribas I build **Replay Analysis**, a GenAI tool that reads logs and diffs, explains the discrepancy and drafts the incident report. It cut investigation time by roughly 70%, and I presented it to 15+ managers and VPs.

## Open source

- [excalidraw/excalidraw #9715](https://github.com/excalidraw/excalidraw/pull/9715) - merged: stop a toast re-render from resetting its own timeout.
- [forem/forem #21742](https://github.com/forem/forem/pull/21742) - merged: show the current time and timezone when scheduling a post.

## Tools I reach for

`Java` `Spring Boot` `PostgreSQL` `Python` `FastAPI` `TypeScript` `React` `LangChain` `LangGraph` `Docker` `GitHub Actions`
