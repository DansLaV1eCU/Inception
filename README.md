*This project has been created as part of the 42 curriculum by llupache.*

# Inception

## Description

**Inception** is a system administration and DevOps project from the 42 curriculum aimed at deepening knowledge of containerization, orchestration, and service isolation using **Docker** and **Docker Compose**.

The goal of the project is to deploy a multi-container web infrastructure running on a virtual machine, where each service runs inside its own dedicated container built from a custom `Dockerfile` based on **Debian Bookworm**:

* **NGINX:** Acts as the single entry point to the infrastructure over **HTTPS** (`port 443`) using **TLSv1.2** and **TLSv1.3** with a self-signed SSL certificate.
* **WordPress + PHP-FPM:** Hosts the CMS application, automatically configured and initialized via **WP-CLI**, listening internally on `port 9000`.
* **MariaDB:** Stores all WordPress database records persistently and listens internally on `port 3306`.

All services communicate through a dedicated user-defined Docker `bridge` network (`inception-network`), persist data via bind-mounted volumes mapped to `/home/llupache/data/`, and manage sensitive credentials securely through **Docker Secrets**.

---

## Instructions

### Prerequisites

* A Linux virtual machine with **Docker Engine**, **Docker Compose** (v2+), **GNU Make**, and **OpenSSL** installed.
* Local domain resolution configured in `/etc/hosts`:
  ```bash
  echo "127.0.0.1 llupache.42.fr" | sudo tee -a /etc/hosts
  ```

### Configuration

1. **Create the environment file (`srcs/.env`):**
   ```env
   DOMAIN_NAME=llupache.42.fr
   MYSQL_DATABASE=wordpress_db
   MYSQL_USER=wp_user
   USER=llupache

   WP_TITLE=Inception
   WP_ADMIN_USER=llupache
   WP_ADMIN_EMAIL=llupache@student.42prague.com
   WP_USER=regularuser
   WP_USER_EMAIL=user@example.com
   ```

2. **Create the Docker Secrets files in `secrets/`:**
   ```bash
   mkdir -p secrets
   echo "<your_db_root_password>" > secrets/db_root_password.txt
   echo "<your_db_password>" > secrets/db_password.txt
   echo "<your_wp_admin_password>" > secrets/wp_admin_password.txt
   echo "<your_wp_user_password>" > secrets/wp_user_password.txt
   chmod 600 secrets/*.txt
   ```

### Build & Execution

Use the provided `Makefile` from the root of the repository:

* **Build images and start all containers:**
  ```bash
  make all
  ```
* **Stop and remove containers/networks (preserving persistent data):**
  ```bash
  make down
  ```
* **Start existing containers:**
  ```bash
  make up
  ```
* **Full cleanup (removes containers, images, volumes, and `/home/llupache/data`):**
  ```bash
  make fclean
  ```
* **Rebuild the entire infrastructure from scratch:**
  ```bash
  make re
  ```

Once running, access the website at **`https://llupache.42.fr`** and the WordPress admin panel at **`https://llupache.42.fr/wp-admin`**.

---

## Project Architecture & Technical Comparisons

### Virtual Machines vs. Docker

| Feature | Virtual Machines (VMs) | Docker Containers |
| :--- | :--- | :--- |
| **Architecture** | Emulates full hardware and runs a complete guest OS kernel on top of a hypervisor. | Shares the host OS kernel and isolates processes using Linux namespaces and cgroups. |
| **Resource Overhead** | Heavy: requires dedicated RAM, CPU cores, and gigabytes of disk space per VM. | Lightweight: minimal memory and CPU overhead; images are typically tens to hundreds of MBs. |
| **Startup Time** | Minutes (full OS boot sequence). | Seconds (starts a single isolated foreground process). |
| **Isolation Level** | Hardware-level isolation (strongest boundary between guest OS kernels). | Process-level isolation on a shared kernel. |

### Secrets vs. Environment Variables

| Feature | Environment Variables (`.env`) | Docker Secrets (`/run/secrets/`) |
| :--- | :--- | :--- |
| **Storage & Exposure** | Passed directly into container environment; visible via `docker inspect` and inherited by child processes. | Mounted as read-only files in an in-memory filesystem (`tmpfs`) inside `/run/secrets/`. |
| **Image Layer Safety** | Risk of leaking into image metadata if defined via `ENV` in a `Dockerfile`. | Never baked into image layers or exposed in `docker inspect` output. |
| **Best Use Case** | Non-sensitive configuration (`DOMAIN_NAME`, `MYSQL_DATABASE`, `MYSQL_USER`, table prefixes). | Sensitive credentials (database passwords, WordPress admin and user passwords). |

### Docker Network vs. Host Network

| Feature | User-Defined `bridge` Network | `host` Network Mode |
| :--- | :--- | :--- |
| **Network Isolation** | Containers live in an isolated private subnet; internal ports (`3306`, `9000`) are inaccessible from outside. | Removes network isolation; container shares the host's network interfaces directly. |
| **Service Discovery** | Built-in Docker DNS allows containers to resolve each other by service name (`mariadb`, `wordpress`). | Services must communicate via `localhost` and risk port conflicts with the host. |
| **Port Exposure** | Explicit control via `ports:` (`443:443` on NGINX only). | All listening ports inside the container are immediately exposed on the host. |

### Docker Volumes vs. Bind Mounts

| Feature | Standard Docker Volumes | Bind Mounts (Configured via `local` driver) |
| :--- | :--- | :--- |
| **Storage Location** | Managed entirely by Docker inside `/var/lib/docker/volumes/`. | Mapped to an explicit host path (`/home/llupache/data/mariadb` and `/home/llupache/data/wordpress`). |
| **Host Accessibility** | Abstracted from the user's home directory; accessed primarily through Docker CLI. | Directly visible and inspectable on the host filesystem as required by the 42 Inception subject. |
| **Lifecycle** | Persists across container restarts and removals until explicitly pruned. | Persists on the host filesystem independently of container lifecycles. |

---

## Resources

### Documentation & References

* [Docker Official Documentation](https://docs.docker.com/) — Dockerfile best practices, networking, and storage.
* [Docker Compose Specification](https://docs.docker.com/compose/compose-file/) — Service orchestration, health/dependency management, and Docker Secrets.
* [NGINX Documentation](https://nginx.org/en/docs/) — SSL/TLS termination, FastCGI proxying, and HTTP security headers.
* [MariaDB Knowledge Base](https://mariadb.com/kb/en/) — Server configuration, `mysql_install_db`, and user privilege management.
* [WP-CLI Official Handbook](https://make.wordpress.org/cli/handbook/) — Automated WordPress installation, configuration, and user creation.

### AI Usage

An AI assistant (Gemini) was used during the development of this project as a technical reference and debugging aid:

* **Troubleshooting & Verification:** Diagnosing `Makefile` tab indentation syntax issues, Debian repository `bullseye` vs. `bookworm` package availability, and container restart behavior in `init_db.sh`.
* **Security & Compliance Review:** Reviewing `docker-compose.yml`, `nginx.conf`, and entrypoint scripts to ensure compliance with 42 Inception constraints (TLSv1.2/1.3 only, port `443` isolation, `PID 1` process handling via `exec`, and Docker Secrets integration).
* **Documentation:** Structuring and formatting this `README.md` file according to the 42 project documentation guidelines.
