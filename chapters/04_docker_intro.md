# 4. Introduction to Docker

[Back to Index](../README.md)

Docker emerged in 2013 and fundamentally completely changed how the software industry builds, ships, and runs applications. While Linux had supported containerization constructs for years via specialized kernels and LXC, Docker introduced a developer-friendly platform that democratized the technology.

## 4.1. The Docker Revolution: Why it became the standard

Before Docker, utilizing containers required deep Linux kernel expertise. An engineer had to manually piece together `cgroups`, namespaces, and complex network bridges to achieve isolation. Docker solved this usability crisis.

Docker provided three critical innovations that cemented its status as the industry standard:
1.  **A Standardized Image Format:** Docker introduced the `Dockerfile`. This simple, declarative text file allows developers to define exactly what an application needs to run. Docker then compiles this file into a portable, layered image.
2.  **A Consistent Runtime Environment:** Docker abstracts away the underlying host OS differences. A container image built on an Ubuntu laptop will run identically on a Red Hat Enterprise Linux server in the cloud, completely eliminating the "it works on my machine" problem.
3.  **A Global Distribution System:** Docker created Docker Hub, a centralized public registry for sharing container images. This ecosystem allowed developers to instantly pull and run pre-configured databases, web servers, and caching layers with a single command.

## 4.2. Docker Architecture (Client, Daemon, Registry)

Docker utilizes a standard client-server architecture. The system comprises three primary components:

*   **The Docker Client (`docker`):** This is the primary user interface. When a developer types a command like `docker run nginx` into their terminal, the client translates that command into an API request and sends it to the Docker Daemon. The client and daemon can reside on the same physical host, or the client can connect to a remote daemon.
*   **The Docker Daemon (`dockerd`):** This background service acts as the brain of the operation on the host machine. The daemon listens for API requests from docker clients. It actively manages all Docker objects on the host, including building images, starting containers, creating networks, and mounting volumes.
*   **The Docker Registry:** This is a storage and distribution system for Docker images. When you instruct Docker to run an image, the daemon first checks its local cache. If the image is absent, the daemon reaches out to a configured registry to pull it down.

## 4.3. The `dockerd` Daemon and Docker CLI

The relationship between the user, the CLI, and the daemon forms the core workflow of Docker.

The **Docker CLI** acts solely as an HTTP client. It communicates with the **Docker Daemon** via a REST API, typically established over a local Unix socket (`/var/run/docker.sock`) or occasionally over over a secure TCP connection.

The daemon constantly runs in the background. It directly interfaces with the Linux kernel's namespaces and `cgroups` to perform the heavy lifting of container creation and resource allocation. If the `dockerd` process crashes or stops, all actively running containers immediately lose their management interface, though modern versions can keep containers running even during a daemon restart (a feature known as "live restore").

## 4.4. Docker Hub and Registries

Docker Hub (hub.docker.com) represents the default, public registry for Docker images. It hosts millions of pre-built images, ranging from official base OS images (like Alpine or Ubuntu) to complex software stacks (like WordPress or specialized databases).

Organizations frequently require private hosting for their proprietary application images. They deploy private container registries, such as Harbor, AWS Elastic Container Registry (ECR), or Google Container Registry (GCR), to securely store and distribute their internal Docker images. The Docker daemon configures seamlessly to pull from and push to these private registries using standard authentication protocols.

![Docker Client-Server Architecture](../images/docker_client_server_architecture.png)
