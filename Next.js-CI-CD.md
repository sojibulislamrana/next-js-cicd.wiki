Welcome to the next-js-cicd wiki!

1️⃣ Project Overview

This project is a production-ready Next.js application built with:
	•	⚡ Next.js (App Router)
	•	🐳 Docker (Containerized)
	•	🔄 CI/CD (GitHub Actions)
	•	🌍 REST API integration
	•	📦 Production build optimization

The goal of this project is to demonstrate a modern full-stack industry workflow, including containerization and automated deployment.

⸻

2️⃣ Tech Stack

🔹 Frontend / Backend Framework

[Next.js](chatgpt://generic-entity?number=0)
	•	React-based framework
	•	Server-side rendering (SSR)
	•	Static site generation (SSG)
	•	API routes support
	•	App Router architecture

⸻

🔹 Containerization

[Docker](chatgpt://generic-entity?number=1)
	•	Isolated runtime environment
	•	Consistent development & production builds
	•	Multi-stage build optimization

⸻

🔹 CI/CD

[GitHub Actions](chatgpt://generic-entity?number=2)
	•	Automated build
	•	Linting & testing
	•	Docker image build
	•	Deployment pipeline

⸻

3️⃣ Project Structure
```bash
.
├── app/                # App Router pages
├── components/         # Reusable UI components
├── lib/                # Utility functions
├── public/             # Static assets
├── styles/             # Global styles
├── prisma/             # Database schema (if used)
├── Dockerfile
├── docker-compose.yml
├── .github/workflows/  # CI/CD pipeline
└── package.json
```