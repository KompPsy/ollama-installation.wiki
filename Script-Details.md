

Here's a brief overview of what each individual script does:

1.  **`install-docker.sh`**
    * Checks if the `docker` command exists. If so, it exits assuming Docker is installed.
    * Detects the Linux distribution (Debian/Ubuntu/RHEL-based).
    * Installs prerequisite packages (`ca-certificates`, `curl`, `gnupg`, `yum-utils`/`dnf-plugins-core`).
    * Adds Docker's official GPG key and package repository.
    * Installs Docker Engine (`docker-ce`, `docker-ce-cli`, `containerd.io`, etc.).
    * Starts and enables the Docker service (on RHEL-based systems; Debian/Ubuntu usually handle this automatically).
    * Verifies the installation by running `docker --version`.

2.  **`install-ollama.sh`**
    * Detects system architecture (amd64/arm64) and Linux distribution.
    * Downloads the appropriate Ollama binary and installs it.
    * Installs specific components for NVIDIA JetPack systems if detected.
    * Checks for existing NVIDIA/AMD GPUs using `lspci`/`lshw` (if available).
    * Attempts to install NVIDIA CUDA drivers or AMD ROCm components if a compatible GPU is found and drivers seem missing.
    * Creates an `ollama` system user and group if they don't exist.
    * Adds the current user to the `ollama` group.
    * Creates and configures a systemd service (`/etc/systemd/system/ollama.service`) with specific environment variables (e.g., `OLLAMA_HOST=0.0.0.0`, GPU settings, cache size).
    * Enables and starts the `ollama.service` using `systemctl`.

3.  **`install-webui-docker.sh`**
    * Defines variables for port mapping, container name, volume name, image name, and network settings.
    * Executes `docker run` with appropriate options for detached mode, port mapping, host network access, volume mounting, container naming, and automatic restart.
    * Specifies the `ghcr.io/open-webui/open-webui:main` image.
    * Prints potential URLs to access the Web UI.

4.  **`remove-webui-docker.sh`**
    * Finds the container ID of the running container based on the Open WebUI image.
    * If found, stops (`docker stop`) and removes (`docker rm`) the container.
    * Finds the image ID of the Open WebUI image.
    * If found and no other containers use the image, removes the image (`docker rmi`).

5.  **`stop-ollama.sh`**
    * Checks if the `ollama.service` is active using `systemctl is-active --quiet`.
    * If active, stops the service using `sudo systemctl stop ollama.service`.
    * Reports whether the service was stopped or was already inactive.

6.  **`automate-ollama-install.sh`**
    * A simple script that executes the other scripts sequentially using `curl | sudo bash`:
        1.  `install-docker.sh`
        2.  `stop-ollama.sh`
        3.  `install-ollama.sh`
        4.  `remove-webui-docker.sh`
        5.  `install-webui-docker.sh`
