# 🔀 Nginx Proxy Manager

Nginx Proxy Manager is a powerful and easy-to-use reverse proxy management system. It provides a clean web interface for managing your proxy hosts, SSL certificates (via Let's Encrypt), and access lists without needing to manually edit Nginx configuration files.

## 🚀 Quick Start

### 1. Prerequisites

Before starting Nginx Proxy Manager, ensure you have the `homelab` Docker network created:

```bash
docker network create homelab
```

### 2. Deployment

Navigate to the `nginx-proxy-manager` directory and start the container:

```bash
cd nginx-proxy-manager
docker-compose up -d
```

### 3. Accessing the UI

Once the container is running, you can access the management interface at:

**`http://<steamdeck-ip>:81`**

**Default Credentials:**
- **Email**: `admin@example.com`
- **Password**: `changeme`

*You will be prompted to change these details immediately after your first login.*

## 🔧 Configuration

### Ports

| Port | Description |
|------|-------------|
| 80   | HTTP Traffic (Public) |
| 443  | HTTPS Traffic (Public) |
| 81   | Web Management UI (Private) |

### Volume Mapping

Nginx Proxy Manager stores its configuration and SSL certificates in the following local directories:
- `/home/deck/nginx-proxy-manager/data`: Database and Nginx configuration.
- `/home/deck/nginx-proxy-manager/letsencrypt`: Let's Encrypt SSL certificates.

### Connecting to Other Containers

To proxy traffic to other containers in this project, use their container names as the target hostname. Ensure they are also connected to the `homelab` network.

**Example target:** `http://portainer:9000`

## 💡 Why use Nginx Proxy Manager?

- **Visual Management**: No need to learn complex Nginx syntax.
- **Automated SSL**: One-click Let's Encrypt certificates with automatic renewal.
- **Access Control**: Easily add password protection to your services.
- **User Friendly**: Ideal for beginners while remaining powerful enough for advanced users.
- **Security**: Centralized SSL termination and easy-to-configure security headers.
