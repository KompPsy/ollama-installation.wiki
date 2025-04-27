You can install Ollama and the Open WebUI using either the fully automated script or by running individual scripts.

## Option 1: Fully Automated Installation (Recommended)

This is the easiest way to get everything set up. This single command will:
1.  Install Docker (if not already installed).
2.  Stop any existing Ollama service.
3.  Install or update Ollama and its systemd service.
4.  Remove any existing Open WebUI Docker container/image.
5.  Install and run the latest Open WebUI Docker container.

Open your terminal and run:

```bash
curl -sSL [https://raw.githubusercontent.com/KompPsy/ollama-installation/main/automate-ollama-install.sh](https://raw.githubusercontent.com/KompPsy/ollama-installation/main/automate-ollama-install.sh) | sudo bash
```
## Option 2: Individual Component Installation
If you prefer to install components separately or only need specific parts, you can run the individual scripts. Ensure you run them in the correct order if installing multiple components.

1. Install Docker (If Needed)
This script detects your Linux distribution (Debian/Ubuntu/RHEL-based) and installs Docker Community Edition.

```bash
curl -sSL [https://raw.githubusercontent.com/KompPsy/ollama-installation/main/install-docker.sh](https://raw.githubusercontent.com/KompPsy/ollama-installation/main/install-docker.sh) | sudo bash
```
## 2. Install Ollama
This script installs the Ollama binary, attempts GPU driver installation (NVIDIA/AMD), and sets up the ollama.service systemd service.
```bash
curl -sSL [https://raw.githubusercontent.com/KompPsy/ollama-installation/main/install-ollama.sh](https://raw.githubusercontent.com/KompPsy/ollama-installation/main/install-ollama.sh) | sudo bash
```
Note: You might need to log out and log back in, or run newgrp ollama, for your user to be recognized as part of the ollama group without using sudo for Ollama commands.

## 3. Install Open WebUI
This script pulls the Open WebUI Docker image and runs it as a container, connecting it to your host's Ollama instance. Make sure Docker is installed and Ollama is running before executing this.
```bash
curl -sSL [https://raw.githubusercontent.com/KompPsy/ollama-installation/main/install-webui-docker.sh](https://raw.githubusercontent.com/KompPsy/ollama-installation/main/install-webui-docker.sh) | sudo bash
```
This script will output the URL(s) where you can access the Web UI (usually `http://:300