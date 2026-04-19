# Complete Notes on Containers, LXC, and Docker

These notes will take you from the foundational concepts of OS-level virtualization to practical, advanced usage of modern container tools.

## Index

*   **1. [Introduction to Virtualization and Containers](./chapters/01_introduction.md#1-introduction-to-virtualization-and-containers)**
    *   1.1. [The Bare Metal Era & Server Sprawl](./chapters/01_introduction.md#11-the-bare-metal-era--server-sprawl)
    *   1.2. [Hypervisor-based Virtualization (VMs)](./chapters/01_introduction.md#12-hypervisor-based-virtualization-vms)
    *   1.3. [What are Containers?](./chapters/01_introduction.md#13-what-are-containers)
    *   1.4. [Containers vs. Virtual Machines: A Comparative Analysis](./chapters/01_introduction.md#14-containers-vs-virtual-machines-a-comparative-analysis)
*   **2. [Core Linux Technologies Powering Containers](./chapters/02_linux_technologies.md#2-core-linux-technologies-powering-containers)**
    *   2.1. [`chroot` (Change Root) & Jails](./chapters/02_linux_technologies.md#21-chroot-change-root--jails)
    *   2.2. [Linux Namespaces (Process & Resource Isolation)](./chapters/02_linux_technologies.md#22-linux-namespaces-process--resource-isolation)
    *   2.3. [Control Groups (`cgroups`) (Resource Management & Limits)](./chapters/02_linux_technologies.md#23-control-groups-cgroups-resource-management--limits)
    *   2.4. [Union File Systems (UnionFS / OverlayFS)](./chapters/02_linux_technologies.md#24-union-file-systems-unionfs--overlayfs)
*   **3. [Linux Containers (LXC)](./chapters/03_lxc.md#3-linux-containers-lxc)**
    *   3.1. [What is LXC? (System Containers vs. Application Containers)](./chapters/03_lxc.md#31-what-is-lxc-system-containers-vs-application-containers)
    *   3.2. [Architecture and Use Cases of LXC](./chapters/03_lxc.md#32-architecture-and-use-cases-of-lxc)
    *   3.3. [LXC vs. Modern Application Containers (Docker)](./chapters/03_lxc.md#33-lxc-vs-modern-application-containers-docker)
    *   3.4. [Basic LXC Commands Overview](./chapters/03_lxc.md#34-basic-lxc-commands-overview)
*   **4. [Introduction to Docker](./chapters/04_docker_intro.md#4-introduction-to-docker)**
    *   4.1. [The Docker Revolution: Why it became the standard](./chapters/04_docker_intro.md#41-the-docker-revolution-why-it-became-the-standard)
    *   4.2. [Docker Architecture (Client, Daemon, Registry)](./chapters/04_docker_intro.md#42-docker-architecture-client-daemon-registry)
    *   4.3. [The `dockerd` Daemon and Docker CLI](./chapters/04_docker_intro.md#43-the-dockerd-daemon-and-docker-cli)
    *   4.4. [Docker Hub and Registries](./chapters/04_docker_intro.md#44-docker-hub-and-registries)
*   **5. [Docker Images: The Building Blocks](./chapters/05_docker_images.md#5-docker-images-the-building-blocks)**
    *   5.1. [What is a Docker Image? (Layers and Caching)](./chapters/05_docker_images.md#51-what-is-a-docker-image-layers-and-caching)
    *   5.2. [Detailed Guide: Writing a `Dockerfile`](./chapters/05_docker_images.md#52-detailed-guide-writing-a-dockerfile)
        *   Choosing the right Base Image (`FROM`)
        *   Executing Commands (`RUN`) and Layer Optimization
        *   Copying Files (`COPY` vs. `ADD`)
        *   Setting Environment Variables (`ENV` & `ARG`)
        *   Exposing Ports (`EXPOSE`)
        *   Defining Execution Context (`USER`, `WORKDIR`)
        *   Starting the Container (`CMD` vs. `ENTRYPOINT` and their interactions)
        *   Healthchecks (`HEALTHCHECK`)
    *   5.3. [Best Practices for Writing Efficient `Dockerfile`s (.dockerignore, reducing layers)](./chapters/05_docker_images.md#53-best-practices-for-writing-efficient-dockerfiles-dockerignore-reducing-layers)
    *   5.4. [Multi-stage Builds for Smaller Images (Practical Example)](./chapters/05_docker_images.md#54-multi-stage-builds-for-smaller-images-practical-example)
*   **6. [Docker Containers in Action](./chapters/06_docker_containers.md#6-docker-containers-in-action)**
    *   6.1. [Container Lifecycle (`create`, `start`, `stop`, `kill`, `rm`)](./chapters/06_docker_containers.md#61-container-lifecycle-create-start-stop-kill-rm)
    *   6.2. [Interactive (`-it`) vs. Detached (`-d`) modes](./chapters/06_docker_containers.md#62-interactive--it-vs-detached--d-modes)
    *   6.3. [Port Mapping and Exposing Services (`-p`)](./chapters/06_docker_containers.md#63-port-mapping-and-exposing-services--p)
    *   6.4. [Inspecting and Debugging (`logs`, `exec`, `inspect`)](./chapters/06_docker_containers.md#64-inspecting-and-debugging-logs-exec-inspect)
*   **7. [Data Management in Docker](./chapters/07_data_management.md#7-data-management-in-docker)**
    *   7.1. [The Ephemeral Nature of Containers (Why data is lost)](./chapters/07_data_management.md#71-the-ephemeral-nature-of-containers-why-data-is-lost)
    *   7.2. [Docker Volumes (Docker-managed persistence)](./chapters/07_data_management.md#72-docker-volumes-docker-managed-persistence)
    *   7.3. [Bind Mounts (Host-managed persistence)](./chapters/07_data_management.md#73-bind-mounts-host-managed-persistence)
    *   7.4. [`tmpfs` Mounts (In-memory storage)](./chapters/07_data_management.md#74-tmpfs-mounts-in-memory-storage)
*   **8. [Docker Networking](./chapters/08_docker_networking.md#8-docker-networking)**
    *   8.1. [Default Network Drivers (`bridge`, `host`, `none`)](./chapters/08_docker_networking.md#81-default-network-drivers-bridge-host-none)
    *   8.2. [Creating User-Defined Bridge Networks](./chapters/08_docker_networking.md#82-creating-user-defined-bridge-networks)
    *   8.3. [Container-to-Container Communication & DNS Resolution](./chapters/08_docker_networking.md#83-container-to-container-communication--dns-resolution)
*   **9. [Multi-Container Applications with Docker Compose](./chapters/09_docker_compose.md#9-multi-container-applications-with-docker-compose)**
    *   9.1. [Introduction to Compose and the Compose Specification](./chapters/09_docker_compose.md#91-introduction-to-compose-and-the-compose-specification)
    *   9.2. [Detailed Guide: Writing a `docker-compose.yml` File](./chapters/09_docker_compose.md#92-detailed-guide-writing-a-docker-composeyml-file)
        *   Version / Top-level Elements (`services`, `networks`, `volumes`)
        *   Defining Services (`image`, `build`, `ports`, `environment`, `depends_on`)
        *   Managing Configuration and Secrets (`env_file`, `secrets`)
        *   Volume Mapping (Named volumes vs. Bind mounts in Compose)
        *   Network Configuration (Aliases, custom networks, bridge configurations)
        *   Service Profiles and Restart Policies (`restart: always`, `unless-stopped`)
    *   9.3. [Essential Compose CLI commands (`up`, `down`, `logs`, `build`, `exec`)](./chapters/09_docker_compose.md#93-essential-compose-cli-commands-up-down-logs-build-exec)
    *   9.4. [Scaling Services and Handling Multiple Environments (Overrides)](./chapters/09_docker_compose.md#94-scaling-services-and-handling-multiple-environments-overrides)
*   **10. [Security and Best Practices](./chapters/10_security.md#10-security-and-best-practices)**
    *   10.1. [Running as a Non-Root User](./chapters/10_security.md#101-running-as-a-non-root-user)
    *   10.2. [Image Scanning and Managing Vulnerabilities](./chapters/10_security.md#102-image-scanning-and-managing-vulnerabilities)
    *   10.3. [Enforcing Resource Limits (CPU/Memory constraints)](./chapters/10_security.md#103-enforcing-resource-limits-cpumemory-constraints)
*   **11. [Beyond Docker: The Broader Ecosystem & Alternatives](./chapters/11_beyond_docker.md#11-beyond-docker-the-broader-ecosystem--alternatives)**
    *   11.1. [OCI Standards (`containerd` and `runc`)](./chapters/11_beyond_docker.md#111-oci-standards-containerd-and-runc)
    *   11.2. [Podman: The Daemonless Alternative](./chapters/11_beyond_docker.md#112-podman-the-daemonless-alternative)
        *   Architecture Differences (Daemon vs. Fork-exec model)
        *   Security: Rootless Containers out-of-the-box
        *   Systemd Integration (`podman generate systemd`)
        *   CLI Compatibility (Alias `docker=podman`)
        *   Docker vs. Podman: A Feature Comparison & When to use which
    *   11.3. [A Brief Glimpse into Container Orchestration (Kubernetes)](./chapters/11_beyond_docker.md#113-a-brief-glimpse-into-container-orchestration-kubernetes)
