# Installing on Linux

This guide covers how to install and run this project on Linux.

## Prerequisites

- Linux distribution (Ubuntu 20.04+, Debian 11+, Fedora 36+, or equivalent)
- `git` installed
- Node.js 18+ (if applicable) or the relevant runtime for your project

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/badboy99090/Github.git
cd Github
```

### 2. Install dependencies

```bash
npm install
```

### 3. Run the application

```bash
npm start
```

## Installing via Package Manager

### Debian / Ubuntu

```bash
sudo apt update
sudo apt install -y git nodejs npm
```

### Fedora / RHEL

```bash
sudo dnf install -y git nodejs npm
```

### Arch Linux

```bash
sudo pacman -S git nodejs npm
```

## Running as a Service

To run the application as a systemd service:

1. Create a service file:

```bash
sudo nano /etc/systemd/system/github-app.service
```

2. Add the following content:

```ini
[Unit]
Description=Github App
After=network.target

[Service]
Type=simple
User=YOUR_USER
WorkingDirectory=/path/to/Github
ExecStart=/usr/bin/npm start
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

3. Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable github-app
sudo systemctl start github-app
```

## Troubleshooting

### Permission denied errors

Ensure the current user has appropriate permissions:

```bash
chmod +x ./run.sh
```

### Port already in use

Find and kill the process using the port:

```bash
sudo lsof -i :<PORT>
sudo kill -9 <PID>
```

### Checking logs

```bash
sudo journalctl -u github-app -f
```
