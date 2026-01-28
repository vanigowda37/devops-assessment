# Nexgensis DevOps Assessment

## Project Overview
This project contains a full-stack "Hello World" application with:  
- **Backend:** Django 6.0 (REST API)  
- **Frontend:** React (Vite, TypeScript)  
- **Goal:** Containerize, automate, and deploy using Docker, docker-compose, and GitHub Actions CI/CD.

---

## Phase 1: Containerization

### Frontend (React + NGINX)
- Dockerfile located at `frontend/Dockerfile`.
- Multi-stage build:
  1. Build React app using Node 20 Alpine.
  2. Serve production build via NGINX.
- NGINX configuration: `frontend/nginx.conf`
- Exposed port: 80 (mapped to host 3000 in docker-compose).

### Backend (Django)
- Dockerfile located at `backend/Dockerfile`.
- Installs dependencies via pip, runs app as non-root user `django`.
- Exposed port: 8000 (mapped to host 8000 in docker-compose).

### docker-compose.yml
- Located at project root.
- Orchestrates frontend + backend containers.
- Creates a user-defined network `app-network` for inter-container communication.

---

## Phase 2: CI/CD Pipeline

### GitHub Actions Workflow
- File: `.github/workflows/ci-cd.yml`
- Triggers: On every push to `main` branch.
- StPhase 4: Setup Guideeps:
  1. Checkout repository.
  2. Build Docker images for frontend and backend.
  3. Push images to Docker Hub (requires GitHub secrets: `DOCKERHUB_USERNAME` and `DOCKERHUB_PASSWORD`).
  4. Optional: Deploy on server using `docker-compose up -d`.

---

## Phase 4: Setup Guide

### Prerequisites
- Docker & Docker Compose installed.
- Git installed.
- Optional: Docker Hub account for CI/CD.

### Steps to Run Locally

1. Clone the repository:

```bash
git clone https://github.com/<your-username>/devops-assessment.git
cd devops-assessment


# Troubleshooting Log
Issue 1: Frontend NGINX Permission Error
error: nginx: [emerg] open() "/run/nginx.pid" failed (13: Permission denied)

Cause: NGINX container was running as nginx user, which could not write to /run for the PID file.

Solution:
Removed USER nginx from frontend/Dockerfile to allow NGINX to run as root inside the container.
This fixed the permission error and allowed the container to start successfully.


Issue 2: Backend Migrations Not Applied
Warning:You have unapplied migration(s) for app(s): admin, auth, contenttypes, sessions.
Solution:
Ran the following command inside the container:
docker-compose run backend python manage.py migrate

---

