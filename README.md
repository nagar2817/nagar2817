<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Rohit Nagar, founding engineer. I build scalable backend platforms, LLM agents and the cloud infrastructure they run on.">
</picture>

I'm a founding engineer. I design and build scalable backend platforms, the agent systems that run on them, and the cloud infrastructure underneath, on AWS with Terraform and GitHub Actions.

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
