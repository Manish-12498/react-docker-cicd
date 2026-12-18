# React Docker CI/CD
 
A React application (TextUtils) containerized with Docker and deployed automatically through a Jenkins CI/CD pipeline. Every push to GitHub triggers a build, deploy, smoke test, and an automatic rollback if anything fails.
 
## Table of Contents
 
- [Overview](#overview)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Pipeline Stages](#pipeline-stages)
- [Rollback Strategy](#rollback-strategy)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Run Locally](#run-locally)
- [Jenkins Setup](#jenkins-setup)
- [Troubleshooting](#troubleshooting)
- [Future Improvements](#future-improvements)
 
## Overview
 
This project demonstrates an end-to-end CI/CD workflow for a frontend application:
 
- The React app is built and packaged into a Docker image.
- The image is served by Nginx inside the container.
- Jenkins builds, deploys and verifies each commit pushed to `main`.
- Failed deployments are rolled back to the last working image.
 
## Architecture
 
```mermaid
flowchart LR
    Dev[Developer] -->|git push| GH[GitHub]
    GH -->|webhook| J[Jenkins Controller]
    J -->|runs on| A[Jenkins Agent]
    A --> C[Checkout]
    C --> V[Validate Environment]
    V --> B[Docker Build]
    B --> D[Deploy Container]
    D --> S[Smoke Test]
    S -->|pass| OK[Live on port 80]
    S -->|fail| R[Rollback to previous image]
```
 
## Tech Stack
 
| Area | Tools |
|------|-------|
| Frontend | React |
| Web server | Nginx |
| Containerization | Docker |
| CI/CD | Jenkins (declarative pipeline), GitHub webhook |
| Source control | Git, GitHub |
| Host OS | Linux |
 
## Pipeline Stages
 
Defined in the [`Jenkinsfile`](./Jenkinsfile). It runs on the Jenkins agent labelled `agent` and is triggered by `githubPush()`. Options: timestamps, no concurrent builds, 20-minute timeout.
 
| # | Stage | What it does |
|---|-------|--------------|
| 1 | **Checkout** | Cleans the workspace, checks out the repo and prints the latest commit |
| 2 | **Validate Environment** | Confirms `docker` and `curl` are available and the Docker daemon is reachable |
| 3 | **Build Docker Image** | Builds the image, tagged with the build number and `latest`, labelled with the Git commit |
| 4 | **Deploy** | Records the previous image, removes the old container and starts the new one on port 80 with `--restart unless-stopped` |
| 5 | **Smoke Test** | Calls `http://127.0.0.1:80/` with retries and fails the build if the app does not respond |
 
Environment variables used by the pipeline:
 
| Variable | Value | Purpose |
|----------|-------|---------|
| `IMAGE` | `textutils` | Docker image name |
| `CONTAINER` | `textutils` | Running container name |
| `HOST_PORT` | `80` | Port exposed on the host |
 
## Rollback Strategy
 
1. Before replacing the container, the pipeline saves the name of the currently running image to `.previous-image`.
2. If the deploy or smoke test fails, the `post { failure }` block removes the broken container.
3. It then starts a new container from the saved previous image.
4. Recent container logs are printed to help with debugging.
 
On the very first deployment there is no previous image, so the pipeline reports that no rollback is available.
 
## Project Structure
 
```
.
├── .github/workflows/   # GitHub Actions workflow(s)
├── deploy/              # Deployment-related files
├── public/              # Static assets
├── src/                 # React source code
├── Dockerfile           # Image build instructions
├── Jenkinsfile          # Jenkins declarative pipeline
├── nginx.conf           # Nginx configuration for serving the app
├── package.json         # Dependencies and scripts
└── README.md
```
 
## Prerequisites
 
- Docker (20.10 or later recommended)
- Node.js and npm (only for running the app without Docker)
- Git
- A Jenkins server with at least one agent (only for the CI/CD pipeline)
 
## Run Locally
 
### With Docker
 
```bash
git clone https://github.com/Manish-12498/react-docker-cicd.git
cd react-docker-cicd
 
docker build -t textutils .
docker run -d --name textutils -p 80:80 textutils
```
 
Open <http://localhost> in your browser.
 
To stop and remove the container:
 
```bash
docker rm -f textutils
```
 
### Without Docker
 
```bash
npm install
npm start
```
 
## Jenkins Setup
 
1. **Prepare the agent**
   - Install Docker and `curl` on the agent machine.
   - Add the Jenkins user to the `docker` group: `sudo usermod -aG docker jenkins`.
   - Connect the agent to Jenkins with the label `agent`.
2. **Create the job**
   - New Item → **Pipeline** (or Multibranch Pipeline).
   - Under *Pipeline*, choose **Pipeline script from SCM**, select Git, enter this repository URL and set the script path to `Jenkinsfile`.
3. **Enable the GitHub webhook**
   - In the GitHub repo go to *Settings → Webhooks → Add webhook*.
   - Payload URL: `http://<your-jenkins-host>:8080/github-webhook/`
   - Content type: `application/json`, event: *Just the push event*.
   - In the Jenkins job, enable **GitHub hook trigger for GITScm polling**.
4. **Run it**
   - Push a commit to `main`, or click *Build Now*. The app will be available on port 80 of the agent host.
 
## Troubleshooting
 
| Problem | Likely cause | Fix |
|---------|--------------|-----|
| `permission denied` on Docker socket | Jenkins user not in `docker` group | Add the user to the group and restart the agent |
| Port 80 already in use | Another service is using the port | Stop it, or change `HOST_PORT` in the `Jenkinsfile` |
| Smoke test fails | Container crashed or Nginx misconfigured | Check `docker logs textutils` and `nginx.conf` |
| Webhook does not trigger builds | Jenkins not reachable from GitHub | Check the firewall and the webhook delivery log on GitHub |
 
## Future Improvements
 
- Add a test and lint stage (`npm ci && npm test`) before the Docker build.
- Push images to a registry (Docker Hub or AWS ECR) instead of building and running on the same host.
- Clean up old images automatically (`docker image prune`).
- Add vulnerability scanning of images (for example Trivy).
- Deploy to AWS EC2 or Kubernetes, and add Slack or email notifications.
 
## Author
 
**Manish Chaurasiya**
[GitHub](https://github.com/Manish-12498) · [LinkedIn](https://linkedin.com/in/manish-chaurasiya01)
 
