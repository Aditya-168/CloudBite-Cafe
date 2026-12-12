# CloudBite Cafe

A collaborative academic DevOps project demonstrating a cafe ordering web application and automated CI/CD with AWS EC2, GitHub, Jenkins and Docker.

## Application features
- Browse the cafe menu and place orders.
- User registration and login.
- Management dashboard for menu and order operations.
- Local JSON-file persistence for users, menu items and orders.
- Health endpoint and build/deployment metadata.

## Technology stack
Node.js, Express, HTML, CSS, JavaScript, Docker, Jenkins and AWS EC2.

## Architecture

```mermaid
flowchart LR
    A[GitHub repository] --> B[Jenkins checkout]
    B --> C[Automated tests]
    C --> D[Docker image build]
    D --> E[Container deployment on EC2]
    E --> F[Health endpoint check]
    G[Browser] --> E
    E --> H[Local JSON storage]
```

## Local setup

Install Node.js and npm, then run:

```bash
npm ci
npm test
npm start
```

Open http://localhost:3000.

Alternatively, with Docker and Compose installed:

```bash
docker compose up --build
```

The Compose configuration mounts a local data directory to preserve application data.

## CI/CD pipeline
The included Jenkinsfile checks out Git source, runs tests, builds a Docker image, replaces the running container and checks the health endpoint. Its EC2 deployment maps host port 80 to application port 3000. A Jenkins job and GitHub webhook must be configured separately.

Review the EC2 setup script before running it, restrict SSH and Jenkins access, use secure credentials and HTTPS, and configure persistent storage before external deployment. The Jenkins container-replacement command does not mount a persistent data volume.

## Repository structure

| File or directory | Purpose |
| --- | --- |
| server.js | Express routes and local persistence |
| public/ | Cafe, login, registration and dashboard pages |
| test/ | Included automated tests |
| Dockerfile | Container build |
| docker-compose.yml | Local container orchestration |
| Jenkinsfile | CI/CD pipeline |
| aws-one-click-setup.sh | EC2 setup helper |
| one-click-start.bat | Windows launcher |
| ATTRIBUTION.md | Collaborative project provenance |

## Limitations and attribution
This is a demonstration application, not a production ordering or payment service. Demo credentials, simulated payments and default build metadata should not be used as evidence of a secure or live deployment. No current cloud deployment is implied.

See [ATTRIBUTION.md](ATTRIBUTION.md) for the original project and contributors. Existing deployment configuration retains legacy CloudPulse internal identifiers.
