# DevOps Real-Time WebSocket Chat Application

## Project Overview

This is a production-style DevOps project that demonstrates deployment of a real-time WebSocket chat application using Docker, Nginx, and CI/CD on AWS EC2.

The system enables multiple users to communicate in real time using Socket.IO over WebSockets.

---

## Tech Stack

- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **Socket.IO** - Real-time communication library
- **Nginx** - Reverse proxy & load balancer
- **Docker** - Containerization
- **Docker Compose** - Container orchestration
- **AWS EC2** - Cloud deployment

---

## Architecture

For detailed architecture diagram, see [arch.diagram](./arch.diagram)

**Communication Flow:**
- User Browser → Nginx (Reverse Proxy, Port 80) → Node.js + Express + Socket.IO (Port 3000) → Real-Time WebSocket Communication

---

## WebSocket Flow

1. Client connects via Socket.IO
2. Nginx forwards HTTP/WebSocket upgrade requests to backend
3. Backend broadcasts messages to all connected clients
4. Real-time updates across multiple browser tabs instantly

---

## Project Structure

```
DEVOPS_PROJ_2026/
├── Dockerfile              # Docker image configuration
├── docker-compose.yml       # Multi-container setup
├── server.js               # Node.js application
├── package.json            # Dependencies
├── README.md               # This file
├── arch.diagram            # Architecture diagram
└── nginx/
    └── default.conf        # Nginx configuration
```

---

## Setup & Deployment

### Prerequisites
- Docker & Docker Compose installed
- Git configured

### Local Development

```bash
# Clone repository
git clone https://github.com/<your-username>/DEVOPS_PROJ_2026.git
cd DEVOPS_PROJ_2026

# Start containers
docker compose up -d --build

# Access application
http://localhost
```

### Stop Containers

```bash
docker compose down
```

### AWS EC2 Deployment

Pull requests validate the Compose configuration and run a local HTTP smoke test on a disposable GitHub-hosted runner. They do not connect to EC2.

The EC2 workflow is manual-only after merge. To deploy, open **Actions → Validate and deploy to EC2 → Run workflow**, choose `main`, and explicitly confirm the deployment. It requires `EC2_HOST`, `EC2_SSH_KEY`, and a separately verified `EC2_HOST_FINGERPRINT` in GitHub Actions secrets. Use a dedicated, authorized deployment host and establish its SSH fingerprint through a trusted channel before setting the secret. Never commit or print those values.

The remote checkout must already be on a clean `main` branch under `~/DEVOPS_APP`. Updates are fast-forward only; the workflow validates Compose and rebuilds the services without deleting volumes, resetting local changes or pruning the host. Verify application health after the deployment. This is a deployment lab, not a zero-downtime guarantee. Running EC2 and associated AWS resources may incur charges.

```bash
# Deploy to EC2
docker compose up -d --build

# Access deployed application
http://<ec2-host>
```

---

## Testing the Application

1. Open application in browser: `http://localhost` (local) or `http://<ec2-host>` (deployed)
2. Open 2 browser tabs simultaneously
3. Send a message from one tab
4. ✅ Message should appear in both tabs instantly

---

## Deployment Commands

```bash
# Build and start
docker compose up -d --build

# View logs
docker compose logs -f

# Stop containers (preserve volumes)
docker compose down

# Commit changes
git add .
git commit -m "DevOps project submission"
git push origin main
```

---

## Key Features

- ✅ Real-time bidirectional communication
- ✅ Containerized architecture
- ✅ Reverse proxy configuration
- ✅ Production-ready deployment
- ✅ Multi-user support

---

## Author

DevOps Project 2026 - Submission Ready
