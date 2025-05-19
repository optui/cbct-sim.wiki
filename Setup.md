Before you begin, make sure you've read [Prerequisites](./Prerequisites).

You can get started with **ProjeCT** in two main ways:

## 1. Docker Setup (Recommended)

1. **Build the image**

    ```bash
    docker build -t project-dev .
    ```

2. **Run the container**

    ```bash
    docker run -p 8000:8000 -p 4200:4200 project-dev
    ```

3. **Shell access for debugging**

    ```bash
    docker run -it --entrypoint /bin/bash project-dev
    ```

## 2. Manual Setup

Follow for a full manual development environment:

- [Manual Setup](./Manual-Setup)
