# Docker Usage Guide

This project uses Docker to create a consistent and isolated environment for both development and production. This guide provides instructions on how to build the Docker image and run the application using Docker and Docker Compose.

## Prerequisites

Before you begin, ensure you have the following installed and configured:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- For Windows users, WSL2 should be installed and configured as the backend for Docker Desktop.

## Development Environment

The development setup uses `docker-compose.yml` to build the image and run the container with live-reloading. Any changes you make to the source code will be reflected instantly inside the container, which is ideal for active development.

### 1. Create a `.env` file

If you haven't already, copy the `.env.example` file to `.env` and fill in your API keys and other configuration details.

```bash
cp .env.example .env
```

### 2. Build and Run

Use Docker Compose to build the image and start the service in detached (background) mode. The `--build` flag ensures the image is rebuilt if the Dockerfile or source code has changed.

```bash
docker-compose up --build -d
```

### 3. How to Verify it's Working

Once the container is running, you can verify it's working correctly in two ways:

1.  **Check the container status:**

```bash
docker ps
```

You can now access the API documentation in your browser at `http://localhost:8000/docs`.

### 4. View Logs

To see the application logs in real-time, use the following command:

```bash
docker-compose logs -f
```

### 5. Stop the Container

When you are finished, stop and remove the container and its associated network.

```bash
docker-compose down
```

### 6. Access the API documentation

Open your web browser and navigate to the following URLs:
Application UI: http://localhost:8000
API Docs: http://localhost:8000/docs

### 7. Debugging: Enter the Container Shell
If you need to inspect files or run commands inside the running container, you can open a shell session: 

```bash
docker exec -it react_agent_container /bin/bash
```


## Production Environment

The production setup uses a separate `docker-compose.prod.yml` file. It assumes you have a pre-built Docker image available, either locally or in a container registry (like GitHub Container Registry). This setup does **not** mount the local source code, running only the code that was baked into the image.

### 1. Run the Production Container

Use the production compose file to start the container.

```bash
docker-compose -f docker-compose.prod.yml up -d
```

## Manual Docker Commands

If you prefer not to use Docker Compose, you can use the standard Docker CLI commands.

### 1. Build the Image

This command builds the image from the `Dockerfile` in the current directory and tags it as `react_agent:latest`.

```bash
docker build -t react_agent:latest .
```

### 2. Run the Container

This command runs the container, mapping the port, and loading environment variables from the `.env` file.

```bash
docker run -d --env-file .env -p 8000:8000 --name my_agent react_agent:latest
```
