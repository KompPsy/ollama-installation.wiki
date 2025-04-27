
These scripts help you manage the Ollama service and the Open WebUI container.

## Stopping the Ollama Service

If you need to stop the Ollama background service (e.g., for maintenance or to free up resources), use the `stop-ollama.sh` script.

```bash
curl -sSL [https://raw.githubusercontent.com/KompPsy/ollama-installation/main/stop-ollama.sh](https://raw.githubusercontent.com/KompPsy/ollama-installation/main/stop-ollama.sh) | sudo bash
```
This script checks if the ollama.service is active and stops it using systemctl.To restart the service later, you can use:sudo systemctl start ollama.service
Removing the Open WebUITo stop and remove the Open WebUI Docker container and its associated image (only if no other containers use it), use the remove-webui-docker.sh script.
```bash
curl -sSL [https://raw.githubusercontent.com/KompPsy/ollama-installation/main/remove-webui-docker.sh](https://raw.githubusercontent.com/KompPsy/ollama-installation/main/remove-webui-docker.sh) | sudo bash
```
This script performs the following actions:Finds the container ID for the running Open WebUI.Stops the container.Removes the container.Finds the image ID for