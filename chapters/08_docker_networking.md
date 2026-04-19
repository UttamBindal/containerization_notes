# 8. Docker Networking

[Back to Index](../README.md)

Connecting isolated containers forms the backbone of distributed architectures. Docker abstracts the incredible complexity of Linux networking into a simplified, manageable system using configurable network drivers.

## 8.1. Default Network Drivers (`bridge`, `host`, `none`)

When you install Docker, it automatically configures several default virtual networks. Every new container must attach to one of these networks to communicate with other containers or the outside internet.

Docker provides three primary networking drivers:

*   **The `bridge` Network (Default):** This represents the default behavior. Docker creates a virtual software bridge (typically named `docker0` on Linux) on the host machine. Every new container receives its own distinct internal IP address on a private subnet (e.g., 172.17.0.x). The containers connect to this virtual bridge, allowing them to ping each other via IP address. The host acts as a router, establishing outgoing internet access for the containers via Network Address Translation (NAT), while inbound access remains blocked unless explicitly mapped using the `-p` parameter.
*   **The `host` Network (`--net=host`):** This driver completely disables network namespace isolation for the specific container. The container shares the host's networking stack directly. If a web server container listens on port 80 while attached to the host network, no port mapping is required. The web server immediately binds to port 80 on the physical host machine interface. This provides maximum performance but eliminates isolation and prevents launching multiple containers listening on the same specific port.
*   **The `none` Network (`--net=none`):** This creates a container with a loopback interface (`localhost`) but absolutely no external network cards. The container is completely isolated from the host and all other network environments. Use this configuration exclusively for highly secure, air-gapped tasks like encrypted data processing.

## 8.2. Creating User-Defined Bridge Networks

Relying entirely on the default `bridge` presents a significant issue: security and discoverability. All unconfigured containers land on the exact same default network. This structure allows any application on the host to attempt communication with any other application simply by guessing its internal IP address.

Docker solved this by introducing user-defined bridge networks.

Administrators actively create custom network segments: `docker network create my_frontend_net`. 

When launching containers, you attach them specifically to that segment: `docker run --net=my_frontend_net web_app`. 

This design pattern isolates related services. Containers on `my_frontend_net` can communicate freely, but they remain entirely invisible to and unreachable from containers securely isolated on `my_backend_net` unless the administrator intentionally connects them. This enforces a strict security boundary across microservices architectures.

## 8.3. Container-to-Container Communication & DNS Resolution

In the early days of Docker, connecting containers required rigid and complex linked aliases (`--link`). Today, user-defined networks provide built-in DNS resolution, completely replacing the legacy linking system.

Docker runs an embedded DNS server. When containers reside on the same user-defined bridge network, their container names and aliases automatically register into this DNS system.

If a database container is named `db_server`, a web application container running on the identical network segment simply resolves the hostname `db_server` to connect, completely ignoring the underlying dynamic IP address. This behavior ensures that when containers crash and auto-restart with new internal IP addresses, the communication links between applications never break.

This service discovery mechanism forms the critical foundation for orchestrating massive multi-container applications easily.

![Docker Networking: User-Defined Bridge isolation](../images/docker_bridge_networking.png)
