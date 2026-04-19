# 3. Linux Containers (LXC)

[Back to Index](../README.md)

Linux Containers (LXC) represents the precursor to modern container engines like Docker. While namespaces and `cgroups` provide the raw building blocks for isolation in the Linux kernel, they require complex manual configuration. LXC combines these raw kernel features into a cohesive, manageable unit. It provides a simple command-line interface and a library to create and interact with isolated environments.

## 3.1. What is LXC? (System Containers vs. Application Containers)

To understand LXC's role, we must differentiate between two primary container models: System Containers and Application Containers.

Docker and Podman focus rigorously on the **Application Container** model. In this setup, a container exists to run a single specific process, such as a web server or a database daemon. When that single process terminates, the container stops entirely.

LXC focuses on the **System Container** model. A system container acts much more like a traditional Virtual Machine, but without the extreme overhead. When you launch an LXC container, it boots a full `init` system (like `systemd` or `SysVinit`). It starts standard system services like logging daemons (`syslog`), task schedulers (`cron`), and network managers (`NetworkManager`). Users can SSH directly into an LXC container and manage it precisely as they would a full Linux server. It runs multiple processes simultaneously.

## 3.2. Architecture and Use Cases of LXC

LXC leverages `cgroups`, namespaces, and `chroot` internally, but abstracts away the difficult implementation details. The architecture consists of the `lxc` user-space tools (`lxc-create`, `lxc-start`) communicating with the underlying Linux kernel to allocate isolated environments.

**Primary Use Cases:**
*   **Legacy Application Migration:** Moving older applications directly into Docker often fails because they expect a full OS environment. System containers provide that expected environment while maintaining container-level performance and density.
*   **Virtual Private Servers (VPS):** Hosting providers frequently utilize system containers to offer cheap, isolated virtual servers to customers.
*   **Testing and Development Labs:** Administrators can simulate complex network topologies using dozens of lightweight, fully functional Linux environments on a single laptop.

## 3.3. LXC vs. Modern Application Containers (Docker)

Docker actually utilized LXC as its default execution environment during its initial releases. However, Docker eventually replaced LXC with its own implementation (`libcontainer`, now `runc`) to achieve tighter control over the runtime environment.

The fundamental differences revolve around purpose and deployment:
*   **Scope:** LXC provides a general-purpose, full OS environment. Docker packages a software application with its specific dependencies.
*   **Images:** Docker uses layered, copy-on-write images (like a `Dockerfile` compiling into distinct layers). LXC traditionally relies on simple file system templates or rootfs archives. Docker's layered images revolutionize application distribution.
*   **Immutability:** Docker encourages an immutable infrastructure paradigm. You define a container, run it, and destroy it when finished. If you need a change, you build a new image. LXC encourages a mutable paradigm. You start a container, log into it, install packages, and edit configuration files manually over time.

## 3.4. Modern LXD and Incus Managers

While the original low-level tools (`lxc-create`, `lxc-start`) still exist, modern system container management almost exclusively relies on higher-level managers like **LXD** (developed by Canonical) or its community fork **Incus**. 

These managers sit on top of LXC to provide a user-friendly, REST API-driven experience that operates very similarly to managing virtual machines in the cloud. Crucially, their command-line client is simply named `lxc`. If you see someone using `lxc launch` instead of `lxc-start`, they are utilizing the modern manager, not the legacy low-level tools.

### 3.4.1. Accessing the Container (Logging In)

You rarely SSH into a freshly created LXD container because network routing isn't typically set up for external SSH access immediately. Instead, you utilize the `exec` command to directly spawn a shell process inside the running container as the root user.

*   **`lxc exec <container_name> -- bash`**: (Or use `sh` if the container doesn't have bash). This instantly drops you directly into an interactive root terminal inside the container system, fully "logging you in."

### 3.4.2. Essential Container Lifecycle Commands

The modern `lxc` CLI operates around intuitive nouns and verbs (e.g., `lxc <action> <object>`).

*   **`lxc launch <image> <name>`**: The most common command. It downloads an image, creates a container, and starts it immediately. (e.g., `lxc launch ubuntu:22.04 my-server`).
*   **`lxc list`**: Displays a tabular view of all your containers, highlighting their status (Running/Stopped) and active IP addresses.
*   **`lxc delete <name>`**: Permanently destroys a container. You must add the `--force` flag if the container is currently running.
*   **`lxc info <name>`**: Shows detailed operational metrics, including precise memory usage, CPU consumption, and network interface MAC addresses.

### 3.4.3. File Management

You can transfer files into and out of the container completely independently of the container's network or SSH configuration.

*   **`lxc file push <local_path> <container_name>/<path_inside>`**: Uploads a file from your host machine into the container's filesystem.
*   **`lxc file pull <container_name>/<path_inside> <local_path>`**: Downloads a file from the container back to your host machine.

### 3.4.4. State Management (Snapshots)

Managing state is vastly easier with LXD than raw Docker.

*   **`lxc snapshot <name> <snapshot_name>`**: Instantly captures the exact state of the container's entire file system. (e.g., `lxc snapshot my-server pre-update`).
*   **`lxc restore <name> <snapshot_name>`**: Instantly rolls the container back to the exact chronological state captured in the snapshot, obliterating any subsequent changes or mistakes.
*   **`lxc copy <source> <destination>`**: Creates an exact duplicate of an existing container (or a container's snapshot).
*   **`lxc move <source> <destination>`**: Initially used to rename a container locally, but its true power lies in migrating a container to a completely different LXD host server over the internet with zero downtime.

### 3.4.5. Configuration and Images

*   **`lxc image list`**: Displays all container images currently downloaded and cached on your local host daemon.
*   **`lxc config show <name>`**: Displays the specific structural configuration applied directly to a single container.
*   **`lxc profile list` / `lxc profile edit default`**: Profiles allow administrators to define standardized configurations (like specific network bridge attachments, storage quotas, or cloud-init data) and apply them identically to hundreds of individual containers simultaneously.

![Modern LXD/Incus Layout](../images/lxd_incus_architecture.png)
