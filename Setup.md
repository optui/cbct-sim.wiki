Before you begin, make sure you've read [Prerequisites](./Prerequisites).

You can get started with **ProjeCT** in two main ways:

## 1. Docker Compose Setup (Recommended)

Build and start both backend and frontend in one step:

```bash
DOCKER_BUILDKIT=1 docker compose up --build
````

* **Backend** will be available at `http://localhost:8000`
* **Frontend** will be available at `http://localhost:4200` (with `/api` requests automatically proxied to the backend)

To tear everything down:

```bash
docker compose down
```

**Shell access for debugging**

```bash
docker compose run --service-ports backend /bin/bash
```

## 2. Manual Setup

Follow for a full manual development environment:

* [Manual Setup](./Manual-Setup)