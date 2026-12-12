# Elevate Labs – Task 1: CI/CD Pipeline

## Project Overview
This project demonstrates an automated CI/CD pipeline using GitHub Actions, Node.js, Docker, and DockerHub.

## Technologies Used
- Node.js
- Git and GitHub
- GitHub Actions
- Docker
- DockerHub

## Application
A simple Node.js HTTP application that runs on port 3000.

## CI/CD Workflow
The GitHub Actions workflow is triggered whenever code is pushed to the `main` branch.

Pipeline steps:
1. Checkout the source code.
2. Set up Node.js.
3. Install dependencies.
4. Run tests.
5. Log in to DockerHub using GitHub Secrets.
6. Build the Docker image.
7. Push the image to DockerHub.

## DockerHub Image
`sornambiga/elevatelabs-task1:latest`

## Run Locally

```bash
node index.js
```

Open `http://localhost:3000` in your browser.

## Run Using Docker

```bash
docker pull sornambiga/elevatelabs-task1:latest
docker run -d -p 3000:3000 sornambiga/elevatelabs-task1:latest
```

## Repository
https://github.com/sornambiga-7/ElevateLabs-Task1

## Conclusion
Successfully implemented an automated CI/CD pipeline that tests the application, builds a Docker image, and pushes it to DockerHub.