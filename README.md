# EFK Stack

A Dockerized **EFK** (Elasticsearch · Fluentd · Kibana) logging stack integrated with a PHP application, served via Nginx, PHP-FPM, and Supervisor, backed by MySQL.

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) & [Docker-Compose](https://docs.docker.com/compose/install/)
- [Git](https://git-scm.com/)

---

## Getting Started

### 1. Clone the repository

```bash
git clone git@github.com:IamMohaiminul/EFK-Stack.git efk-stack
cd efk-stack
```

### 2. Copy example config files

Each `*.example` file in the `docker/` folder has a corresponding config file that you need to create. Copy and adjust them as needed:

```bash
find docker -name "*example*" | while read f; do cp "$f" "${f/.example/}"; done
```

### 3. Build and start containers

```bash
cd docker && docker-compose up -d --build
```

---

## Services & Ports

| Service   | Container       | Port         |
|-----------|-----------------|--------------|
| Nginx     | `laravel_nginx` | `8000 → 80`  |
| MySQL     | `laravel_db`    | `3306 → 3306`|
| PHP-FPM   | `laravel_app`   | Internal     |
| Fluentd   | `fluentd`       | `24224`      |

The application is accessible at **http://localhost:8000**.

---

## Common Commands

```bash
# View running containers
docker-compose ps

# View logs
docker-compose logs -f

# Stop all containers
docker-compose down
```

---

## Project Structure

```
.
├── code/          # Application source
├── docker/
│   ├── fluentd/   # Fluentd config (log aggregation → Elasticsearch)
│   ├── nginx/     # Nginx virtual host config
│   ├── supervisor/# Supervisord config (manages php-fpm & nginx)
│   ├── web/       # PHP-FPM pool config
│   ├── Dockerfile
│   └── docker-compose.yml
```
