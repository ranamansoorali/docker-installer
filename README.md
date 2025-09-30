# 🚀 Docker Installation Script for Ubuntu

[![Made with Bash](https://img.shields.io/badge/Made%20with-Bash-1f425f.svg)](https://www.gnu.org/software/bash/)
[![Docker](https://img.shields.io/badge/Docker-Engine-blue.svg?logo=docker)](https://www.docker.com/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-20.04%20%7C%2022.04%20%7C%2024.04-E95420?logo=ubuntu)](https://ubuntu.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This repository provides a **Bash script** to automate the installation of **Docker Engine**, **Docker CLI**, **containerd**, and the **Docker Compose plugin** on Ubuntu.  

The script configures Docker’s official repository, installs required packages, and ensures Docker starts on boot. It also adds your user to the `docker` group so you can run Docker commands without using `sudo`.  

---

## 📋 Prerequisites

- Ubuntu **20.04 (Focal)**, **22.04 (Jammy)**, or newer.  
- User account with **sudo privileges**.  
- Internet connection (to fetch packages and Docker’s GPG key).  

---

## ⚙️ Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/ranamansoorali/docker-installer.git
   cd docker-installer
   ```

2. Make the script executable:
   ```bash
   chmod +x installer.sh
   ```

3. Run the script:
   ```bash
   ./installer.sh
   ```

---

## 🐳 What the Script Does

1. Updates apt package index.  
2. Installs required dependencies (`curl`, `ca-certificates`, `gnupg`, etc.).  
3. Adds Docker’s official **GPG key** and APT repository.  
4. Installs:  
   - Docker Engine (Community Edition)  
   - Docker CLI  
   - containerd  
   - Docker Compose plugin (v2)  
5. Enables and starts the Docker service.  
6. Adds the current user to the `docker` group.  

---

## ✅ Verification

After running the script, verify the installation:

```bash
docker --version
docker compose version
```

Test Docker with the official hello-world container:

```bash
docker run hello-world
```

If successful, you’ll see a confirmation message from Docker.  

---

## ⚠️ Notes

- After running the script, you may need to **log out and back in** (or run `newgrp docker`) for group changes to take effect.  
- The script is designed for **Ubuntu only**. For other Linux distributions, see the [Docker documentation](https://docs.docker.com/engine/install/).  

---
