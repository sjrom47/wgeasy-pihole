# Pi-hole + WireGuard Easy Docker Compose Setup

A complete Docker Compose setup that combines Pi-hole (network-wide ad blocking) with WireGuard Easy (VPN server) using Caddy as a reverse proxy and DuckDNS for dynamic DNS. This setup provides secure remote access to WireGuard management while keeping Pi-hole administration restricted to your local network for enhanced security.

## 🚀 Features

- **Pi-hole**: Network-wide ad and tracker blocking (local access only)
- **WireGuard Easy**: Simple WireGuard VPN server with web UI (remote access)
- **Caddy**: Automatic HTTPS with Let's Encrypt certificates and rate limiting
- **DuckDNS**: Free dynamic DNS service
- **IPv6 Support**: Full dual-stack networking
- **Enhanced Security**: Pi-hole admin restricted to local network, rate limiting protection

## 📋 Prerequisites

- Docker and Docker Compose installed
- A DuckDNS account and subdomain ([duckdns.org](https://www.duckdns.org))
- Port forwarding configured on your router:
  - Port 80 (HTTP) → Your server's local IP
  - Port 443 (HTTPS) → Your server's local IP
  - Port 51820 (UDP) → Your server's local IP (for WireGuard)

## 🛠️ Installation

### 1. Clone or Download the Files

Download all the files to your server:
- `docker-compose.yml`
- `.env.example`
- `Caddyfile.example`

### 2. Configure Environment Variables

Copy the example environment file and edit it with your values:

```bash
cp .env.example .env
```

Edit the `.env` file with your preferred text editor:

```bash
nano .env
```
Set the environment variables according to your setup.

### 3. Configure Caddy

Copy the example Caddyfile and edit it:

```bash
cp Caddyfile.example Caddyfile
```

Edit the `Caddyfile`:

```bash
nano Caddyfile
```

**Required changes:**
- Replace `your-email@example.com` with your actual email address (for Let's Encrypt)
- Optionally uncomment and configure local network access

### 4. Start the Services

```bash
docker-compose up -d
```

### 5. Verify Everything is Running

```bash
docker-compose ps
```

All services should show as "Up".

## 🌐 Access Your Services

After setup, you can access your services at:

- **WireGuard Easy** (Remote Access): `https://your-subdomain.duckdns.org`
- **Pi-hole Admin** (Local Network Only): `https://your-server-local-ip` (e.g., `https://192.168.1.10`)

## 🔧 Configuration

### Pi-hole Setup (Local Access Only)

1. **Local Network Access**: Visit `https://your-server-local-ip` (e.g., `https://192.168.1.10`)
2. **Find Your Server IP**: Use `ip addr show` (Linux) or `ipconfig` (Windows)
3. **Configure Caddyfile**: Update the IP address in your `Caddyfile` to match your server's local IP
4. Log in with the password you set in the `.env` file
5. Configure your blocklists and settings as desired

**Security Note**: Pi-hole is intentionally restricted to local network access only for enhanced security.

### WireGuard Setup

1. Visit `https://your-subdomain.duckdns.org`
2. Create new VPN clients as needed
3. Download configuration files or scan QR codes with your devices


## 🔄 Maintenance

### Updating

To update all services to the latest versions:

```bash
docker-compose pull
docker-compose up -d
```



## 📁 Project Structure

```
.
├── docker-compose.yml     # Main Docker Compose configuration
├── .env                   # Environment variables (create from .env.example)
├── .env.example          # Environment variables template
├── Caddyfile             # Caddy reverse proxy config (create from Caddyfile.example)
├── Caddyfile.example     # Caddy configuration template
└── README.md             # This file
```

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

## Acknowledgments

- [Pi-hole](https://pi-hole.net/) - Network-wide ad blocking
- [WireGuard Easy](https://github.com/wg-easy/wg-easy) - Simple WireGuard management
- [Caddy](https://caddyserver.com/) - Automatic HTTPS reverse proxy
- [DuckDNS](https://www.duckdns.org/) - Free dynamic DNS service
