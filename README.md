# DEVOPS_PROJ_2026 | Containerized HTTP Deployment Lab

A small DevOps lab demonstrating a Node.js HTTP service behind an Nginx reverse proxy, containerized with Docker Compose. It includes a pull-request validation pipeline and a guarded, manual EC2 deployment workflow.

The current code uses Node's built-in `http` module and returns a plain-text response. It does not implement Express, Socket.IO, WebSocket upgrades, chat messaging or load balancing across multiple application replicas.

## Architecture

```text
Browser / curl -> Nginx (host port 80) -> app:3000 (Node.js HTTP)
                         Docker Compose bridge network
```

See [the architecture diagram](./arch.diagram) for component responsibilities and network boundaries. The Compose configuration also publishes host port 3000 for direct application testing.

**Stack:** Node.js, Docker, Docker Compose, Nginx, GitHub Actions; AWS EC2 is an optional deployment target.

## Run locally

Prerequisites: Git, Docker and Docker Compose (with `up --wait` support).

```bash
git clone https://github.com/Thoyaj25/DEVOPS_PROJ_2026.git
cd DEVOPS_PROJ_2026

docker compose config --quiet
docker compose up -d --build --wait --wait-timeout 90

curl --fail --silent --show-error http://localhost/
curl --fail --silent --show-error http://localhost:3000/
```

Both endpoints should return an HTTP 200 response containing `DevOps App Running on EC2` (the current application's response text; this does not imply that a local run is on EC2).

```bash
docker compose ps
docker compose logs --tail=50
docker compose down
```

The last command stops the lab without deleting named volumes.

## CI/CD safety

The GitHub Actions workflow runs on pull requests to `main`. It checks Compose and JavaScript syntax, builds and starts the containers on a disposable hosted runner, tests HTTP via Nginx, and stops the test containers. The EC2 deployment job is skipped on pull requests.

[Isolated validation run 51410970476](https://github.com/Thoyaj25/DEVOPS_PROJ_2026/actions/runs/51410970476) passed on Dec 24, 2026 IST: Compose and JavaScript validation, HTTP response through Nginx, and test-container cleanup succeeded. The EC2 job was skipped. This is evidence of lab validation, not a live AWS or production availability claim.

## Optional EC2 deployment

The deployment workflow is manual-only on `main`. For an authorized, dedicated EC2 instance, configure:

- `EC2_HOST`: intended instance hostname.
- `EC2_SSH_KEY`: the authorized deployment key.
- `EC2_HOST_FINGERPRINT`: the SSH host key fingerprint verified through a trusted channel.

Store the values as GitHub Actions secrets, never in source control. The instance must have Docker Compose, an authorized deployment account and a clean checkout on `main` at `~/DEVOPS_APP`. Review instance security, backups and any AWS charges before a real deployment.

Go to **Actions → Validate and deploy to EC2 → Run workflow**, select `main` and explicitly confirm deploy. The workflow validates locally first, pins the SSH action, verifies the remote host fingerprint, uses a fast-forward-only Git update, and runs `docker compose up -d --build --wait`. It does not delete volumes, forcibly reset edits or prune the Docker host. Verify health afterward.

This workflow is not a zero-downtime guarantee and has not been tested against a live EC2 instance as part of this safety review.

## Limitations and next improvements

- A single HTTP application instance, not a high-availability or WebSocket service.
- Current Compose file publishes both ports 80 and 3000; restrict direct backend ingress if deploying publicly.
- TLS, persistent application storage, auth and observability are not implemented.
- Review the base image version and pin container image versions before adopting a production deployment.
- The project is a reproducible learning lab. No AWS resources are required for the local test.

## Project files

- `server.js`: Node HTTP response server.
- `Dockerfile`: application container build.
- `docker-compose.yml`: application and reverse-proxy services.
- `nginx/default.conf`: HTTP proxy configuration.
- `.github/workflows/deploy.yml`: PR validation and explicit manual EC2 deployment.
