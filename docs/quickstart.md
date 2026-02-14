## 🚀 Quick Start

### Prerequisites

- **Hardware**: Steam Deck (LCD or OLED)
- **OS**: Ubuntu installed alongside SteamOS (dual-boot)
- **Storage**: Minimum 50GB free space for Ubuntu partition
- **Network**: Ethernet adapter recommended for server use
- **Knowledge**: Basic Linux command-line familiarity

### Installation Steps

1. **Prepare Your Steam Deck**
    - Install Ubuntu alongside SteamOS (dual-boot setup)
    - Boot into Ubuntu for all server operations

2. **Install Docker**
    - Follow the comprehensive guide in `docs/installation.md`
    - Includes Docker installation, user permissions, and ZFS configuration

3. **Deploy Services**
   ```bash
   # Navigate to a service directory
   cd portainer
   
   # Start the service
   docker-compose up -d
   ```

4. **Access Your Services**
    - Portainer: `http://steamdeck-ip:9000`
    - Nginx Proxy Manager: `http://steamdeck-ip:81`
    - AdGuard Home: `http://steamdeck-ip:3000`

📖 **Detailed instructions**: See `docs/installation.md` for step-by-step guidance

---

## 🔧 Services

### 🛡️ AdGuard Home
**Purpose**: Network-wide advertisement and tracker blocking

AdGuard Home acts as your network's DNS server, filtering out ads, trackers, and malicious domains before they reach any device on your network. It's like having a network-level adblocker that protects all your devices simultaneously.

- **Port**: 3000 (Web UI), 53 (DNS)
- **Use Case**: Privacy protection, faster browsing, bandwidth savings
- **Key Feature**: Blocks ads across all devices without client software

⚠️ **Note**: Requires DNS configuration to disable systemd-resolved's stub listener (see `adguard/readme.md`)

---

### 🔀 Nginx Proxy Manager
**Purpose**: User-friendly reverse proxy with SSL certificate management

Nginx Proxy Manager simplifies the process of routing external traffic to your internal services. It handles SSL certificates automatically (via Let's Encrypt), making it easy to expose services securely over the internet.

- **Port**: 81 (Web UI), 80/443 (HTTP/HTTPS)
- **Use Case**: Secure external access, SSL/TLS termination, domain routing
- **Key Feature**: Visual interface for managing proxy hosts and certificates

---

### 🐋 Portainer
**Purpose**: Web-based Docker management interface

Portainer provides a beautiful GUI for managing your Docker containers, images, networks, and volumes. It's essential for monitoring container health, viewing logs, and deploying new services without touching the command line.

- **Port**: 9000 (Web UI)
- **Use Case**: Container orchestration, monitoring, troubleshooting
- **Key Feature**: Visual dashboard for all Docker operations

---

### ⚡ Zoraxy
**Purpose**: Lightweight, versatile reverse proxy and web server

Zoraxy is a modern, lightweight alternative for simple proxying needs. It excels at quick setups and provides file serving capabilities, making it perfect for prototyping or serving static content.

- **Use Case**: Simple routing, static file serving, development environments
- **Key Feature**: Minimal resource footprint, fast configuration

---

## 🌟 Advanced Features

### ZFS Integration
**Why ZFS?** Superior data integrity, instant snapshots, compression, and copy-on-write features.

The installation guide includes instructions for configuring Docker to use ZFS as its storage driver. This provides:
- **Instant container snapshots** for backups
- **Compression** to save disk space
- **Data integrity** through checksumming
- **Efficient storage** via deduplication

Perfect for Steam Deck's limited storage!

### Kubernetes (K3s) Support
**Optional for advanced users**: Deploy K3s for container orchestration at scale.

While overkill for most home server needs, K3s support is included for those who want to learn Kubernetes or run complex, multi-container applications with sophisticated networking requirements.

- Lightweight Kubernetes distribution
- Optimized for edge/IoT devices (perfect for Steam Deck!)
- Includes configuration to disable Traefik for reverse proxy compatibility

---

## 📊 Default Access Ports

| Service | Port | Protocol | Description |
|---------|------|----------|-------------|
| Portainer | 9000 | HTTP | Docker management UI |
| Nginx Proxy Manager | 81 | HTTP | Proxy configuration UI |
| AdGuard Home | 3000 | HTTP | DNS filtering dashboard |
| AdGuard DNS | 53 | DNS/UDP | DNS server endpoint |

💡 **Tip**: Use Nginx Proxy Manager to set up custom domains and HTTPS for cleaner URLs!

---

## 🛠️ Useful Commands

Quick reference for common operations (more in `docs/notes.md`):

Start all services
docker-compose up -d
View running containers
docker ps
View container logs
docker logs <container-name>
Stop all services
docker-compose down
Restart DNS service (if needed)
sudo systemctl restart systemd-resolved
Check Docker storage driver
docker info | grep -i storage
Update service images
docker-compose pull && docker-compose up -d

## 💡 Best Practices

### Performance
- Monitor CPU/RAM usage—Steam Deck isn't a server-class machine
- Use `docker stats` to track resource consumption
- Consider enabling swap for memory-intensive services
- Keep the device well-ventilated during heavy loads

### Security
- Change default passwords immediately
- Enable HTTPS for all external-facing services
- Use strong, unique passwords for each service
- Keep services updated: `docker-compose pull` regularly
- Consider firewall rules to limit exposure

### Maintenance
- Take ZFS snapshots before major changes
- Regularly check disk space: `df -h`
- Review Docker logs for errors
- Back up your docker-compose files and configuration volumes
- Test services after system updates

### Power Management
- Steam Deck will consume more power in server mode
- Keep it plugged in for 24/7 operation
- Monitor temperatures during prolonged use
- Consider a cooling stand for better airflow

---

## 🐛 Troubleshooting

### Service won't start

Check logs
docker logs <container-name>
Verify port isn't already in use
sudo netstat -tulpn | grep <port-number>

### DNS issues with AdGuard
- Verify systemd-resolved stub listener is disabled
- Check `/etc/resolv.conf` points to 127.0.0.1
- See `adguard/readme.md` for recovery steps

### Can't access services
- Verify containers are running: `docker ps`
- Check Steam Deck's IP address: `ip addr`
- Ensure firewall isn't blocking ports: `sudo ufw status`
