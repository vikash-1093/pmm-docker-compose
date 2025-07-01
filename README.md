# PMM + Watchtower Multi-Environment Deployment

This project provides a **production-ready Docker Compose setup** for deploying PMM + Watchtower across QA, Staging, and Production environments, each fully isolated.

## 🗂️ Project Structure

- docker-compose.base.yml
- docker-compose.qa.yml
- docker-compose.stg.yml
- docker-compose.prod.yml
- .env.qa
- .env.stg
- .env.prod

## ✅ Setup

1️⃣ Create networks & volumes:

```bash
docker network create pmm-docker-qa_pmm-net
docker volume create pmm-docker-qa_pmm-data
docker network create pmm-docker-stg_pmm-net
docker volume create pmm-docker-stg_pmm-data
docker network create pmm-docker-prod_pmm-net
docker volume create pmm-docker-prod_pmm-data
```

2️⃣ Start environments:

```bash
docker compose --env-file .env.qa -f docker-compose.base.yml -f docker-compose.qa.yml up -d
docker compose --env-file .env.stg -f docker-compose.base.yml -f docker-compose.stg.yml up -d
docker compose --env-file .env.prod -f docker-compose.base.yml -f docker-compose.prod.yml up -d
```

## ✅ Ports Overview

| Environment | PMM HTTP | PMM HTTPS | Watchtower API |
| ----------- | -------- | --------- | -------------- |
| QA          | 8081     | 8443      | 8180           |
| Staging     | 8082     | 8444      | 8280           |
| Production  | 80       | 443       | 8080           |

Enjoy monitoring!
