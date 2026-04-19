# 5. Docker Images & Dockerfile Reference Guide

[Back to Index](../README.md)

This chapter provides a comprehensive, exhaustive reference for writing `Dockerfile`s, aligned with the official Docker documentation. It details every major instruction, standard flags, expected behaviors, and critical anti-patterns.

## 5.1. The Architecture of a Docker Image

A Docker image is a read-only template built from a series of instructions. Each instruction in a `Dockerfile` creates a **layer**. 

*   **Union File System:** Docker uses a Union File System (like `overlay2`) to combine these layers into a single cohesive filesystem. 
*   **Layer Caching:** When you run `docker build`, Docker checks if a layer already exists in its cache. If the instruction and the files it acts upon haven't changed, Docker reuses the cached layer, saving immense amounts of time.
*   **Cache Invalidation:** If one layer changes (e.g., `COPY . .` when a source file changes), the cache for that layer *and all subsequent layers below it* is instantly invalidated and rebuilt from scratch.

### Parser Directives
Parser directives affect how subsequent lines in a Dockerfile are handled. They must be at the very top of the file.
*   **Syntax:** `# directive=value`
*   **`# syntax=docker/dockerfile:1`**: (Highly Recommended). This instructs the Docker BuildKit engine to use the latest version 1.x syntax. It unlocks advanced features like `RUN --mount`.
*   **`# escape=\`**: Changes the escape character from the default `\` to something else (usually `` ` `` on Windows to avoid path collision).

---

## 5.2. Exhaustive Instruction Reference

### `FROM`
Initializes a new build stage and sets the **Base Image**. A valid `Dockerfile` must start with a `FROM` instruction (after parser directives or a globally scoped `ARG`).

*   **Syntax:** `FROM [--platform=<platform>] <image>[:<tag>] [AS <name>]`
*   **Flags:**
    *   `--platform=linux/amd64`: Forces the architecture if you are running on an ARM machine (like Apple Silicon) but need an Intel image.
    *   `AS <name>`: Names this build stage. Essential for Multi-stage builds.
*   **Pitfall - The `latest` tag:** Never use `FROM ubuntu:latest` in production. It is a moving target. If Ubuntu releases a breaking change, your next build will fail unexpectedly. Always pin to an explicit tag (e.g., `FROM ubuntu:22.04`).

### `WORKDIR`
Sets the working directory for any `RUN`, `CMD`, `ENTRYPOINT`, `COPY`, and `ADD` instructions that follow it.

*   **Syntax:** `WORKDIR /path/to/workdir`
*   **Expected Behavior:** If the directory does not exist, Docker will create it automatically, even if it's nested deep (e.g., `WORKDIR /a/b/c/d`). If a relative path is provided, it is relative to the path of the previous `WORKDIR`.
*   **Pitfall - Using `cd`:** Do not use `RUN cd /app`. Each `RUN` step executes in a brand new, isolated shell container. As soon as the `RUN cd /app` command finishes, that temporary container is deleted, and the path resets. Always use `WORKDIR`.

### `COPY`
Copies files or directories from the host machine's build context into the container filesystem.

*   **Syntax:** `COPY [--chown=<user>:<group>] [--chmod=<perms>] <src>... <dest>`
*   **Flags:**
    *   `--chown=user:group`: Modifies the ownership of the copied files immediately, preventing permission issues without requiring a separate, layer-bloating `RUN chown` step.
    *   `--link`: (BuildKit only). Copies files into an isolated layer that can be reused even if preceding layers are invalidated. Massive performance boost.
    *   `--from=<name>`: Copies files from a previous build stage (defined via `FROM ... AS <name>`) instead of the host machine.
*   **Expected Behavior:** If `<src>` is a directory, the entire contents of the directory are copied, including metadata, but the directory *itself* is not copied. If `<dest>` doesn't exist, it is created along with all missing directories in its path.
*   **Pitfall:** `COPY . .` will copy everything, including massive `node_modules` or `.git` folders. You must use a `.dockerignore` file.

### `ADD`
Similar to `COPY`, but adds two additional features: extracting local archives and downloading remote URLs.

*   **Syntax:** `ADD [--chown=<user>:<group>] [--checksum=<checksum>] <src>... <dest>`
*   **Flags:**
    *   `--checksum=<sha256:hash>`: Verifies the integrity of a remotely downloaded file.
*   **Expected Behavior:** If `<src>` is a recognized compressed archive format (tar, gzip, bzip2, xz) from the *local* build context, it is automatically unpacked as a directory.
*   **Pitfall:** Do not use `ADD` unless you specifically need the auto-extraction feature. The official Docker docs explicitly advise using `COPY` because its behavior is universally transparent.

### `RUN`
Executes any commands in a new layer on top of the current image and commits the results.

*   **Syntax:**
    *   **Shell Form:** `RUN <command>` (Runs in a shell, `/bin/sh -c` by default). Subtitutes environment variables.
    *   **Exec Form:** `RUN ["executable", "param1", "param2"]` (Does *not* invoke a command shell. `RUN [ "echo", "$HOME" ]` will output the literal string `$HOME`).
*   **Flags (Requires BuildKit & `# syntax=docker/dockerfile:1`):**
    *   `--mount=type=cache`: Mounts a temporary cache directory for compilers and package managers (e.g., `RUN --mount=type=cache,target=/root/.npm npm install`). This drastically accelerates subsequent builds without baking the cache into the final image layer.
    *   `--mount=type=secret`: Allows the build to access secure files (like SSH keys) without copying them into the image.
    *   `--network=none`: Disables networking during the execution of this `RUN` step for security.
*   **Pitfall - Layer Bloat:** Running `RUN apt-get update` followed by `RUN apt-get install -y nginx` creates two layers. If the cache is reused months later, `apt-get update` might be skipped, resulting in installing outdated or missing packages. Always chain related commands: `RUN apt-get update && apt-get install -y nginx && rm -rf /var/lib/apt/lists/*`.

### `CMD`
Provides the default command or parameters for an executing container. There can only be one `CMD` instruction in a `Dockerfile`. If you list more than one, only the last `CMD` takes effect.

*   **Syntax:**
    *   `CMD ["executable","param1","param2"]` (Exec form, preferred)
    *   `CMD ["param1","param2"]` (As default parameters to `ENTRYPOINT`)
    *   `CMD command param1 param2` (Shell form, runs under `/bin/sh -c`)
*   **Expected Behavior:** If a user runs `docker run <image> <override_command>`, the `<override_command>` completely replaces the `CMD` instruction.
*   **Pitfall - PID 1 and Signals:** If you use the shell form (`CMD npm start`), the shell (`/bin/sh -c`) becomes PID 1 inside the container. Shells do not pass UNIX signals (like `SIGTERM` when you type `docker stop`). Your graceful shutdown code will never execute, resulting in a forced `SIGKILL` 10 seconds later. Always use the JSON array Exec form: `CMD ["npm", "start"]`.

### `ENTRYPOINT`
Configures a container that will run as an executable. It is structurally similar to `CMD`, but it is much harder to override.

*   **Syntax:**
    *   `ENTRYPOINT ["executable", "param1", "param2"]` (Exec form, preferred)
    *   `ENTRYPOINT command param1 param2` (Shell form)
*   **Expected Behavior:** Command-line arguments to `docker run <image>` will be heavily appended *after* all elements in an exec-form `ENTRYPOINT`, and will override all elements specified using `CMD`.
*   **The Synergy:** Use `ENTRYPOINT` for the unchangeable application binary, and use `CMD` for arguments that the user should be easily able to change.
    ```dockerfile
    ENTRYPOINT ["python3", "app.py"]
    CMD ["--port", "80"]
    ```

### `ENV`
Sets environmental variables within the image and the final running container.

*   **Syntax:** `ENV <key>=<value> ...`
*   **Expected Behavior:** Available to all subsequent layers during build, and permanently available in the running container.
*   **Pitfall:** Do not use `ENV` to pass secrets (passwords, keys). Anyone who can pull the image or run `docker inspect` can read these secrets.

### `ARG`
Defines a variable that users can pass at build-time to the builder with the `docker build --build-arg <varname>=<value>` flag.

*   **Syntax:** `ARG <name>[=<default value>]`
*   **Scope Behavior:** An `ARG` declared before a `FROM` instruction is outside of a build stage and may only be used inside the `FROM` instruction (e.g., `ARG VERSION=latest \n FROM alpine:$VERSION`). To use it inside the stage later, you must declare it again without a value: `ARG VERSION`.
*   **Expected Behavior:** Unlike `ENV`, `ARG` variables are completely gone once the build completes. They do not persist into the running container.

### `EXPOSE`
Informs Docker that the container listens on the specified network ports at runtime.

*   **Syntax:** `EXPOSE <port>[/<protocol>]`
*   **Expected Behavior:** `EXPOSE` does **not** actually publish the port. It functions strictly as documentation for whoever reads the Dockerfile or inspects the image. To actually publish the port, the user must use the `-p` flag on `docker run`.

### `USER`
Sets the user name (or UID) and optionally the user group (or GID) to use as the default user and group for the remainder of the current stage.

*   **Syntax:** `USER <user>[:<group>]`
*   **Pitfall:** Running applications as the default `root` user is extremely dangerous. Create a dedicated unprivileged user via `RUN` and switch to it using `USER` before the `CMD` executes.

### `VOLUME`
Creates a mount point and marks it as holding externally mounted volumes from native host or other containers.

*   **Syntax:** `VOLUME ["/data"]`
*   **Expected Behavior:** When the container starts, Docker ensures a persistent volume is created and attached to that path.
*   **Pitfall:** Any `RUN` steps that change data within the specified `/data` folder *after* the `VOLUME` instruction has been declared will be entirely discarded in the final image. Declare `VOLUME` at the very end of your Dockerfile.

### `HEALTHCHECK`
Tells Docker how to test a container to check that it is still working.

*   **Syntax:** `HEALTHCHECK [OPTIONS] CMD command`
*   **Flags:**
    *   `--interval=DURATION` (default: 30s)
    *   `--timeout=DURATION` (default: 30s)
    *   `--start-period=DURATION` (default: 0s - time to wait for bootstrap before counting failures)
    *   `--retries=N` (default: 3)
*   **Expected Behavior:** The command's exit status indicates the health status (0: success, 1: unhealthy). If a container fails the check consecutively according to `--retries`, Docker marks it as `unhealthy`.
*   **Example:** `HEALTHCHECK --interval=5m --timeout=3s CMD curl -f http://localhost/ || exit 1`

### `ONBUILD`
Adds a trigger instruction to the image that will be executed at a later time, when the image is used as the base for another build.

*   **Syntax:** `ONBUILD <INSTRUCTION>`
*   **Scenario:** You build an image called `node-builder` containing `ONBUILD COPY package.json .`. When someone else creates a Dockerfile starting with `FROM node-builder`, the `COPY package.json .` command automatically executes before their own Dockerfile instructions run.
*   **Pitfall:** `ONBUILD` makes builds magical and unpredictable. Avoid using it unless maintaining a strict framework boilerplate.

---

## 5.3. `.dockerignore` Mechanics

Before the Docker CLI sends the context to the docker daemon, it securely looks for a file named `.dockerignore` in the root directory. If this file exists, the CLI modifies the context to exclude files and directories that match patterns in it.

*   **Syntax:** It uses Go's `filepath.Match` rules.
*   `*/temp*` ignores files starting with `temp` in any immediate subdirectory.
*   `*/*/temp*` ignores files deep within two levels of subdirectories.
*   `**` is an extension that matches any number of directories (e.g., `**/*.md` ignores all markdown files everywhere).
*   `!` explicitly includes a file that was previously excluded (Order matters!).

## 5.4. Advanced: Multi-stage Builds

Multi-stage builds use multiple `FROM` statements in one file. Each `FROM` begins a new stage of the build. You can selectively copy artifacts from one stage to another, leaving behind everything you don't want in the final image.

```dockerfile
# Stage 1: The Heavy Builder Environment
FROM golang:1.20 AS builder
WORKDIR /src
COPY . .
# Compile the binary statically
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o app .

# Stage 2: The Pristine Production Environment
FROM alpine:latest  
RUN apk --no-cache add ca-certificates
WORKDIR /root/
# ONLY copy the binary from the 'builder' stage. Discard the 1GB Go compiler.
COPY --from=builder /src/app .
CMD ["./app"]
```
This is the single most important pattern for generating small, highly secure production images.
