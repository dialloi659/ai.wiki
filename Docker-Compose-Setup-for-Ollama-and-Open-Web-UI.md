# Docker Compose Setup for Ollama and Open Web UI

## Services

### [Ollama](https://ollama.com/ "https://ollama.com/")

Ollama is an open-source project designed to offer a powerful and user-friendly platform for running Large Language Models (LLMs) on your local machine. It simplifies the complexities of LLM technology, providing an accessible and customizable AI experience.

For hardware requirements, please refer to the [Ollama Hardware Requirements](https://github.com/ollama/ollama#hardware-requirements).

For model customization or ollama commands (pull, create, remove, copy, etc), please refer to the [github repository of ollama](https://github.com/ollama/ollama#hardware-requirements)

### [Open Web UI](https://openwebui.com/ "https://openwebui.com/")

Open Web UI is an extensible, feature-rich, and user-friendly self-hosted WebUI that operates entirely offline. It supports various LLM runners, including Ollama and OpenAI-compatible APIs, allowing for flexible and robust AI model deployment. For more information, please refer to the project's documentation.

## Prerequisites

- Docker installed on your system.
- Docker Compose installed on your system.

## Setup

### Environment Variables

This setup uses environment variables to configure the Docker services. Make sure you have a `.env` file with the following content:

```dotenv
# Ollama
OLLAMA_VOLUME=ollama:/root/.ollama
OLLAMA_PORT=11434:11434
OLLAMA_CONTAINER_NAME=ollama
OLLAMA_IMAGE=ollama/ollama

# Open WEBUI
OPEN_WEBUI_PORT=7070:8080
OPEN_WEBUI_HOST=host.docker.internal:host-gateway
OPEN_WEBUI_VOLUME=open-webui:/app/backend/data
OPEN_WEBUI_CONTAINER_NAME=open-webui
OPEN_WEBUI_IMAGE=ghcr.io/open-webui/open-webui:main
```

### Docker Compose File

The `docker-compose.yml` file defines the services and their configurations:

```yaml
version: '3.8'

services:
  ollama:
    image: ${OLLAMA_IMAGE}
    container_name: ${OLLAMA_CONTAINER_NAME}
    volumes:
      - ${OLLAMA_VOLUME}
    ports:
      - ${OLLAMA_PORT}
    restart: unless-stopped

  open-webui:
    image: ${OPEN_WEBUI_IMAGE}
    container_name: ${OPEN_WEBUI_CONTAINER_NAME}
    volumes:
      - ${OPEN_WEBUI_VOLUME}
    ports:
      - ${OPEN_WEBUI_PORT}
    extra_hosts:
      - "host.docker.internal:${OPEN_WEBUI_HOST}"
    depends_on:
      - ollama
    restart: unless-stopped

volumes:
  ollama:
  open-webui:

```

In this setup, you can set the `ENV` environment variable to specify which additional `.env` file to use:

By default the docker compose will use .env file when `--env-file` is not specified.

```
docker compose up -d
```

For test environment (.env.tst), you can use the following command

```sh
docker compose --env-file ./.env.tst up -d
```

## Usage

### Starting the Services

To start the services, use the following command:

```sh
docker-compose up -d
```

This command will start both the Ollama and Open Web UI containers in detached mode.

### Stopping the Services

To stop the services, use the following command:

```sh
docker-compose stop
```

### Removing Containers

To remove the containers, use the following command:

```sh
docker-compose down
```

This command stops and removes the containers.

### Removing Containers, Images, and Volumes

To remove the containers, images, and volumes, use the following command:

```sh
docker-compose down --rmi all --volumes
```

This command stops and removes the containers, deletes all associated images, and removes the volumes defined in the `docker-compose.yml` file.

## Additional Commands

### Viewing Logs

To view the logs for a specific service, use the following command:

```sh
docker-compose logs <service_name>
```

Replace `<service_name>` with either `ollama` or `open-webui`.

### Accessing a Running Container

To access a running container, use the following command:

```sh
docker exec -it <container_name> /bin/bash
```

Replace `<container_name>` with the name of the container you want to access.

## Conclusion

This setup provides a simple way to manage Ollama and Open Web UI services using Docker Compose. By following the instructions above, you can easily start, stop, and remove the services and their associated resources when you no longer need it.
