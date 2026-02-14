# 🛡️ AdGuard Home

AdGuard Home is a network-wide software for blocking ads & tracking. After you set it up, it'll cover ALL your home devices, and you don't need any client-side software for that.

It operates as a DNS server that re-routes tracking domains to a "black hole," preventing your devices from connecting to those servers.

## ⚠️ Mandatory Host Configuration

By default, Ubuntu (and many other Linux distributions) uses `systemd-resolved`, which binds to port 53. Since AdGuard Home needs this port for DNS traffic, you must disable the `systemd-resolved` stub listener.

### 1. Disable DNSStubListener
Edit the configuration file:
```bash
sudo nano /etc/systemd/resolved.conf
```
Find `[Resolve]` and change/add the following line:
```ini
[Resolve]
DNSStubListener=no
```

### 2. Restart the Service
```bash
sudo systemctl restart systemd-resolved
```

### 3. Update resolv.conf
Ubuntu often uses a symlink for `/etc/resolv.conf`. We need to point it to the local DNS:
```bash
sudo rm /etc/resolv.conf
echo "nameserver 127.0.0.1" | sudo tee /etc/resolv.conf
```

---

## 🚀 Quick Start

### 1. Prerequisites
Ensure the `homelab` network exists:
```bash
docker network create homelab
```

### 2. Deployment
Navigate to the `adguard` directory and start the container:
```bash
cd adguard
docker-compose up -d
```

### 3. Accessing the UI
On first run, access the setup wizard at:

**`http://<steamdeck-ip>:3000`**

After the initial setup, the dashboard will be available at the same address.

---

## 🔧 Configuration

### Ports
| Port | Protocol | Description |
|------|----------|-------------|
| 53   | UDP/TCP  | DNS Server |
| 3000 | TCP      | Web Management UI / Setup Wizard |
| 8053 | TCP      | Internal Web Port (mapped to 80 in container) |

### Volume Mapping
AdGuard Home stores its configuration and data in the following local directories:
- `/home/deck/adguard/work`: Working directory for data and stats.
- `/home/deck/adguard/conf`: Persistent configuration files.

---

## 🔍 Key DNS Features for this Project

AdGuard Home is central to the Steam Deck Server ecosystem for several reasons:

### 1. Local DNS Rewrites
You can point custom domains (e.g., `sdeck.home` or `lab.local`) to your Steam Deck's IP. This allows you to access your services via friendly names instead of IP addresses.

### 2. Network-Wide Protection
By setting your Steam Deck's IP as the DNS server in your router settings, every device in your home (phones, TVs, laptops) automatically gets ad-blocking without individual configuration.

### 3. Service Discovery
Combined with a reverse proxy (Nginx Proxy Manager or Zoraxy), AdGuard allows you to create a professional-grade internal network where services are easily accessible via local hostnames.

### 4. Privacy & Security
Automatically blocks known malware domains, phishing attempts, and telemetry at the source, protecting your entire household.

---

## 📖 Usage Guides

### 🛠️ How to Add DNS Rewrites
DNS Rewrites allow you to map a domain name (like `sdeck.home`) to your Steam Deck's internal IP address.

1. Log in to your AdGuard Home dashboard (`http://<steamdeck-ip>:3000`).
2. Go to **Filters** -> **DNS rewrites** in the top menu.
3. Click **Add DNS rewrite**.
4. **Domain name**: Enter your desired local domain (e.g., `sdeck.home`).
5. **IP address**: Enter the IP address of your Steam Deck.
6. Click **Save**.

*Now, any device using AdGuard as its DNS can reach your server via `http://sdeck.home`.*

### 🌐 How to Set AdGuard as your DNS
To benefit from ad-blocking and local domain names, your devices must use the Steam Deck's IP as their DNS server.

#### A. Router (Network-wide - Recommended)
This is the best way to cover every device in your home automatically.
1. Log in to your router's web interface.
2. Find the **DHCP Server** or **LAN Settings**.
3. Look for **DNS Server** settings (usually Primary/Secondary).
4. Set the **Primary DNS** to your **Steam Deck's IP address**.
5. Set the **Secondary DNS** to a public provider (like `1.1.1.1` or `8.8.8.8`) as a backup, or leave it blank.
6. Save settings and restart your devices (or reconnect to Wi-Fi) to pick up the new settings.

#### B. Windows
1. Go to **Settings** -> **Network & internet** -> **Wi-Fi** or **Ethernet**.
2. Click **Edit** next to **DNS server assignment**.
3. Change to **Manual** and toggle **IPv4** to **On**.
4. Enter your **Steam Deck's IP** in the **Preferred DNS** box.
5. Click **Save**.

#### C. macOS
1. Go to **System Settings** -> **Network**.
2. Select your active connection (Wi-Fi or Ethernet) and click **Details...**.
3. Select the **DNS** tab in the sidebar.
4. Click the **+** button under "DNS Servers" and add your **Steam Deck's IP**.
5. Click **OK**.

#### D. Linux (Ubuntu/Desktop)
1. Go to **Settings** -> **Network**.
2. Click the gear icon next to your connection.
3. Select the **IPv4** tab.
4. Turn off **Automatic** for DNS and enter your **Steam Deck's IP** in the box.
5. Click **Apply**.

---

## 🆘 Troubleshooting & Recovery

### No Internet Access?
If you lose internet connectivity on the host after these changes, you can revert the host configuration:

1. **Restore the Stub Listener**:
   ```bash
   sudo nano /etc/systemd/resolved.conf
   # Set DNSStubListener=yes
   ```
2. **Restart the service**:
   ```bash
   sudo systemctl restart systemd-resolved
   ```
3. **Re-link resolv.conf** (Optional):
   ```bash
   sudo ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
   ```