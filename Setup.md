Before you begin, make sure you’ve read [Prerequisites](./Prerequisites).

You can get started with **ProjeCT** in two main ways:

## 1. Docker Compose Setup (Recommended)

**First run** (or after changing Dockerfile/dependencies):

  > **Warning**: setup will take at least 20 minutes or more, with an average of <50 Mbps internet bandwidth

  ```bash
  # optionally enabled BuildKit for faster caching
  export DOCKER_BUILDKIT=1
  docker compose up --build
  ```

> **Subsequent runs** (no rebuild needed unless you’ve changed Dockerfile or deps):

  ```bash
  docker compose up
  ```

  **Stop services**:

  ```bash
  docker compose down
  ```

* **Backend** → [http://localhost:8000/](http://localhost:8000)
* **Frontend** → [http://localhost:4200/](http://localhost:4200) (with `/api` automatically proxied to the backend)

**Shell access for debugging**
To open a shell inside the backend container (with your code bind-mounted for live-reload), run:

```bash
docker compose run --service-ports backend /bin/bash
```

## 2. Manual Setup

If you prefer to install and run everything on your host machine:

* Follow the instructions in [Manual Setup](./Manual-Setup).