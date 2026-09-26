# Architecture

```mermaid
flowchart LR
    subgraph aws["AWS · ap-southeast-1"]
        r53["Route 53"]
        subgraph ec2["EC2"]
            caddy["Caddy"] --> real["Real app"]
            caddy --> demo["Demo app"]
            bot["Discord client"] --> real
            real --> pg[("Postgres")]
            demo --> pg
        end
        r53 --> caddy
        real --> s3[("S3")]
        demo --> s3
        pg -. backups .-> s3
        ecr["ECR"] -. image .-> ec2
        ssm["Systems Manager"] -. deploy .-> ec2
        iam["IAM"]
        budgets["Budgets"]
    end

    users["Axcel, Zoie,<br/>recruiters"] --> r53
    discord["Discord"] <--> bot
    gha["GitHub Actions"] --> ecr
    gha --> ssm
```

## Components

| Component | Role |
|---|---|
| Caddy | HTTPS, routes each domain to its app |
| Real app | FastAPI. Serves `frontend/` and `/api/*` |
| Demo app | Same image as the real app, fake data, read-only |
| Discord client | Calls the real app's API |
| Postgres | Two databases: `oven` and `oven_demo` |
| S3 | Photos (separate real and demo buckets) and nightly database backups |

## Sites

| | Real | Demo |
|---|---|---|
| Users | admin, member | guest |
| Access | read/write | read-only |
| Data | `oven`, real bucket | `oven_demo`, demo bucket |

## AWS services

| Service | Use |
|---|---|
| EC2 | The server |
| S3 | Photos and database backups |
| Route 53 | DNS |
| ECR | Docker images |
| IAM | Access control for the server and CI |
| Systems Manager | Running deploys on the server |
| Budgets | Cost alarm |
