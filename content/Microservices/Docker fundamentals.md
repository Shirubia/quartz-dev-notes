---
tags:
  - containers
  - docker
  - microservices
  - networking
words:
  2026-12-03: 609
PrevNote: "[[Introduction to containers]]"
---
## Docker's role in container management
* Lightweight, portable containers with dependencies
* Eliminates environment-specific software errors
* Consistent operation across devices and cloud
* Simplifies collaboration, accelerates development
* Focuses on simplicity and efficiency
* Supports both small apps and complex microservices

## Core components of Docker architecture
Docker's architecture follows a client-server model, with key components that simplify containerization.

* **Docker engine & daemon**: manage containers, images, networks, etc.
* **Docker client**: the interface. Sends commands to the daemon via REST API over HTTP or Unix sockets.
* **Docker images**: read-only templates from Dockerfiles, stored in registries like DockerHub. These images create Docker containers.
* **Docker [[Introduction to containers|containers]]**: isolated environments sharing the host OS kernel, but maintaining separate file systems and network settings.
* **Docker registries**: store and share container images.
* **Networking**: enables container communication using bridge or overlay drivers.
* **Docker volumes**: provide persistent storage beyond a container's lifecycle.

### Docker images
* Docker images act as blueprints for running containers.
* Images package application code, libraries, and system tools.
* Images are built in layers, with each layer representing changes.
* Layered design improves storage efficiency and download speed: common layers can be shared across different images, saving storage space and speeding up downloads.
* Images start from a base image and add application dependencies on top.
* Repositories like DockerHub store and version images.

### Docker containers
* [[Introduction to containers|Containers]] are active instances created from Docker images.
* Each container runs in an isolated, self-contained environment.
* Multiple containers can run on the same host without interfering with each other.
* Containers follow a lifecycle: create, run, stop or delete.
* Lightweight design enables fast startup and easy scaling.
* Lifecycle management prevents resource conflicts and clutter (e.g. avoiding leftover processes).

### Building images with Dockerfiles
* A Dockerfile is a simple text file that contains instructions to build images step-by-step.
	* It defines how to assemble the application environment, starting from a base image and adding layers such as software installations, configuration files, and application code.
* It uses specific commands like:
  `FROM` to specify the base image
  `RUN` to execute commands
  `COPY` to add files
  `CMD` to define the default command when the container starts
* They automate the image creation process, so builds are consistent and repeatable.
* This automation reduces manual errors and speeds up deployment.
* Dockerfiles enable precise control on how the application environments are constructed, making it easier to update, share, and maintain containerized applications across teams.

### End-to-end Docker workflow
```mermaid
flowchart LR
    A[Developer] --> B[Dockerfile] --> C[Docker image] --> D[DockerHub] --> E[Docker container]
```

1. Developer writes application code along with the Dockerfile → this Dockerfile defines the environment and dependencies the application needs.
2. Using this Dockerfile, Docker builds an image: a lightweight, standalone package that contains everything required to run the application.
3. Once the image is ready, it can be pushed to DockerHub, which is a cloud-based repository for storing and sharing Docker images.
4. From DockerHub, the image can be pulled to any host machine that has Docker installed.
5. On that host, the image is launched as a [[Introduction to containers |container]] → an isolated runtime environment that ensures the application runs the same way no matter where it's deployed.

### Docker networking
Container networking allows container-to-container and external communication.
* Bridge networks connect containers on the same host with isolation → enabling interaction without exposing services outside the host.
* Host networking allows containers to share the host network stack → improves performance, but reduces isolation between containers.
* Overlay networks enable communication across multiple hosts, an important feature for distributed microservices running in clusters.
* Port mapping links container ports to host ports, to allow external access to containerized apps → exposes container services through host ports.