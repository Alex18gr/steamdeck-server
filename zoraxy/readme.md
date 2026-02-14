# ⚡ Zoraxy

Zoraxy is a lightweight, versatile reverse proxy and HTTP gateway that provides a user-friendly interface for managing your network traffic. It's an excellent alternative to Nginx Proxy Manager, especially when you need a minimal resource footprint on your Steam Deck.

## 🚀 Quick Start

### 1. Prerequisites

Before starting Zoraxy, ensure you have the `homelab` Docker network created:

```bash
docker network create homelab
```

### 2. Deployment

Navigate to the zoraxy directory and start the container:

```bash
cd zoraxy
docker-compose up -d
```

### 3. Accessing the UI

Once the container is running, you can access the Zoraxy management interface at:

**`http://<steamdeck-ip>:8000`**

On your first visit, you will be prompted to set up an administrator account.

## 🔧 Configuration

### Ports

| Port | Description |
|------|-------------|
| 80   | HTTP Traffic |
| 443  | HTTPS Traffic |
| 8000 | Web Management UI |

### Volume Mapping

Zoraxy stores its configuration and data in the following local directory:
- `/home/deck/zoraxy/data/config`: Main configuration files.
- `/home/deck/zoraxy/data/plugin`: Extension plugins.

### Connecting to Other Containers

To proxy traffic to other containers in this project, use their container names as the target hostname. Ensure they are also connected to the `homelab` network.

Example target: `http://portainer:9000`

## 💡 Why use Zoraxy?

- **Low Resource Usage**: Optimized for devices with limited memory.
- **Built-in Tools**: Includes network tools like uptime monitoring and WHOIS lookup.
- **Easy SSL**: Automatic certificate management through Let's Encrypt.
- **Docker Integration**: Can discover and manage other Docker containers on the same network.
