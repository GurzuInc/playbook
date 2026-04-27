# 4. Container-Based Infrastructure & Deployment

Containers are how we package applications so they run **the same way everywhere** — on a developer laptop, in CI, in staging, and in production.

## 4.1 Docker

**Docker** is a containerization platform that packages an application and all its dependencies into a container. Containers ensure that the application runs consistently across different environments.

### Why we use Docker

- **Environment consistency** across development, testing, and production.
- **Simplified deployment** — one artifact, runs anywhere Docker runs.
- **Isolation of services** — each service runs in its own predictable sandbox.
- **Faster application startup** compared to traditional VMs.
- **Efficient resource usage** compared to virtual machines.

### How Docker works

Docker uses three core building blocks:

- **Dockerfile** — instructions to build an image. Versioned alongside the application code.
- **Docker Image** — the packaged application, immutable and portable.
- **Docker Container** — a running instance of the image.

A clean Dockerfile is part of the deliverable — small, layered for cacheability, and free of secrets or unnecessary build tools in the final image.

## 4.2 Docker Compose

**Docker Compose** is a tool used to define and run **multi-container Docker applications** using a YAML configuration file.

### Why we use Docker Compose

- **Manage multiple services easily** — for a typical Rails app at Gurzu, Compose runs the web app, PostgreSQL, Redis, and a background worker side-by-side from a single `docker-compose.yml`.
- **Simplify development environments** — new contributors can get a full stack running with a single command, no "works on my machine" debugging on day one.
- **Start full application stacks** with one command (`docker compose up`).
- **Configure networking and volumes** between containers explicitly.

For production rollouts of those same Rails services, we typically promote the same Docker image with **Kamal**, so the artifact you ran locally is the one that ships.

## What good container hygiene looks like

- **Small images.** Use slim or distroless base images where possible.
- **Pinned versions.** Avoid `:latest` tags in production. Pin to specific image digests or tags.
- **No secrets baked in.** Secrets are injected at runtime via environment variables or secret managers — never `COPY`'d into images.
- **One concern per container.** A container runs one service, not three.
- **Logs to stdout/stderr.** Containers log to standard streams; centralized logging picks them up from there.
- **Health checks defined.** Containers expose a health endpoint or command so orchestrators can detect bad instances.

---

Previous: [← CI/CD with GitHub Actions](./03-ci-cd.md) | Next: [Cloud Integration →](./05-cloud-integration.md)
