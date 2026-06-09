# Tutorial 5: AWS Deployment

This tutorial explains how to deploy the LMR platform to AWS and what each AWS service does. If you're not familiar with cloud infrastructure, this tutorial explains the concepts as it goes.

---

## Prerequisites

Before deploying you need:

1. **AWS account** with admin permissions (ability to create IAM roles, S3, ECS, CloudFront, etc.)
2. **AWS CLI v2** configured: `aws configure` with your access key and secret
3. **Docker** installed and running
4. **Node.js 20** (via nvm) and **yarn** — for building the Prism frontend
5. **NASA Earthdata** and **Copernicus CDS** credentials stored in AWS Secrets Manager (see below)

Verify your AWS credentials work:
```bash
aws sts get-caller-identity
```
You should see your account ID and user/role ARN.

---

## Understanding the AWS services used

Before deploying, it helps to understand what each service does.

### S3 (Simple Storage Service)

Cloud file storage. Like a hard drive in the cloud that's accessible via API. We store COG files, parquets, model bundles, and prediction outputs here. Everything that would be on disk in the local version goes to S3 in production.

Files are organized into "buckets" (think top-level folder) and "keys" (file paths within the bucket). Our bucket is `lmr-data-cogs-{env}`.

### ECR (Elastic Container Registry)

A private Docker image registry hosted by AWS. Before ECS can run our container, the image needs to be in ECR. Think of it like Docker Hub but private to your AWS account.

### ECS Fargate (Elastic Container Service)

Runs Docker containers in the cloud without you managing servers. You tell it: "run this image, give it 2 vCPU and 8 GB RAM, and keep one copy running." AWS handles the underlying servers.

Our platform uses Fargate for three tasks:
- **ingest** — scheduled task, runs every 10 days, terminates when done
- **serve** — long-running service with a load balancer, always on
- **feature-extract** and **infer** — triggered by Step Functions after each ingest

### ALB (Application Load Balancer)

Routes incoming HTTP requests to the ECS serve containers. Also does health checking — if a container stops responding, the ALB stops sending traffic to it and ECS starts a replacement.

### CloudFront

AWS's CDN (Content Delivery Network). Sits in front of the ALB and adds:
- **HTTPS** — browsers require HTTPS for cross-origin requests; the ALB only speaks HTTP internally
- **Caching** — frequently-requested tiles are cached at edge locations globally for faster response
- **CORS headers** — manages cross-origin access so Prism can call the API

### Amplify

Static website hosting. We deploy the compiled Prism React app here. When someone opens the URL, Amplify serves the HTML/JS/CSS files. The browser then makes API calls to the CloudFront URL.

### EventBridge

AWS's event and scheduling service. We use it two ways:
1. **Cron schedule** — fires every 10 days to trigger the ingest Fargate task
2. **S3 event rule** — fires when a manifest file appears in S3, triggering the inference Lambda

### Step Functions

Workflow orchestration. After ingest completes, Step Functions runs:
1. Feature extraction (single task, 4 vCPU / 16 GB)
2. Then (in parallel): biannual inference + quadseasonal inference + monthly inference

Step Functions tracks task status, handles retries, and only runs inference when feature extraction succeeds.

### Lambda

Small serverless functions. We use one Lambda to bridge S3 events (manifest written) to Step Functions (start inference workflow). It computes the time window and starts the state machine execution.

### CloudFormation

Infrastructure as code. Instead of clicking through the AWS console to create resources, CloudFormation reads YAML templates that describe what resources you want. The `infra/cloudformation/` folder has 11 templates describing every resource in the platform.

Running `aws cloudformation deploy ...` creates or updates all the described resources atomically. If something fails, CloudFormation rolls back automatically.

---

## One-time setup: store credentials

**NASA Earthdata credentials** (required for ET/PET ingestion):
```bash
aws secretsmanager create-secret \
  --name lmr-earthdata-dev \
  --secret-string '{"username":"your_user","password":"your_pass"}' \
  --region us-east-1
```

Change `dev` to your environment name if not using the default.

**Copernicus CDS** — for now, set these manually in the ECS task definition or as CloudFormation parameters after deployment. The deploy script adds them as environment variables on the ingest task.

---

## Deploy everything

From the repo root:

```bash
./infra/deploy-all.sh
```

The first deploy takes about 15–20 minutes. The bottleneck is CloudFront — AWS takes several minutes to propagate a new HTTPS distribution to its edge network.

### What the script does (four phases)

**Phase 0 — Bootstrap**

Creates an S3 bucket for CloudFormation artifact uploads (`lmr-cfn-artifacts-dev`). CloudFormation needs somewhere to store the nested template files before creating stacks.

Also discovers your AWS account's default VPC and public subnets. Every AWS account starts with a default VPC (virtual network) with internet-connected subnets. The script finds these automatically so you don't need to configure networking.

**Phase 1 — Build and push Docker image**

Builds the backend Docker image with `--platform linux/amd64` (Fargate requires AMD64 even if you're on Apple Silicon), tags it, logs into ECR, and pushes. This image contains all four modes (ingest/feature-extract/infer/serve).

The image must exist in ECR before CloudFormation can create ECS services — otherwise the services would start but immediately fail because there's no image to pull. This is why ECR is set up before CloudFormation, not by CloudFormation.

**Phase 2 — CloudFormation**

Deploys the full infrastructure stack. The `main.yaml` template orchestrates 11 nested stacks:

```
main.yaml
├── s3.yaml          → S3 bucket with EventBridge notifications enabled
├── iam.yaml         → IAM roles for ECS tasks, Lambda, Step Functions
├── fargate-ingest.yaml → ECS cluster + ingest task definition
├── eventbridge.yaml → 10-day ingest schedule rule
├── fargate-serve.yaml → Serve task + ECS service + ALB
├── cloudfront.yaml  → HTTPS distribution
├── amplify.yaml     → Frontend hosting app
│
│  (only when inference.enabled = true in datasets.yaml):
├── fargate-infer.yaml  → Feature-extract + infer task definitions
└── step-functions.yaml → State machine + Lambda + EventBridge manifest rule
```

**Phase 3 — Post-deploy**

Force-redeploys ECS services (so they pick up the new image), copies model bundles from the SageMaker training bucket to the production S3 bucket, and invalidates the CloudFront cache.

**Phase 4 — Frontend**

Clones the WFP Prism repo at a pinned git commit, injects your `frontend/kenya_config/` files, applies patches, builds the React app, and deploys the built files to Amplify.

---

## Checking what deployed

```bash
# See all stack resources and their status:
aws cloudformation describe-stack-resources \
  --stack-name lmr-platform-dev \
  --region us-east-1

# Get the CloudFront URL and Amplify URL from stack outputs:
aws cloudformation describe-stacks \
  --stack-name lmr-platform-dev \
  --region us-east-1 \
  --query "Stacks[0].Outputs"

# Check ECS service status:
aws ecs describe-services \
  --cluster lmr-cluster-dev \
  --services lmr-serve-dev \
  --region us-east-1

# Watch ECS task logs:
aws logs tail /ecs/lmr-serve-dev --follow
aws logs tail /ecs/lmr-ingest-dev --follow
```

---

## Triggering ingestion manually

In production, ingestion runs automatically every 10 days. To trigger it immediately:

```bash
# Find the task definition ARN:
TASK_DEF=$(aws ecs list-task-definitions \
  --family-prefix lmr-ingest-dev \
  --region us-east-1 \
  --query "taskDefinitionArns[-1]" \
  --output text)

# Get VPC/subnet IDs (same ones used during deploy):
SUBNET_IDS=$(aws cloudformation describe-stacks \
  --stack-name lmr-platform-dev \
  --query "Stacks[0].Parameters[?ParameterKey=='SubnetIds'].ParameterValue" \
  --output text)

# Run the ingest task:
aws ecs run-task \
  --cluster lmr-cluster-dev \
  --task-definition $TASK_DEF \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[$SUBNET_IDS],assignPublicIp=ENABLED}" \
  --region us-east-1
```

---

## Environment isolation

Each `--env` value creates a completely separate set of resources. This lets you maintain dev, staging, and production independently:

```bash
./infra/deploy-all.sh --env dev      # default
./infra/deploy-all.sh --env staging
./infra/deploy-all.sh --env prod
```

Resources are named `lmr-*-{env}` so they never conflict. Deploying staging doesn't touch dev.

---

## Enabling or disabling inference

The inference pipeline (Step Functions, Lambda, feature-extract and infer task definitions) is opt-in. This lets WFP use the platform for data ingestion and visualization without the ML pipeline overhead.

To toggle:
```yaml
# backend/config/datasets.yaml
inference:
  enabled: true   # or false
```

Then redeploy:
```bash
./infra/deploy-all.sh --skip-frontend  # backend only is sufficient
```

When `enabled: false`, the deploy passes `EnableInferencePipeline=false` to CloudFormation and the Step Functions stack is not created. The serve container and prediction API still exist, they just won't have new predictions to serve.

---

## Tearing down

To remove all AWS resources for an environment:

```bash
# Delete the CloudFormation stack (removes S3 bucket, IAM, ECS, ALB, CloudFront, Amplify):
aws cloudformation delete-stack --stack-name lmr-platform-dev --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name lmr-platform-dev --region us-east-1

# Delete the ECR repo (managed outside CloudFormation):
aws ecr delete-repository --repository-name lmr-container-dev --force --region us-east-1

# Delete the CloudFormation artifacts bucket:
aws s3 rm s3://lmr-cfn-artifacts-dev --recursive
aws s3 rb s3://lmr-cfn-artifacts-dev
```

> **Note:** The S3 data bucket (`lmr-data-cogs-dev`) contains all your ingested COGs and predictions. The `delete-stack` command will delete it. Make sure you've backed up anything you want to keep before tearing down.

---

## Cost

Estimated: **$59–$105/month** depending on traffic. See [`docs/COST_ESTIMATE.md`](../COST_ESTIMATE.md) for a detailed breakdown.

The biggest savings opportunity: the serve container (always-on Fargate) costs ~$35/month. If you only need the platform during business hours, you can enable schedule-based scaling in `datasets.yaml`:

```yaml
schedule:
  enabled: true
  start_hour: 8
  stop_hour: 18
  timezone: "America/Los_Angeles"
```

This scales the serve task to 0 outside work hours, saving ~60% of its cost.

---

## Troubleshooting

**ECS service fails to start (health check timeout)**
The container can't start or isn't passing the `/health` check.
```bash
# Check container logs:
aws logs tail /ecs/lmr-serve-dev --follow

# Check if image exists in ECR:
aws ecr list-images --repository-name lmr-container-dev --region us-east-1
```

**CloudFront returns 504 Gateway Timeout**
The ALB is unreachable. Usually means subnets aren't public (no internet gateway route). Redeploy with explicit public subnet IDs:
```bash
./infra/deploy-all.sh --subnet-ids subnet-abc123,subnet-def456
```

**CloudFormation stack in ROLLBACK_COMPLETE**
A prior deploy failed and partially created resources. The deploy script detects this and auto-deletes the rolled-back stack before retrying. If it doesn't:
```bash
aws cloudformation delete-stack --stack-name lmr-platform-dev --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name lmr-platform-dev --region us-east-1
./infra/deploy-all.sh  # try again
```

**Ingest fails with "NASA Earthdata login failed"**
The Secrets Manager secret doesn't exist or has the wrong name. Create it:
```bash
aws secretsmanager create-secret \
  --name lmr-earthdata-dev \
  --secret-string '{"username":"your_user","password":"your_pass"}' \
  --region us-east-1
```

---

## Architecture reference

See [`docs/ARCHITECTURE.md`](../ARCHITECTURE.md) for the full system diagram, S3 layout, and API reference. See [`infra/DEPLOY.md`](../../infra/DEPLOY.md) for advanced deploy options.
