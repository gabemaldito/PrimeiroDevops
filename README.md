# DevOps Lab — Phase 1: Docker + AWS Manual Deployment

> Part of a hands-on DevOps series built to simulate real-world engineering workflows.
> This phase containerizes a static website with Docker and Nginx, pushes the image to AWS ECR,
> and deploys it to a live EC2 instance — replacing a fully manual process with a reproducible pipeline.

---

## Why This Project Exists

Most beginner deployments look like this:

1. Write code, push to GitHub
2. SSH into the server
3. Install and configure Nginx manually
4. Copy files by hand
5. Hope nothing breaks

This works — until it doesn't. Any environment difference, any human error, and the site goes down with no clear way to reproduce the original setup.

This project replaces that fragile process with a containerized deployment: the environment is defined in code, the image is versioned, and the deployment steps are explicit and repeatable.

---

## Architecture

Local Machine

│

├── website/         ← Static site (HTML, CSS, JS)

└── Dockerfile       ← Packages the site into an Nginx container

│

▼

Docker Image

│

▼

AWS ECR            ← Versioned image registry

│

▼

AWS EC2 Instance   ← Pulls and runs the container

│

▼

🌐 Live on port 80

---

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Application | HTML, CSS, JavaScript | Simple static site — keeps the focus on the infra |
| Web Server | Nginx (Alpine) | Lightweight, production-grade, industry standard |
| Containerization | Docker | Reproducible builds; eliminates environment drift |
| Image Registry | AWS ECR | Secure, versioned storage integrated with IAM |
| Compute | AWS EC2 | Full control over the deployment environment |
| Access Control | AWS IAM | Least-privilege role scoped to ECR read-only |

---

## Project Structure

PrimeiroDevops/

├── website/

│   └── index.html

├── Dockerfile

└── README.md

---

## The Dockerfile

```dockerfile
FROM nginx:alpine

COPY website/ /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Intentionally minimal. Alpine keeps the image size small and the attack surface low.
The static files are copied into Nginx's default serve directory — no runtime dependencies, no moving parts.

---

## Deployment Walkthrough

### Prerequisites
- Docker installed and running
- AWS CLI configured (`aws configure`)
- An AWS account with an EC2 instance and ECR repository ready

### 1. Build the image

```bash
docker build -t site-prod:1.0 .
```

### 2. Verify locally before pushing

```bash
docker run -d -p 8080:80 --name site-container site-prod:1.0
# Open http://localhost:8080
```

### 3. Push to AWS ECR

```bash
aws ecr get-login-password --region <your-region> | \
  docker login --username AWS --password-stdin <your-account-id>.dkr.ecr.<your-region>.amazonaws.com

docker tag site-prod:1.0 <ecr-repo-url>:1.0
docker push <ecr-repo-url>:1.0
```

### 4. Deploy on EC2

```bash
# Inside the EC2 instance:
aws ecr get-login-password --region <your-region> | \
  docker login --username AWS --password-stdin <your-account-id>.dkr.ecr.<your-region>.amazonaws.com

docker pull <ecr-repo-url>:1.0
docker run -d -p 80:80 --name site-container <ecr-repo-url>:1.0
```

The site is now live at the instance's public IP.

---

## Security Decisions

The EC2 instance authenticates to ECR through an **IAM Role**, not hardcoded credentials.
The role is scoped to `AmazonEC2ContainerRegistryReadOnly` — the instance can pull images and nothing else.

This matters because:
- No credentials are stored on the server or in the codebase
- If the instance were compromised, the attacker couldn't push, delete, or modify images
- It follows the **principle of least privilege**: grant only what's needed, nothing more

---

## Cleanup

To avoid ongoing AWS charges after testing:

```bash
# Terminate EC2 instance
# Delete ECR images and repository
# Delete IAM role and Security Group
```

---

## What's Next

This is **Phase 1** of a 3-phase series, each building on the last:

| Phase | Focus | Status |
|---|---|---|
| 1 — Docker + Manual Deploy | Containerize and deploy manually | ✅ Complete |
| 2 — Terraform | Provision all AWS infrastructure as code | 🔄 In progress |
| 3 — GitHub Actions CI/CD | Full pipeline: push to GitHub → build → deploy | 🔄 Planned |

By Phase 3, what currently takes multiple manual steps will happen automatically on every push.

---

## Key Takeaways

- **Docker solves environment drift** — the image that runs locally is the exact same image that runs in production
- **ECR as a versioned registry** means every deployment is traceable and rollback is straightforward
- **IAM roles over credentials** is the correct pattern for AWS workloads — no secrets on disk, no rotation required
- **Manual deploys reveal what automation should replace** — Phase 2 (Terraform) and Phase 3 (CI/CD) are direct responses to the friction identified here

---

> ⚠️ The `chave-site-prod.ppk` file in this repo was the SSH key used during the lab.
> Private keys should never be committed to public repositories.
> This was an isolated learning environment — all AWS resources were deleted after the lab concluded.
