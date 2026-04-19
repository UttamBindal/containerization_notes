# 7. Data Management in Docker

[Back to Index](../README.md)

Containers are inherently stateless. Understanding exactly how Docker handles file systems reveals why data disappears when a container is removed, and how to properly persist critical information like databases or user uploads.

## 7.1. The Ephemeral Nature of Containers (Why data is lost)

As discussed in Chapter 2, containers utilize a Union File System. When a container starts, Docker creates a thin, writeable "container layer" perfectly overlaid upon the read-only image layers. All write operations—creating files, modifying databases, writing logs—occur exclusively within this top ephemeral layer.

When you stop and remove a container using `docker rm`, Docker permanently deletes that writeable layer. The underlying image remains untouched, but any data generated or modified during the container's lifecycle vanishes instantly. This behavior constitutes the "ephemeral nature" of containers. While an ephemeral layer is perfect for temporary cached data or stateless microservices, running stateful applications (like PostgreSQL or MySQL) requires persistent storage solutions independent of the container's lifecycle.

## 7.2. Docker Volumes (Docker-managed persistence)

Volumes provide the most secure and robust mechanism for persisting data in Docker. They solve the ephemeral data problem by storing information outside the container's Union File System entirely.

When you create a volume, Docker provisions a dedicated directory on the host machine (typically residing within `/var/lib/docker/volumes/` on Linux). Docker actively manages this directory. A container mounts this volume into its internal file system hierarchy.

Docker entirely abstracts the host directory path away from the container. The container merely sees a newly mounted folder, oblivious to the host's actual folder structure.

*   **Creation & Usage:** `docker volume create data_vol` creates the volume. You then use the `-v` flag during startup to attach it: `docker run -d -v data_vol:/var/lib/mysql mysql`.
*   **Key Advantages:** Volumes survive the deletion of the container that created them. They allow seamless data sharing between multiple running containers simultaneously. Docker comprehensively manages them, permitting easy backups and preventing accidental deletion by standard non-root users on the host machine.

## 7.3. Bind Mounts (Host-managed persistence)

Bind mounts offer the highest performance and the most direct access interface between a container and a host machine. However, they lack the security and abstraction inherent in Docker volumes.

Unlike a volume (where Docker selects and manages the storage location), a bind mount maps a specific, explicit file or directory path anywhere on the host machine directly into a specific path inside the container. 

The container bypasses its Union File System completely to read and write directly to that specific host directory essentially mirroring it.

*   **Syntax:** Use the `-v` flag, providing an absolute host path followed by the container path: `docker run -it -v /home/user/my_app_code:/usr/src/app python:3.9 bash`.
*   **Primary Use Case:** Developers rely heavily on bind mounts during active coding sessions. By mounting their local IDE's source code folder directly into a container executing the application, any code changes saved locally update instantly within the running container environment, completely eliminating the need to rebuild the image for every minor code edit.
*   **Security Risks:** Bind mounts grant containers direct access to potentially sensitive host files. A misconfigured bind mount could allow a containerized process to modify system files on the host OS.

## 7.4. `tmpfs` Mounts (In-memory storage)

A `tmpfs` mount differs entirely from volumes and bind mounts. It does not persist data on a physical disk anywhere. Instead, it allocates a chunk of the host machine's RAM and mounts it inside the container file system.

When the container writes data to this mount point, it writes directly into active memory.

*   **Syntax:** Use the `--tmpfs` flag: `docker run -d --tmpfs /app/temp_cache nginx`.
*   **Benefits:** Since data never strikes a physical disk, read/write speeds are exceptionally fast. Furthermore, because RAM is volatile, deleting the container guarantees the data evaporates instantly, making `tmpfs` mounts ideal for storing highly sensitive cryptographic keys or handling massive quantities of rapid, temporary caching data that must never persist on disk.

![Docker Storage Options: Bind Mount, Volume, tmpfs](../images/docker_storage_options.png)
