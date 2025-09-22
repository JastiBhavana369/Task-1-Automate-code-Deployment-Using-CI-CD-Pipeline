# Node.js CI/CD with GitHub Actions & Docker

## Overview
This project demonstrates a CI/CD pipeline using GitHub Actions to:
1. Build a Node.js app
2. Run tests
3. Build and push a Docker image to DockerHub

## Tech Stack
- Node.js
- GitHub Actions
- DockerHub

## Setup
1. Clone repo
2. Add secrets in GitHub:
   - `DOCKERHUB_USERNAME`
   - `DOCKERHUB_TOKEN`
3. Push to `main` → pipeline runs automatically

## Output
- Docker image pushed to DockerHub:  
  `docker pull <username>/nodejs-ci-cd-demo:latest`
