# Docker Compose Flask + Redis Example

This is a simple Python Flask app that uses Docker Compose to run two services:
- **Web** (Flask app)
- **Redis** (in-memory database)

## Run locally

```bash
docker compose up --build


We created a complete Docker Compose project from scratch 
  starting by making a new folder `my_docker_compose_app` on your Ubuntu system and opening it in VS Code. Inside, we built a simple Python Flask web app (`app.py`) that returns “Hello, Docker Compose!”, listed its dependencies in `requirements.txt`, wrote a `Dockerfile` to containerize it, and defined a `docker-compose.yml` to run the container and expose it on port 5000. After building and running it with `docker compose up`, we accessed the app successfully at `http://localhost:5000`. Then, we extended the setup by adding a Redis service in Docker Compose, modified the Flask app to connect to Redis and count page visits, updated dependencies, and relaunched everything — demonstrating how multiple containers (Flask + Redis) communicate seamlessly through Docker Compose. 

