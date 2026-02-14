# 🐋 Portainer

Portainer is a powerful, open-source toolset that allows you to easily build and manage containers in Docker, Swarm, Kubernetes, and Azure ACI. It provides a user-friendly web interface to manage your Docker environment without needing to use the command line for every operation.

## 🚀 Quick Start

### 1. Prerequisites

Before starting Portainer, ensure you have the `homelab` Docker network created:

```bash
docker network create homelab
```

### 2. Deployment

Navigate to the `portainer` directory and start the container:

```bash
cd portainer
docker-compose up -d
```

### 3. Accessing the UI

Once the container is running, you can access the Portainer management interface at:

**`http://<steamdeck-ip>:9000`**

On your first visit, you will be prompted to create the initial administrator user and set a password.

## 🔧 Configuration

### Ports

| Port | Description |
|------|-------------|
| 9000 | Web Management UI (HTTP) |

*Note: Port 9443 is often used for HTTPS in newer Portainer versions, but this setup uses 9000 for simplicity within the local network.*

### Volume Mapping

Portainer requires access to the Docker socket and a local directory for persistent data:
- `/var/run/docker.sock`: Allows Portainer to communicate with the Docker engine.
- `/home/deck/portainer/data`: Stores Portainer's database and settings.

### Initial Setup

1. **Create Admin User**: Enter a username and a strong password.
2. **Environment Selection**: Select "Get Started" to manage the local Docker environment where Portainer is running.

## 💡 Why use Portainer?

- **Visual Dashboard**: Get a bird's-eye view of your entire Docker environment.
- **Container Management**: Easily start, stop, restart, and delete containers with a single click.
- **Image & Volume Control**: Manage your Docker images and volumes through a clean interface.
- **Log Viewer**: Access container logs directly in the browser for easy troubleshooting.
- **Console Access**: Execute commands inside your containers without leaving the web UI.
- **Resource Monitoring**: Monitor CPU and RAM usage for each container in real-time.
