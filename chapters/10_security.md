# 10. Security and Best Practices

[Back to Index](../README.md)

Containers provide robust isolation, but they are not inherently secure out-of-the-box. Administrators and developers must actively implement the principle of least privilege. Because containers share the host's Linux kernel, a vulnerability in one containerized application can potentially compromise the entire host system if security defaults remain unchanged.

## 10.1. Running as a Non-Root User

By default, the primary process inside a Docker container executes as the powerful `root` user (UID 0). Consequently, if a malicious actor completely breaches the containerized application and escapes the container boundary, they emerge onto the host operating system retaining those devastating `root` privileges.

You must explicitly prevent this scenario.

The most effective mitigation involves ensuring the application runs as a restricted, unprivileged user. You implement this directly within the `Dockerfile`.

*   **Implementation:** Use the `RUN` command to create a new user group and a dedicated system user. Then, utilize the `USER` directive to switch the execution context to that new, restricted identity right before declaring the `CMD` or `ENTRYPOINT`.
*   *Example snippet inside a Dockerfile:*
    ```dockerfile
    RUN addgroup -S myappgroup && adduser -S myappuser -G myappgroup
    USER myappuser
    CMD ["node", "app.js"]
    ```
When combined with strict file permissions inside the image, this fundamentally limits the blast radius of any successful application compromise.

## 10.2. Image Scanning and Managing Vulnerabilities

A container image frequently stacks dozens of layers sourced from various public repositories, incorporating thousands of pre-built system libraries written by unknown third parties. These dependencies reliably accumulating critical security vulnerabilities over time.

Securing a container ecosystem demands continuous, automated vulnerability scanning.

When you push a newly built image to a modern registry (like Docker Hub, AWS ECR, or specialized platforms like Snyk), the registry's integrated scanner actively decomposes the image layers. It compares every installed package and library against global databases of Common Vulnerabilities and Exposures (CVEs). 

If the scanner identifies outdated software containing known exploits (e.g., an unpatched version of OpenSSL or a vulnerable version of Log4j), it flags the image. Development teams must incorporate this scanning directly into their Continuous Integration (CI) pipelines, categorically refusing to deploy any image that fails a critical severity risk assessment. Furthermore, always utilize minimal base images (like Alpine Linux or Google's "distroless" images) to drastically reduce the sheer number of libraries present in the container, directly minimizing the potential attack surface.

## 10.3. Enforcing Resource Limits (CPU/Memory constraints)

A single runaway container process experiencing an infinite loop or a catastrophic memory leak can consume 100% of the host machine's processing power and RAM. This resource exhaustion triggers a denial-of-service condition, instantly crashing every other containerized application sharing that host.

To prevent this "noisy neighbor" problem, you must rigidly enforce resource constraints using the underlying Linux `cgroups` functionality previously discussed in Chapter 2.

Docker parameters control these limits decisively during container launch.
*   **Memory Limitation:** The `-m` or `--memory` flag sets a hard limit on the absolute maximum RAM the container can consume. If the specific process attempts to exceed this defined threshold, the Linux kernel's Out-Of-Memory (OOM) killer immediately terminates the container process.
    *   *Example:* `docker run -d -m 512m my_app`
*   **CPU Limitation:** The `--cpus` flag restricts the container to a precise fraction of the host machine's total CPU cycles. 
    *   *Example:* `docker run -d --cpus="1.5" my_app` ensures the application never utilizes more than one and a half CPU cores, regardless of how aggressively the process demands processing time.

Enforcing these strict limits guarantees resource availability for critical system functions and ensures the stability of the entire Docker host.

![Docker Container Security Concepts](../images/docker_container_security.png)
