# Docker Mastery sudo docker ps -a Complete Roadmap

## Course Objective

Develop deep practical understanding of Docker, from creating
images to building and managing multi-container applications.

Learning sequence:

Understand → Reason → Implement → Verify → Troubleshoot.

---

# Module 00 sudo docker ps -a Docker Foundations

Goal: Understand Docker and its architecture.

Lessons:
1. What Docker solves.
2. Docker Engine and Docker daemon.
3. Docker CLI and communication with the daemon.
4. Images versus containers.
5. Docker Hub and image registries.
6. How Docker creates and runs containers.
7. Container lifecycle.

Practical:
- Inspect Docker.
- Pull an image.
- Create and run a container.
- Start, stop and remove containers.

Exit criterion:
Explain the relationship between an image, container,
Docker Engine and image registry.

---

# Module 01 sudo docker ps -a Building Your Own Docker Images

Goal: Create custom Docker images.

Lessons:
1. What an image contains.
2. Dockerfile fundamentals.
3. Build context.
4. FROM and base images.
5. RUN, COPY, ADD and WORKDIR.
6. CMD and ENTRYPOINT.
7. Image layers and build cache.
8. Image tags and versions.
9. Inspecting and managing images.
10. Building a minimal image using FROM scratch.

Practical:
Build custom images, inspect layers, modify images
and compare versions.

Exit criterion:
Independently write a Dockerfile, build an image
and explain its instructions.

---

# Module 02 sudo docker ps -a Existing Images and Image Selection

Goal: Understand and select existing images.

Lessons:
1. Official versus community images.
2. Image maintainers.
3. Python, Nginx, PostgreSQL and Node images.
4. Alpine versus slim versus standard images.
5. Image tags and version pinning.
6. Image entrypoints and defaults.
7. Environment variables supported by images.
8. Image documentation and inspection.
9. Selecting images for projects.

Practical:
Pull, inspect, run and compare official images.

Exit criterion:
Select an appropriate image for a project
and explain the decision.

---

# Module 03 sudo docker ps -a Running Static Websites in Containers

Goal: Run HTML websites using Docker.

Lessons:
1. What a web server does.
2. Nginx and its purpose.
3. HTML files inside containers.
4. Serving files with an existing Nginx image.
5. Building a custom website image.
6. Container ports versus host ports.
7. Port publishing.
8. Logs and troubleshooting.
9. Updating content and rebuilding images.

Practical:
- Run HTML using an existing Nginx image.
- Build a custom Nginx website image.
- Access the website through a browser.

Exit criterion:
Run a static website entirely through Docker.

---

# Module 04 sudo docker ps -a Container Runtime and Management

Goal: Understand container execution and lifecycle.

Lessons:
1. Container processes.
2. Foreground versus detached execution.
3. Container names and IDs.
4. Start, stop, restart and remove.
5. Inspecting containers.
6. Executing commands inside containers.
7. Reading logs.
8. Runtime environment variables.
9. Container filesystem and writable layers.
10. Bind mounts and named volumes.

Practical:
Manage containers, investigate failures
and understand container data.

Exit criterion:
Diagnose common container lifecycle
and filesystem problems.

---

# Module 05 sudo docker ps -a Multi-Container Applications

Goal: Run Django and PostgreSQL separately.

Lessons:
1. Why applications use multiple containers.
2. Building a Django image.
3. Using the official PostgreSQL image.
4. PostgreSQL initialization variables.
5. Django runtime environment variables.
6. Docker bridge networks.
7. Container-to-container communication.
8. Container names and Docker DNS.
9. Internal versus published ports.
10. Database connection troubleshooting.
11. Running migrations.
12. Running Django with Gunicorn.

Practical:
Build and run Django and PostgreSQL independently,
connect them and verify the application.

Exit criterion:
Operate the two-container application without Compose.

---

# Module 06 sudo docker ps -a Docker Compose

Goal: Manage multi-container applications with Compose.

Lessons:
1. What Docker Compose solves.
2. compose.yaml fundamentals.
3. Services, images and builds.
4. environment and env_file.
5. Project-level .env interpolation.
6. Networks and service-name DNS.
7. Volumes and database persistence.
8. depends_on and service readiness.
9. Health checks.
10. up, down, build, ps, logs and exec.
11. Rebuilding and recreating services.
12. Troubleshooting Compose applications.

Practical:
Reproduce the Django/PostgreSQL environment using Compose.

Exit criterion:
Rebuild the application from Compose configuration
and verify that it works.

---

# Module 07 sudo docker ps -a Docker Mastery Capstone

Goal: Demonstrate independent Docker knowledge.

Projects:
1. Build a custom image without copying a tutorial.
2. Run a static website container.
3. Build a Django image.
4. Run PostgreSQL separately.
5. Connect both services manually.
6. Reproduce the setup using Compose.
7. Diagnose deliberately introduced Docker errors.
8. Rebuild the environment and verify persistence.

Exit criterion:
Independently explain, build, run, connect,
troubleshoot and rebuild the environment.

---

## Scope boundaries

This course focuses on Docker images, containers,
container runtime, networking, storage and Compose.

It does not include Kubernetes, Terraform,
Redis/Celery implementation or unrelated deployment topics.

## Learning rules

- One concept at a time.
- Explain before implementation.
- Use official documentation for new concepts.
- The learner writes commands and configuration.
- Verify with actual output.
- Diagnose real errors instead of guessing.
- Do not advance before the module exit criteria are met.
