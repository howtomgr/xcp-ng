# xcp-ng Installation Guide

xcp-ng is a free and open-source XenServer alternative. XCP-ng provides enterprise virtualization based on XenServer, fully open source

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Supported Operating Systems](#supported-operating-systems)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Service Management](#service-management)
6. [Troubleshooting](#troubleshooting)
7. [Security Considerations](#security-considerations)
8. [Performance Tuning](#performance-tuning)
9. [Backup and Restore](#backup-and-restore)
10. [System Requirements](#system-requirements)
11. [Support](#support)
12. [Contributing](#contributing)
13. [License](#license)
14. [Acknowledgments](#acknowledgments)
15. [Version History](#version-history)
16. [Appendices](#appendices)

## 1. Prerequisites

- **Hardware Requirements**:
  - CPU: 4+ cores
  - RAM: 8GB minimum
  - Storage: 46GB for dom0
  - Network: Management network
- **Operating System**: 
  - Linux: Any modern distribution (RHEL, Debian, Ubuntu, CentOS, Fedora, Arch, Alpine, openSUSE)
  - macOS: 10.14+ (Mojave or newer)
  - Windows: Windows Server 2016+ or Windows 10
  - FreeBSD: 11.0+
- **Network Requirements**:
  - Port 443 (default xcp-ng port)
  - Various Xen ports
- **Dependencies**:
  - See official documentation for specific requirements
- **System Access**: root or sudo privileges required


## 2. Supported Operating Systems

This guide supports installation on:
- RHEL 8/9 and derivatives (CentOS Stream, Rocky Linux, AlmaLinux)
- Debian 11/12
- Ubuntu 20.04/22.04/24.04 LTS
- Arch Linux (rolling release)
- Alpine Linux 3.18+
- openSUSE Leap 15.5+ / Tumbleweed
- SUSE Linux Enterprise Server (SLES) 15+
- macOS 12+ (Monterey and later) 
- FreeBSD 13+
- Windows 10/11/Server 2019+ (where applicable)

## 3. Installation

### RHEL/CentOS/Rocky Linux/AlmaLinux

```bash
# Install EPEL repository if needed
sudo dnf install -y epel-release

# Install xcp-ng
sudo dnf install -y xcp-ng

# Enable and start service
sudo systemctl enable --now xcp-ng

# Configure firewall
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload

# Verify installation
xcp-ng --version
```

### Debian/Ubuntu

```bash
# Update package index
sudo apt update

# Install xcp-ng
sudo apt install -y xcp-ng

# Enable and start service
sudo systemctl enable --now xcp-ng

# Configure firewall
sudo ufw allow 443

# Verify installation
xcp-ng --version
```

### Arch Linux

```bash
# Install xcp-ng
sudo pacman -S xcp-ng

# Enable and start service
sudo systemctl enable --now xcp-ng

# Verify installation
xcp-ng --version
```

### Alpine Linux

```bash
# Install xcp-ng
apk add --no-cache xcp-ng

# Enable and start service
rc-update add xcp-ng default
rc-service xcp-ng start

# Verify installation
xcp-ng --version
```

### openSUSE/SLES

```bash
# Install xcp-ng
sudo zypper install -y xcp-ng

# Enable and start service
sudo systemctl enable --now xcp-ng

# Configure firewall
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload

# Verify installation
xcp-ng --version
```

### macOS

```bash
# Using Homebrew
brew install xcp-ng

# Start service
brew services start xcp-ng

# Verify installation
xcp-ng --version
```

### FreeBSD

```bash
# Using pkg
pkg install xcp-ng

# Enable in rc.conf
echo 'xcp-ng_enable="YES"' >> /etc/rc.conf

# Start service
service xcp-ng start

# Verify installation
xcp-ng --version
```

### Windows

```bash
# Using Chocolatey
choco install xcp-ng

# Or using Scoop
scoop install xcp-ng

# Verify installation
xcp-ng --version
```

## Initial Configuration

### Basic Configuration

```bash
# Create configuration directory
sudo mkdir -p /etc/xcp-ng

# Set up basic configuration
# See official documentation for detailed configuration options

# Test configuration
xcp-ng --version
```

## 5. Service Management

### systemd (RHEL, Debian, Ubuntu, Arch, openSUSE)

```bash
# Enable service
sudo systemctl enable xcp-ng

# Start service
sudo systemctl start xcp-ng

# Stop service
sudo systemctl stop xcp-ng

# Restart service
sudo systemctl restart xcp-ng

# Check status
sudo systemctl status xcp-ng

# View logs
sudo journalctl -u xcp-ng -f
```

### OpenRC (Alpine Linux)

```bash
# Enable service
rc-update add xcp-ng default

# Start service
rc-service xcp-ng start

# Stop service
rc-service xcp-ng stop

# Restart service
rc-service xcp-ng restart

# Check status
rc-service xcp-ng status
```

### rc.d (FreeBSD)

```bash
# Enable in /etc/rc.conf
echo 'xcp-ng_enable="YES"' >> /etc/rc.conf

# Start service
service xcp-ng start

# Stop service
service xcp-ng stop

# Restart service
service xcp-ng restart

# Check status
service xcp-ng status
```

### launchd (macOS)

```bash
# Using Homebrew services
brew services start xcp-ng
brew services stop xcp-ng
brew services restart xcp-ng

# Check status
brew services list | grep xcp-ng
```

### Windows Service Manager

```powershell
# Start service
net start xcp-ng

# Stop service
net stop xcp-ng

# Using PowerShell
Start-Service xcp-ng
Stop-Service xcp-ng
Restart-Service xcp-ng

# Check status
Get-Service xcp-ng
```

## Advanced Configuration

See the official documentation for advanced configuration options.

## Reverse Proxy Setup

### nginx Configuration

```nginx
upstream xcp-ng_backend {
    server 127.0.0.1:443;
}

server {
    listen 80;
    server_name xcp-ng.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name xcp-ng.example.com;

    ssl_certificate /etc/ssl/certs/xcp-ng.example.com.crt;
    ssl_certificate_key /etc/ssl/private/xcp-ng.example.com.key;

    location / {
        proxy_pass http://xcp-ng_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Apache Configuration

```apache
<VirtualHost *:80>
    ServerName xcp-ng.example.com
    Redirect permanent / https://xcp-ng.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName xcp-ng.example.com
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/xcp-ng.example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/xcp-ng.example.com.key
    
    ProxyRequests Off
    ProxyPreserveHost On
    
    ProxyPass / http://127.0.0.1:443/
    ProxyPassReverse / http://127.0.0.1:443/
</VirtualHost>
```

### HAProxy Configuration

```haproxy
frontend xcp-ng_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/xcp-ng.pem
    redirect scheme https if !{ ssl_fc }
    default_backend xcp-ng_backend

backend xcp-ng_backend
    balance roundrobin
    server xcp-ng1 127.0.0.1:443 check
```

## Security Configuration

### Basic Security Setup

```bash
# Set appropriate permissions
sudo chown -R xcp-ng:xcp-ng /etc/xcp-ng
sudo chmod 750 /etc/xcp-ng

# Configure firewall
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload

# Enable SELinux policies (if applicable)
sudo setsebool -P httpd_can_network_connect on
```

## Database Setup

See official documentation for database configuration requirements.

## Performance Optimization

### System Tuning

```bash
# Basic system tuning
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## Monitoring

### Basic Monitoring

```bash
# Check service status
sudo systemctl status xcp-ng

# View logs
sudo journalctl -u xcp-ng -f

# Monitor resource usage
top -p $(pgrep xcp-ng)
```

## 9. Backup and Restore

### Backup Script

```bash
#!/bin/bash
# Basic backup script
BACKUP_DIR="/backup/xcp-ng"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/xcp-ng-backup-$DATE.tar.gz" /etc/xcp-ng /var/lib/xcp-ng

echo "Backup completed: $BACKUP_DIR/xcp-ng-backup-$DATE.tar.gz"
```

### Restore Procedure

```bash
# Stop service
sudo systemctl stop xcp-ng

# Restore from backup
tar -xzf /backup/xcp-ng/xcp-ng-backup-*.tar.gz -C /

# Start service
sudo systemctl start xcp-ng
```

## 6. Troubleshooting

### Common Issues

1. **Service won't start**:
```bash
# Check logs
sudo journalctl -u xcp-ng -n 100
sudo tail -f /var/log/xcp-ng/xcp-ng.log

# Check configuration
xcp-ng --version

# Check permissions
ls -la /etc/xcp-ng
```

2. **Connection issues**:
```bash
# Check if service is listening
sudo ss -tlnp | grep 443

# Test connectivity
telnet localhost 443

# Check firewall
sudo firewall-cmd --list-all
```

3. **Performance issues**:
```bash
# Check resource usage
top -p $(pgrep xcp-ng)

# Check disk I/O
iotop -p $(pgrep xcp-ng)

# Check connections
ss -an | grep 443
```

## Integration Examples

### Docker Compose Example

```yaml
version: '3.8'
services:
  xcp-ng:
    image: xcp-ng:latest
    ports:
      - "443:443"
    volumes:
      - ./config:/etc/xcp-ng
      - ./data:/var/lib/xcp-ng
    restart: unless-stopped
```

## Maintenance

### Update Procedures

```bash
# RHEL/CentOS/Rocky/AlmaLinux
sudo dnf update xcp-ng

# Debian/Ubuntu
sudo apt update && sudo apt upgrade xcp-ng

# Arch Linux
sudo pacman -Syu xcp-ng

# Alpine Linux
apk update && apk upgrade xcp-ng

# openSUSE
sudo zypper update xcp-ng

# FreeBSD
pkg update && pkg upgrade xcp-ng

# Always backup before updates
tar -czf /backup/xcp-ng-pre-update-$(date +%Y%m%d).tar.gz /etc/xcp-ng

# Restart after updates
sudo systemctl restart xcp-ng
```

### Regular Maintenance

```bash
# Log rotation
sudo logrotate -f /etc/logrotate.d/xcp-ng

# Clean old logs
find /var/log/xcp-ng -name "*.log" -mtime +30 -delete

# Check disk usage
du -sh /var/lib/xcp-ng
```

## Additional Resources

- Official Documentation: https://docs.xcp-ng.org/
- GitHub Repository: https://github.com/xcp-ng/xcp-ng
- Community Forum: https://forum.xcp-ng.org/
- Best Practices Guide: https://docs.xcp-ng.org/best-practices

---

**Note:** This guide is part of the [HowToMgr](https://howtomgr.github.io) collection. Always refer to official documentation for the most up-to-date information.
