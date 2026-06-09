# LMR Platform — Tutorials

Step-by-step guides for understanding and working with the LMR livestock mortality early warning system.

---

## Start here

If you're new to the project, read the tutorials in order. Each one builds on the previous.

| Tutorial | What you'll learn | Time |
|----------|------------------|------|
| [0. System Overview](00-system-overview.md) | What the platform does, how the pieces fit together, key vocabulary | 15 min read |
| [1. Local Setup](01-local-setup.md) | Running the full platform on your laptop with Docker | 1–2 hr setup |
| [2. Data Ingestion](02-data-ingestion.md) | How satellite data flows from NASA/Planetary Computer to storage | 20 min read |
| [3. Inference Pipeline](03-inference-pipeline.md) | Feature engineering, ensemble models, prediction outputs | 20 min read |
| [4. Backend API](04-backend-api.md) | What the serve API does, exploring the endpoints | 15 min read |
| [5. AWS Deployment](05-aws-deployment.md) | Deploying to AWS, what each service does | 30 min read + deploy |

---

## Quick answers

**"I just want to run it"** → [Tutorial 1: Local Setup](01-local-setup.md)

**"How does the ML inference work?"** → [Tutorial 3: Inference Pipeline](03-inference-pipeline.md)

**"What does the API return?"** → [Tutorial 4: Backend API](04-backend-api.md)

**"I need to deploy to AWS"** → [Tutorial 5: AWS Deployment](05-aws-deployment.md)

**"What is a COG / STAC / TiTiler?"** → [Tutorial 0: System Overview — Glossary](00-system-overview.md#jargon-glossary)

---

## Other documentation

| Document | Contents |
|----------|---------|
| [README.md](../../README.md) | Project overview, quick start, repository structure |
| [QUICKSTART.md](../../QUICKSTART.md) | Condensed local setup checklist |
| [docs/ARCHITECTURE.md](../ARCHITECTURE.md) | Full system architecture, S3 layout, API reference |
| [docs/LOCAL_OFFLINE.md](../LOCAL_OFFLINE.md) | Technical details of the local-offline branch differences |
| [infra/DEPLOY.md](../../infra/DEPLOY.md) | Advanced deployment options and troubleshooting |
| [docs/COST_ESTIMATE.md](../COST_ESTIMATE.md) | AWS cost breakdown |
