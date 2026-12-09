<div align="center">

# 🐳 i2pd-docker

**A minimal, security-hardened Docker image for i2pd — the C++ implementation of the I2P anonymous network.**

Fully static binary · distroless runtime · non-root · multi-arch · auto-rebuilt from upstream

[![Docker Image Size](https://img.shields.io/docker/image-size/whn0thacked/i2pd-docker?style=for-the-badge&logo=docker&logoColor=white&color=blue)](https://hub.docker.com/r/whn0thacked/i2pd-docker)
[![Docker Pulls](https://img.shields.io/docker/pulls/whn0thacked/i2pd-docker?style=for-the-badge&logo=docker&logoColor=white)](https://hub.docker.com/r/whn0thacked/i2pd-docker)
[![Architecture](https://img.shields.io/badge/arch-amd64%20%7C%20arm64-important?style=for-the-badge)](#)
[![Security: non-root](https://img.shields.io/badge/security-non--root-success?style=for-the-badge)](#)
[![Base Image](https://img.shields.io/badge/base-distroless%2Fstatic%3Anonroot-blue?style=for-the-badge)](https://github.com/GoogleContainerTools/distroless)
[![Upstream](https://img.shields.io/badge/upstream-i2pd%20BSD--3--Clause-008751?style=for-the-badge)](https://github.com/PurpleI2P/i2pd)

[Docker Hub](https://hub.docker.com/r/whn0thacked/i2pd-docker) · [Quick Start](#-quick-start) · [Configuration](#-configuration) · [Security](#-security-hardening) · [Build](#-build)

</div>

---

## 📑 Table of Contents

- [Important Notice](#-important-notice)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Features](#-features)
- [Quick Start](#-quick-start)
- [Configuration](#-configuration)
- [Usage](#-usage)
- [I2P Services](#-i2p-services)
- [Security Hardening](#-security-hardening)
- [Build](#-build)
- [Testing](#-testing)
- [License](#-license)
- [Useful Links](#-useful-links)

---

## ⚠️ Important Notice

I2P is an anonymous network layer. Using I2P may be restricted, monitored, or illegal depending on your jurisdiction. Operating I2P routers, servers, or tunnels carries additional legal and operational considerations.

**You are responsible for compliance with local laws** and for safe deployment (firewalling, access control, logging, monitoring).

i2pd is under **active development**. While functional and production-ready, always check the [upstream repository](https://github.com/PurpleI2P/i2pd) for the latest updates and security advisories.

---

## 🗺️ Architecture

```mermaid
flowchart TB
    subgraph CI["GitHub Actions — hourly schedule, Dockerfile push, manual dispatch"]
        Check["Read upstream HEAD<br/>PurpleI2P/i2pd @ openssl"] --> Compare{"New commit vs<br/>state.json?"}
        Compare -- yes --> Buildx["buildx multi-arch<br/>linux/amd64, linux/arm64"]
        Compare -- no --> Skip["Skip build"]
    end

    subgraph Dockerfile["Multi-stage Dockerfile"]
        Builder["Builder — dhi.io/alpine-base:3.23-dev<br/>static C++ build, UPnP, LTO"] --> Runtime["Runtime — gcr.io/distroless/static:nonroot<br/>/i2pd binary, no shell"]
    end

    Buildx --> Dockerfile
    Dockerfile --> Hub[("Docker Hub<br/>latest · YYYYMMDD · sha-HASH")]
    Buildx --> Commit["Commit state.json<br/>with upstream metadata"]

    Hub --> App["i2pd router container<br/>UID 65534 · read-only rootfs"]

    subgraph Ports["Interfaces"]
        P1["4567 tcp/udp — NTCP2 / SSU2"]
        P2["7070 — web console"]
        P3["4447 — SOCKS5"]
        P4["4444 — HTTP proxy"]
        P5["7656 SAM · 2827 BOB<br/>7654 I2CP · 7650 I2PControl"]
    end

    App --> Ports
    App --> Volume[("Named volume<br/>/home/nonroot/data")]
```

Build flow:

1. The workflow reads the latest commit on the upstream `openssl` branch via the GitHub API.
2. It compares that SHA with `.github/i2pd-docker/state.json`; unchanged commits skip the build.
3. On a change (or a forced/manual run, or a `Dockerfile` push), Buildx builds `linux/amd64` and `linux/arm64` images from the same multi-stage Dockerfile.
4. The image is pushed to Docker Hub as `latest`, a `YYYYMMDD` date tag, and a `sha-<short>` tag.
5. The workflow commits the new upstream metadata to `state.json`.

The last mirrored build is recorded in [`.github/i2pd-docker/state.json`](.github/i2pd-docker/state.json): upstream commit `af9c014e` from 2026-03-11 on the `openssl` branch.

---

## 📂 Project Structure

```text
i2pd-docker/
├── Dockerfile                              # two-stage static build → distroless runtime
├── .github/
│   ├── i2pd-docker/
│   │   └── state.json                      # last built upstream commit metadata
│   └── workflows/
│       └── i2pd-docker-build.yml           # hourly upstream check + multi-arch build/push
└── README.md
```

---

## ✨ Features

- **🔐 Secure by default:** Distroless runtime + non-root user + read-only filesystem.
- **🏗 Multi-arch:** Supports `amd64` and `arm64`.
- **📦 Static binary:** Built for `gcr.io/distroless/static:nonroot` — no libc, no dynamic linker.
- **🌐 Full-featured:** I2P router with NTCP2/SSU2, SOCKS/HTTP proxy, SAM, BOB, I2CP, I2PControl.
- **🧾 Config-driven:** Mount config files or configure via CLI flags.
- **🔄 Auto-updated:** Hourly CI check of the upstream `openssl` branch; rebuilds when the commit changes.
- **🧰 Build-time pinning:** Upstream repository, branch, and tag are configurable via build args.

---

## 🚀 Quick Start

### Docker Compose (recommended)

Create `docker-compose.yml`:

```yaml
services:
  i2pd:
    image: whn0thacked/i2pd-docker:latest
    container_name: i2pd
    restart: unless-stopped

    entrypoint: ["/i2pd"]
    command:
      - "--datadir=/home/nonroot/data"
      - "--conf=/etc/i2pd/i2pd.conf"
      - "--tunconf=/etc/i2pd/tunnels.conf"
      - "--certsdir=/etc/i2pd/certificates"

    volumes:
      - i2pd_data:/home/nonroot/data
      - ./i2pd.conf:/etc/i2pd/i2pd.conf:ro
      # - ./tunnels.conf:/etc/i2pd/tunnels.conf:ro

    ports:
      - "4567:4567/tcp"
      - "4567:4567/udp"
      - "127.0.0.1:7070:7070/tcp"
      - "127.0.0.1:4447:4447/tcp"

    read_only: true
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL

    deploy:
      resources:
        limits:
          memory: 512M
          cpus: "2.0"
        reservations:
          memory: 128M

    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

    healthcheck:
      test: ["CMD", "/i2pd", "--version"]
      interval: 60s
      timeout: 10s
      retries: 3
      start_period: 30s

volumes:
  i2pd_data:
    name: i2pd_data
```

```bash
docker compose up -d
```

Verify:

```bash
curl http://127.0.0.1:7070
# Should return i2pd web console HTML
```

> **Config note:** the image ships a default config at `/etc/i2pd/i2pd.conf` (from the upstream `i2pd-docker.conf`). The compose example mounts `./i2pd.conf` over it, so create that file first — or remove the bind mount to use the bundled config.

### Docker Run (one-liner)

```bash
docker run -d --name i2pd \
  -p 4567:4567/tcp -p 4567:4567/udp \
  -p 127.0.0.1:7070:7070 \
  -p 127.0.0.1:4447:4447 \
  -v i2pd_data:/home/nonroot/data \
  -v ./i2pd.conf:/etc/i2pd/i2pd.conf:ro \
  --read-only \
  --security-opt no-new-privileges:true --cap-drop ALL \
  --memory 512m --cpus 2.0 \
  --restart unless-stopped \
  whn0thacked/i2pd-docker:latest \
  --datadir=/home/nonroot/data \
  --conf=/etc/i2pd/i2pd.conf
```

---

## ⚙️ Configuration

### CLI Parameters

| Parameter | Description |
|---|---|
| `--datadir PATH` | Directory for persistent data (keys, NetDB, logs). |
| `--conf FILE` | Path to main configuration file (`i2pd.conf`). |
| `--tunconf FILE` | Path to tunnels configuration file (`tunnels.conf`). |
| `--certsdir PATH` | Directory for SSL/TLS certificates. |
| `--log FILE` | Log file path (use `stdout` for container logs). |
| `--daemon` | Run in background (not needed in Docker). |

### Ports

| Port | Protocol | Purpose |
|---:|---|---|
| `4567` | TCP/UDP | I2P transport (NTCP2 / SSU2) — must match `port=` in i2pd.conf |
| `7070` | TCP | Web console (admin panel) — bound to localhost by default |
| `4447` | TCP | SOCKS5 proxy — for anonymized application traffic |
| `4444` | TCP | HTTP proxy — for browser traffic (optional) |
| `7656` | TCP | SAM bridge — for I2P application integration |
| `2827` | TCP | BOB interface — alternative tunnel protocol |
| `7654` | TCP | I2CP interface — for client applications |
| `7650` | TCP | I2PControl (JSON-RPC) — remote control API |

### Volumes

| Container Path | Purpose | Backup |
|---|---|---|
| `/home/nonroot/data` | Persistent state: router keys, NetDB, address book, logs | **Critical** — losing = new router identity |
| `/etc/i2pd/i2pd.conf` | Main configuration file (mount read-only from host) | Optional |
| `/etc/i2pd/tunnels.conf` | Tunnel definitions (mount read-only from host) | Optional |
| `/etc/i2pd/certificates` | SSL/TLS certificates for HTTPS web console | Optional |

### Configuration Files

| File | Description |
|---|---|
| `i2pd.conf` | Main router configuration: ports, limits, network settings, features |
| `tunnels.conf` | Client and server tunnel definitions for I2P services |

### Container Behavior

- **ENTRYPOINT:** `/i2pd`
- **CMD (default):**

```text
--datadir=/home/nonroot/data \
--conf=/etc/i2pd/i2pd.conf \
--certsdir=/etc/i2pd/certificates
```

The container runs an I2P router with NTCP2/SSU2 transport, web console on `7070`, and SOCKS5 proxy on `4447`.

> The default CMD does not pass `--tunconf`. To use `tunnels.conf`, pass it explicitly (as the compose example does).

Override by passing your own arguments:

```bash
docker run ... whn0thacked/i2pd-docker:latest --datadir=/custom/path
docker run ... whn0thacked/i2pd-docker:latest --conf=/etc/i2pd/custom.conf
```

---

## 🧠 Usage

### Custom config file

```bash
docker run -d --name i2pd \
  -p 4567:4567/tcp -p 4567:4567/udp \
  -p 127.0.0.1:7070:7070 \
  -v ./i2pd.conf:/etc/i2pd/i2pd.conf:ro \
  -v i2pd_data:/home/nonroot/data \
  --read-only \
  --security-opt no-new-privileges:true --cap-drop ALL \
  whn0thacked/i2pd-docker:latest \
  --datadir=/home/nonroot/data \
  --conf=/etc/i2pd/i2pd.conf
```

### Enable HTTP Proxy

Uncomment in compose or add to docker run:

```yaml
ports:
  - "127.0.0.1:4444:4444/tcp"
```

```ini
# In i2pd.conf
[http]
enabled=true
port=4444
```

### Enable SAM Bridge (for I2P applications)

```yaml
ports:
  - "127.0.0.1:7656:7656/tcp"
```

```ini
# In i2pd.conf
[sam]
enabled=true
port=7656
```

### Use with applications

```bash
# curl through SOCKS5
curl --socks5-hostname 127.0.0.1:4447 http://example.i2p

# Environment variable (works with many apps)
ALL_PROXY=socks5h://127.0.0.1:4447 curl http://example.i2p

# proxychains
echo "socks5 127.0.0.1 4447" >> /etc/proxychains.conf
proxychains curl http://example.i2p

# Firefox: Settings → Network → Manual Proxy → SOCKS Host: 127.0.0.1:4447
# ✅ Check "Proxy DNS when using SOCKS v5"
```

---

## 🌐 I2P Services

### Running an I2P server (e.g., website)

Edit `tunnels.conf` to add a server tunnel:

```ini
[example-website]
type=webserver
host=127.0.0.1
port=80
inbound.quantity=3
outbound.quantity=3
inbound.length=3
outbound.length=3
accessList=your-base64-destination
```

Restart container:

```bash
docker compose restart i2pd
```

Find your destination in web console (`http://127.0.0.1:7070/?page=i2ptunnels`).

### Key management

Router keys are stored in `/home/nonroot/data/`:

| File | Purpose |
|---|---|
| `router.info` | Router identity (public) |
| `router.key` | Router private key (**critical**) |
| `netDB/` | Network database cache |
| `addressbook/` | Subscription addresses |

**Backup `router.key`** — losing it means losing your router identity.

---

## 🛡️ Security Hardening

This image applies the following hardening measures:

| Measure | Description |
|---|---|
| **Distroless base** | No shell, no package manager, no utilities — minimal attack surface |
| **Non-root** | Runs as UID 65534 (`nonroot`) |
| **Read-only FS** | Root filesystem is read-only; data via named volume |
| **No capabilities** | All Linux capabilities dropped (`cap_drop: ALL`) |
| **No privilege escalation** | `no-new-privileges` prevents setuid/setgid abuse |
| **Resource limits** | CPU and memory limits prevent DoS |
| **Log rotation** | Prevents disk exhaustion |
| **Localhost binding** | Sensitive ports bound to `127.0.0.1` by default in examples |

---

## 🛠 Build

This Dockerfile supports pinning upstream i2pd source:

| Build arg | Default | Description |
|---|---|---|
| `BUILD_IMAGE` | `dhi.io/alpine-base:3.23-dev` | Builder stage base image |
| `RUNTIME_IMAGE` | `gcr.io/distroless/static:nonroot` | Runtime stage base image |
| `REPO_URL` | `https://github.com/PurpleI2P/i2pd.git` | Upstream i2pd repository |
| `GIT_BRANCH` | `openssl` | Upstream branch cloned by default |
| `GIT_TAG` | empty | Optional upstream tag checked out after cloning |

### Multi-arch build

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t whn0thacked/i2pd-docker:latest \
  --push .
```

### Build a specific upstream tag

```bash
docker buildx build \
  --build-arg GIT_TAG=<upstream-tag> \
  -t whn0thacked/i2pd-docker:dev \
  --push .
```

### Local test build

```bash
docker buildx build --load -t i2pd:test .
docker run --rm i2pd:test --version
```

> **Note:** First build takes **10–30 minutes** due to C++ compilation. Subsequent builds are faster thanks to BuildKit cache.

---

## 🧪 Testing

The repository ships no test suite of its own; the image is validated at build and run time:

```bash
# Build locally
docker buildx build --load -t i2pd:test .

# Binary smoke test (distroless has no shell; exec-form healthcheck avoids it)
docker run --rm i2pd:test --version

# Compose healthcheck from the Quick Start example
docker inspect --format '{{json .State.Health.Status}}' i2pd
```

The CI workflow builds both architectures and pushes only after the Dockerfile compiles; the image's own labels and the `state.json` commit record carry the upstream revision.

---

## 📄 License

This Dockerfile, CI pipeline, and associated documentation are licensed under the [GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.html).

i2pd itself is licensed under **BSD 3-Clause** by the [I2P Project](https://geti2p.net/).

---

## 🔗 Useful Links

- **i2pd upstream:** https://github.com/PurpleI2P/i2pd
- **i2pd documentation:** https://i2pd.readthedocs.io/
- **i2pd configuration:** https://i2pd.readthedocs.io/en/latest/user-guide/configuration.html
- **I2P Project:** https://geti2p.net/
- **Distroless images:** https://github.com/GoogleContainerTools/distroless
- **Docker Hub:** https://hub.docker.com/r/whn0thacked/i2pd-docker
