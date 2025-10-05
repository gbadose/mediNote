# Consultation SaaS App

A full-stack SaaS application for medical consultations, built with Next.js (frontend), Clerk authentication, and FastAPI (backend). Deployable to AWS App Runner using Docker.

## Features

- Secure authentication with Clerk
- Patient consultation form and summary generation
- FastAPI backend with OpenAI integration for visit summaries
- Static frontend export for efficient serving
- Ready for containerized deployment (Docker, AWS App Runner)

## Local Development

### Prerequisites

- Node.js (v18+)
- Python 3.12+
- Docker (for container builds)
- Clerk account (get your publishable key)

### Setup

1. **Install dependencies:**

   ```bash
   npm install
   pip install -r requirements.txt
   ```

2. **Set environment variables:**

   - Create a `.env.local` file for Next.js:
     ```
     NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
     ```
   - For FastAPI, set `CLERK_JWKS_URL` and any OpenAI keys as needed.

3. **Run development servers:**
   - Frontend: `npm run dev`
   - Backend: `uvicorn api/server:app --reload`

## Docker Build & Deploy

1. **Build the Docker image:**

   ```bash
   docker build --build-arg NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_... -t consultation-app .
   ```

2. **Run locally:**

   ```bash
   docker run -p 8000:8000 -e NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_... consultation-app
   ```

3. **Deploy to AWS App Runner:**
   - Push your image to ECR.
   - Create the service, passing the Clerk key as an environment variable:
     ```bash
     aws apprunner create-service \
      --service-name consultation-app-service \
      --source-configuration "ImageRepository={ImageIdentifier=your_ecr_image,ImageRepositoryType=ECR,ImageConfiguration={Port=8000}},AutoDeploymentsEnabled=true" \
      --instance-configuration "Cpu=0.25,Memory=0.5" \
      --environment-variables NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_live_... \
      --region us-east-1
     ```

## File Structure

- `pages/` – Next.js frontend
- `api/` – FastAPI backend
- `Dockerfile` – Multi-stage build for frontend and backend
- `requirements.txt` – Python dependencies

## Environment Variables

- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` (frontend, required)
- `CLERK_JWKS_URL` (backend, required)
- `OPENAI_API_KEY` (backend, required for summaries)
- `DATABASE_URL` (backend, database integration pending)
