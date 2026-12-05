<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Rohit Nagar, founding engineer. I build scalable backend platforms, LLM agents and the cloud infrastructure they run on.">
</picture>

I'm a founding engineer. I design and build scalable backend platforms, the agent systems that run on them, and the cloud infrastructure underneath, on AWS with Terraform and GitHub Actions.

## How I build agent systems

Three rules shape every agent system I build: the model decides intent and deterministic code owns every payload, an eval harness scores every release, and the database is the source of truth.

### The parts a production agent system needs

An agent is mostly ordinary infrastructure around a model call: an API, an orchestrator, a model gateway, guardrails, typed tools, state, memory, a queue with workers, tracing and evals.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/agent-system-parts-dark.svg">
  <img src="assets/agent-system-parts-light.svg" width="100%" alt="Architecture of a production agent system. Clients call an agent API, which starts a run in the orchestrator. The orchestrator sends prompts through a model gateway to model providers, passes proposed actions through guardrails to a typed tool layer that makes validated writes to business systems, saves checkpoints to run state, retrieves from memory, and enqueues long-running work for workers. Tracing collects spans and feeds failed cases to the eval harness.">
</picture>

### One tool call, from request to committed write

The model only proposes an intent and arguments. Guardrails validate them, and the tool writes in one transaction under an idempotency key, so a retry never writes twice.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/agent-tool-call-dark.svg">
  <img src="assets/agent-tool-call-light.svg" width="100%" alt="Sequence of one tool call. The user asks, the agent API starts a run, and the orchestrator saves a checkpoint. The orchestrator sends the prompt and tool schemas to the model and gets back an intent with arguments. Guardrails validate the arguments. The orchestrator calls the tool with an idempotency key, the tool writes to the database in one transaction, and the result goes back to the model to summarise before the reply is returned.">
</picture>

### The life of an agent run

Every run is a state machine with explicit endings: risky actions wait for human approval, transient errors back off and retry under the same idempotency key, and exhausted retries end as failed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/agent-run-dark.svg">
  <img src="assets/agent-run-light.svg" width="100%" alt="Lifecycle of an agent run. Queued, planning, running tool, verifying, completed. Verifying loops back to planning when more steps are needed. Planning can be cancelled, or wait for approval on a risky action, which ends as rejected if denied. A transient tool error goes to retry backoff, which retries or ends as failed when the limit is reached.">
</picture>

Most of my work is private, which is why few of my 3,194 contributions in the twelve months to December 2026 show up in public repositories. The projects below are the part I can show.

## Public backend and data projects

| Project | What it does | Built with |
| --- | --- | --- |
| [logsense](https://github.com/nagar2817/logsense) | Log analysis service. Groups incoming logs by fingerprint, flags error spikes and repeated failures, then asks an LLM for the root cause and a suggested fix and records the incident. | FastAPI, Celery, Redis, pytest |
| [geospatial-data-service](https://github.com/nagar2817/geospatial-data-service) | Satellite monitoring service. Scheduled jobs pull imagery data from Google Earth Engine, run anomaly detection and change analysis pipelines, and raise alerts. | FastAPI, Celery, Postgres, Alembic, Docker |
| [pipeline-workflow](https://github.com/nagar2817/pipeline-workflow) | Starter kit for API and background job services. Modules register their own routes and tasks, and every job shares one base class with logging and failure hooks. | FastAPI, Celery, Redis |
| [DeepScout](https://github.com/nagar2817/DeepScout) | Architecture and build plan for a deep research agent: multi-agent orchestration, retrieval over documents, and tools served over MCP. | LangGraph, Pinecone, FastAPI |

## Earlier full-stack and ML projects

| Project | What it does | Built with |
| --- | --- | --- |
| [pokemon-pokedox](https://github.com/nagar2817/pokemon-pokedox) | Pokedex with search by name and type, pagination, and caching on both server and client. | Next.js, tRPC, Prisma, MUI |
| [Pomodoro-Productivity-App](https://github.com/nagar2817/Pomodoro-Productivity-App) | Pomodoro timer with task tracking and charts of completed work. | Next.js 13, GraphQL, Prisma, Postgres, Auth0 |
| [Ecom-Rest-api](https://github.com/nagar2817/Ecom-Rest-api) | E-commerce REST API covering users, categories, products and carts. | Express, MongoDB |
| [Flame-Speed](https://github.com/nagar2817/Flame-Speed) | Comparison of ML algorithms for predicting laminar burning speed, and how the training data changes the result. | Python, Jupyter |
| [Semantic-detector](https://github.com/nagar2817/Semantic-detector) | Emotion extraction from videos fetched through the Instagram Graph API. | OpenCV, Keras |

## Experience

| When | Role | Work |
| --- | --- | --- |
| Jun 2024 to now | Founding engineer, CarbonLeap | Designed and built the backend platform and its agentic AI systems. |
| Dec 2023 to Jun 2024 | Software engineer, [Chat360](https://www.chat360.com) | Built analytics, billing and campaign features on Django REST Framework, with Celery, RabbitMQ and Redis for background work. |
| Jun to Jul 2022 | Engineering analyst intern, Accenture | Implemented one of the team's six metaverse use cases on Nvidia Omniverse. |
| Class of 2023 | B.Tech, IIT Jodhpur | |

## Stack

| Area | Tools |
| --- | --- |
| Backend | Python, Django, async FastAPI, Django REST Framework, Node.js, TypeScript, Java, GraphQL |
| AWS | ECS Fargate, Lambda, SQS, S3, RDS, DynamoDB, ECR, Secrets Manager, CloudWatch, IAM |
| Infrastructure | Terraform, Docker, GitHub Actions CI/CD |
| Queues and async work | SQS, Celery, Redis, RabbitMQ |
| Data | PostgreSQL with schema-per-tenant multi-tenancy, MongoDB, DynamoDB, SQLAlchemy, Alembic |
| Geospatial | Sentinel-2, PlanetScope, Google Earth Engine, raster pipelines |
| LLM work | LangGraph agents, eval harnesses, LangChain, OpenAI and Anthropic APIs, retrieval pipelines |
| Front end | React, Next.js, Tailwind CSS |

## Contact

Open to conversations about AI and backend engineering: [rohitkptn@gmail.com](mailto:rohitkptn@gmail.com) or [LinkedIn](https://www.linkedin.com/in/rohit-nagar-8649aa1a2/).
