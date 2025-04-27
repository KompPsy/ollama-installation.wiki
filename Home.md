# Welcome to the Ollama Installation Scripts Wiki

This repository provides a set of shell scripts designed to simplify the installation and management of [Ollama](https://ollama.com/) and the [Open WebUI](https://github.com/open-webui/open-webui) on Linux systems.

## Overview

These scripts automate several key processes:

* **Docker Installation:** Checks for and installs Docker if it's not already present on Debian/Ubuntu or RHEL-based systems.
* **Ollama Installation:**
    * Installs the correct Ollama binary for your system architecture (amd64/arm64).
    * Detects and attempts to install necessary GPU drivers (NVIDIA CUDA / AMD ROCm) if compatible hardware is found.
    * Configures a systemd service (`ollama.service`) for running Ollama efficiently, including setting environment variables for host binding, GPU usage, cache size, and more.
    * Adds the current user to the `ollama` group for easier command-line access.
* **Open WebUI Setup:**
    * Pulls the official Open WebUI Docker image.
    * Runs the Web UI in a Docker container, mapping ports and mounting a volume for persistent data.
    * Configures networking to allow the Web UI container to communicate with the Ollama service running on the host machine.
* **Management:** Provides simple scripts to stop the Ollama service and remove the Open WebUI Docker container and image.
* **Automation:** Includes a master script (`automate-ollama-install.sh`) to run the entire installation and setup process in the correct sequence.

Navigate through the wiki pages using the sidebar to find detailed instructions on prerequisites, installation methods, usage, and individual script functionalities.
