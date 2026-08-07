# Dmitry Neverov

Backend Engineer with 5 years of experience building fintech and SaaS products in Ruby on Rails.
Focused on API development, payment integrations, background processing (Sidekiq), and PostgreSQL optimization.
Based in Warsaw, Poland.

📫 neverovds622@gmail.com &nbsp;·&nbsp; 💼 [LinkedIn](https://linkedin.com/in/dmitryneverov-morteo)

## Open Source

**[actual_db_schema](https://github.com/widefix/actual_db_schema)** — Ruby gem for Rails migration management (394★). Contributor, 3 merged PRs:

- [#170 — Add DB migrations storage and UI badge](https://github.com/widefix/actual_db_schema/pull/170)
- [#172 — CI fixes](https://github.com/widefix/actual_db_schema/pull/172)
- [#177 — Fix initialization crash when no DB connection](https://github.com/widefix/actual_db_schema/pull/177)

## Projects

**[ip_monitoring](https://github.com/NeverovDS/ip_monitoring)** — IPv4 availability monitor. Portfolio project, deployed live on AWS with fully automated CI/CD.

- **App:** Rails 8, Hotwire (Turbo, Stimulus), Sidekiq, PostgreSQL, Redis
- **Infrastructure:** AWS (EC2, RDS, ECR, S3, CloudWatch, Lambda), Docker, Kamal
- **Delivery:** GitHub Actions → OIDC into AWS → build & push to ECR → zero-downtime deploy over SSM
- **Observability:** CloudWatch logs & alarms + an external uptime watchdog (Python on Lambda) with SNS email alerts

**[askdocs](https://github.com/NeverovDS/askdocs)** — Retrieval-Augmented Generation (RAG) knowledge-base API. Python portfolio project (public, MIT).

- **App:** Python 3.13, FastAPI, async SQLAlchemy 2.0, PostgreSQL + pgvector, Celery + Redis, tiktoken, OpenAI
- **Pipeline:** async ingestion (upload → parse → token-based chunking → batched embeddings → vector store) on Celery, with idempotent retries and a status machine
- **Retrieval:** semantic search over pgvector with an HNSW cosine index (~95× faster than exact scan on 20k rows), streamed chat answers (SSE) with citations
- **Quality:** JWT auth (argon2), per-owner isolation, rate limiting, integration tests, GitHub Actions CI

## Tech

Ruby on Rails · Python · FastAPI · PostgreSQL · pgvector · Redis · Sidekiq · Celery · REST / GraphQL · Docker · GitHub Actions · AWS · Hotwire
