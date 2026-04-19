# 9. Docker Compose Resource Specification

[Back to Index](../README.md)

This chapter serves as a definitive, exhaustive guide to the Docker Compose Specification, incorporating all major configurations, long-syntax options, edge cases, and deployment strategies directly from the official Docker Compose files reference.

## 9.1. The Compose Specification Architecture

Docker Compose is a tool for defining and running multi-container applications. It relies on a declarative YAML file (historically `docker-compose.yml`, but `compose.yaml` is now the preferred modern standard filename).

The Compose file is organized into explicit top-level block definitions:
1.  **`version`:** *(Deprecated/Informational).* Modern Compose parsers automatically infer the schema version. It is no longer required in modern spec versions.
2.  **`name`:** Defines the project name explicitly (overriding the default behavior of naming the project after the host directory name).
3.  **`services`:** Defines the containers to explicitly run.
4.  **`networks`:** Defines the custom network bridges.
5.  **`volumes`:** Defines persistent Docker-managed data storage.
6.  **`configs`** and **`secrets`:** Defines configuration payloads and secure credentials.

---

## 9.2. Exhaustive `services` Block Guide

A "service" represents an abstraction of a container image and the configuration required to run it.

### `build`
Instructs Compose to dynamically build an image from source instead of pulling it.

*   **Short Syntax:** `build: ./backend/api` (Uses the `Dockerfile` inside that directory).
*   **Long Syntax (The Standard):**
    ```yaml
    build:
      context: ./backend/api
      dockerfile: Dockerfile.prod # Specifies an alternate name
      args: # Passes ARG values to the Dockerfile
        - BUILD_ENV=production
      target: prod-stage # Maps to a specific 'AS' stage in a Multi-stage Dockerfile
      cache_from: # Leverages remote layers for caching
        - my_registry/backend_cache:latest
    ```

### `image`
Specifies the exact image to start the container from. If the image does not exist locally, Compose attempts to pull it.
*   *Expected Behavior:* If you specify *both* `build` and `image`, Compose uses the `build` parameters to compile the container locally, and then tags the resulting local image with the name specified in `image`.

### `depends_on`
Expresses strict startup and shutdown dependency hierarchies between services.

*   **Short Syntax:** `depends_on: ["db", "cache"]` (Starts `db` and `cache` before the current service, but *only* waits for the container process to initialize).
*   **Long Syntax (Robust Architecture):**
    ```yaml
    depends_on:
      db:
        condition: service_healthy # Waits for the HEALTHCHECK to pass
      cache:
        condition: service_started
      migration_job:
        condition: service_completed_successfully # Perfect for one-off Init containers
    ```
*   **Pitfall:** Services explicitly do *not* automatically recreate when their dependencies are restarted. The dependency only governs the initial `docker compose up` launch sequence. 

### `ports`
Exposes container ports.

*   **Short Syntax:** `"HOST:CONTAINER"` or `"CONTAINER"` (allocates a random high host port).
*   **Pitfalls of Short Syntax:**
    *   YAML parses `<` 60 without quotes as base-60 format. Always quote short ports `"80:80"`.
    *   Mapping a port explicitly publishes it on the host machine firewall. This circumvents `iptables` and exposes your container globally if mapped to `0.0.0.0` (the default). Map to `"127.0.0.1:80:80"` to securely restrict traffic to local host access only.
*   **Long Syntax (Highly Specific Routing):**
    ```yaml
    ports:
      - target: 80 # The port inside the container
        published: 8080 # The physically mapped host port
        protocol: tcp
        mode: host # Publishes on the host
    ```

### `volumes`
Mounts host paths or named volumes.

*   **Short Syntax:** `"HOST:CONTAINER:ro"` (read-only) or `"VOLUME_NAME:CONTAINER"`.
*   **Long Syntax:**
    ```yaml
    volumes:
      - type: bind # Connects an explicit host directory
        source: ./src
        target: /app/src
        read_only: true
      - type: volume # Connects a Docker-managed named volume
        source: postgres_data
        target: /var/lib/postgresql/data
      - type: tmpfs # Mounts entirely in RAM
        target: /app/cache
        tmpfs:
          size: 1000b
    ```

### `environment` & `env_file`
Injects environment variables into the container lifecycle.

*   **Hierarchy Pitfall:** Compose variables follow a strict precedence. Variables defined explicitly in `environment:` overwhelmingly override generic variables sourced from an `env_file:`.

### `deploy`
Configures resources and strategies, primarily used when deploying stacks to Docker Swarm or setting explicit resource limits on single-host modern Compose implementations.

*   **Implementation:**
    ```yaml
    deploy:
      replicas: 3 # Scales the service horizontally
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
      resources:
        limits:
          cpus: '0.50' # Restricts container to exactly half a core
          memory: 512M # Prevents RAM exhaustion Service DoS
        reservations:
          cpus: '0.25' # Guarantees resources
    ```

### `network_mode` & `networks`
Configures container network connectivity.

*   **`network_mode: host`:** Disables all network namespaces. The container shares the host firewall completely.
*   **`networks:` Block (Connectivity):**
    ```yaml
    networks:
      frontend:
        aliases:
          - web_app_cluster # Explicit DNS naming within this network
      backend:
        ipv4_address: 172.16.238.10 # Hardcodes an IP (generally an anti-pattern)
    ```

### `healthcheck`
Declares a health check run by the Docker engine to rigidly determine a container's "ready" state for `depends_on`.
```yaml
healthcheck:
  test: ["CMD-SHELL", "curl -f http://localhost:8080 || exit 1"]
  interval: 1m30s
  timeout: 10s
  retries: 3
  start_period: 40s # Waits 40s after boot before failing initial checks
```

---

## 9.3. Complex Architectures (Top-Level Structuring)

### Top-Level `volumes`
To configure named volumes explicitly, you must define them globally at the root of `compose.yaml`.
```yaml
volumes:
  db-data:
    driver: local
  nfs-data:
    driver: local
    driver_opts:
      type: nfs
      o: addr=10.0.0.10,rw
      device: ":/var/nfs"
```

### Top-Level `networks`
Networks allow absolute isolation.
```yaml
networks:
  frontend_net:
    driver: bridge
  backend_net:
    internal: true # Cannot physically access the external internet. Maximum security.
```

### Top-Level `secrets`
Grants services secure access to credentials mapped securely into `/run/secrets/`.
```yaml
secrets:
  db_password:
    file: ./secure_db_password.txt
  external_api_key:
    external: true # Indicates Docker Swarm/Host explicitly manages this secret already
```
Services then access this via:
```yaml
services:
  web:
    secrets:
      - db_password
```

---

## 9.4. Advanced Deployment Mechanics

### Extension Fields (`x-`)
YAML allows explicit anchors (`&`) and aliases (`*`) to eliminate massive code duplication. Compose explicitly supports top-level field names starting with `x-` for this purpose.

```yaml
# Define an enormous fragment once
x-logging: &default-logging
  driver: "json-file"
  options:
    max-size: "10m"
    max-file: "5"

services:
  web:
    <<: *default-logging # Merge the entire fragment natively into this service
  db:
    <<: *default-logging
```

### Profiles
Profiles categorically group services to be started exclusively for strictly defined use-cases (e.g., separating `debug`, `test`, or `monitoring` tools from core functionality).

```yaml
services:
  web:
    image: nginx
    # Started normally via `docker compose up`

  phpmyadmin:
    image: phpmyadmin
    profiles: ["debug"]
    # Only starts if an engineer explicitly runs `docker compose --profile debug up`
```

### Compose Overrides (`compose.override.yaml`)
Compose implicitly reads two files by default: `compose.yaml` and `compose.override.yaml`. 
*   **The Base File:** Committed to Version Control. Contains the core architecture (Networks, Volumes).
*   **The Override:** Handled locally. It intelligently merges arrays and dictionaries. An explicit value in the override overrides the exact identical key in the base file. This is the cornerstone of managing Development versus Production environments.
