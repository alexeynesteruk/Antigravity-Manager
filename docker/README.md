# 🐋 Antigravity Manager Native Docker Deployment Guide

## Credentials and local builds

The prebuilt `lbjlaq/antigravity-manager` images come from upstream. Use a separate data directory for a new installation. Keep the original volume when upgrading an existing installation.

**This fork needs a native credential store, including in headless mode.** Linux requires `secret-tool`, a reachable user D-Bus session and an unlocked Secret Service collection. The stock Dockerfiles do not provision them. Use a host with these prerequisites or provision a dedicated service and persistent keyring before running a local image. Back up the data and protect the keyring before migrating. Startup loads protected credentials before applying environment overrides.

Export a strong `API_KEY` and a separate `WEB_PASSWORD` before using the commands below. For Compose, you can instead fill in a private `docker/.env` using [the example](.env.example). Restrict access to the file. Compose requires a nonempty API key and forwards both variables. Existing deployments that relied on the old example keys must rotate them and update their clients. Use `docker compose config -q` to check the configuration without printing secrets.

## 🆕 New Deployment Option (Reuse a Locally Built Frontend)
Suited to scenarios where "the frontend rarely changes, the backend changes often". The idea is to build `dist/` locally first; Docker then only compiles the backend and copies `dist/` directly, greatly shortening build time and reducing frontend build risk.

**Steps**
1. Generate the frontend assets locally with Node.js 24, matching CI and the image builder.
```bash
npm ci --legacy-peer-deps
npm run build
```
2. Build and start with this option (backend-only + reuse `dist/`):
```bash
docker compose -f docker/docker-compose.yml -f docker/docker-compose.localdist.yml build
docker compose -f docker/docker-compose.yml -f docker/docker-compose.localdist.yml up -d
```
Or combine into a single command:
```bash
docker compose -f docker/docker-compose.yml -f docker/docker-compose.localdist.yml up -d --build
```

Watch the logs live after starting:
```bash
docker compose -f docker/docker-compose.yml -f docker/docker-compose.localdist.yml logs -f --tail=200
```

**How to update**
- Backend changed: rerun `build` + `up -d` above
- Frontend changed: run `npm run build` locally again first, then rerun `build` + `up -d`

**Git deployment reminder**
- Git ignores `dist/`. Build it on the Docker host or transfer the generated directory to the repository root on that host before using the localdist override.

## 🚀 Quick Start

### 1. Pull an upstream image
You can pull the pre-built image directly from Docker Hub and start it without fetching the source code:

> [!IMPORTANT]
> **Security warning**: starting from v4.0.3, the Docker build supports **separating the admin password from the API Key**:
> *   **API Key**: set via `-e API_KEY=xxx`, used to authenticate all AI protocol API calls.
> *   **Web admin password**: set via `-e WEB_PASSWORD=xxx`, used only for Web UI login.
> *   **Default behavior**: if `WEB_PASSWORD` is not set, the system automatically falls back to using `API_KEY` as the login password. If neither is set, a random key is generated.
> *   **Lost password** — Rotate the secret in the deployment environment, then recreate the container with its original volume. This fork logs only credential status.

```bash
# Pass the exported values without putting them in shell history
docker run -d \
  --name antigravity-manager \
  --init \
  -p 127.0.0.1:8045:8045 \
  -e API_KEY \
  -e WEB_PASSWORD \
  -e ABV_MAX_BODY_SIZE=104857600 \
  -v ~/.antigravity_tools-upstream:/root/.antigravity_tools \
  lbjlaq/antigravity-manager:latest
```

> [!TIP]
> The image ENTRYPOINT already includes `tini`. `docker run --init` and compose `init: true` are extra insurance. Keeping both is safe.
>
> **🧪 Try the Beta / Preview Images**:
> To use the latest Beta pre-release features, pull the matching Beta version tag (pre-release builds are published independently and never overwrite the `latest` stable tag):
> ```bash
> # Pull a specific Beta pre-release
> docker pull lbjlaq/antigravity-manager:v4.8.2-beta.0
>
> # Run the Beta container (keep --init)
> docker run -d --name antigravity-manager-beta \
>   --init \
>   -p 127.0.0.1:8045:8045 \
>   -e API_KEY \
>   -e WEB_PASSWORD \
>   -e ABV_MAX_BODY_SIZE=104857600 \
>   -v ~/.antigravity_tools-upstream:/root/.antigravity_tools \
>   lbjlaq/antigravity-manager:v4.8.2-beta.0
> ```
> For the complete list of version tags see [Docker Hub Tags](https://hub.docker.com/r/lbjlaq/antigravity-manager/tags). To run the latest un-tagged `beta` branch source, build locally: `docker build -t lbjlaq/antigravity-manager:beta -f docker/Dockerfile .`.

#### 🔐 Authentication Logic (Security Scenarios)
*   **Scenario A: only `API_KEY` is set**
    - **Web login**: use `API_KEY` to log into the admin panel.
    - **API calls**: use `API_KEY` to authenticate AI requests.
*   **Scenario B: both `API_KEY` and `WEB_PASSWORD` are set (recommended)**
    - **Web login**: `WEB_PASSWORD` **must** be used. Entering the API Key will now be rejected, keeping admin access and API access isolated.
    - **API calls**: continue using `API_KEY`. You can safely distribute the API Key to team members while keeping the password for admin use only.

#### Credential precedence in this fork

At startup, `ABV_API_KEY` and `ABV_WEB_PASSWORD` take precedence over the corresponding unprefixed variables. A nonblank override replaces the saved value and the server attempts to persist it in the native store. Removing the variable later does not undo a successful save. When no separate admin password is configured, the API key also permits Web UI access.

### 2. Using Docker Compose
The base file uses host networking and defaults to loopback. The fork override publishes the host port on all interfaces. Limit access with your host firewall. Run these commands in the `docker` directory.

```bash
docker compose config -q
docker compose up -d
```

### 3. Building the Image Manually (Developers)
If you need to modify the code or customize the build, run this in the project root:

**Windows PowerShell (recommended)**
```powershell
# One-click build of a customized image (tags: antigravity-manager:local + version-fix)
.\docker\build.ps1

# Use a China mainland mirror to speed up the build
.\docker\build.ps1 -UseMirror

# Build and push to your own registry
.\docker\build.ps1 -UseMirror -Push -Registry "yourname/antigravity-manager"
```

**Manual docker build**
```bash
# Build with the default "latest" tag
docker build -t antigravity-manager:latest -f docker/Dockerfile .

# Customized (fork) compose startup; on Windows, port mapping works without host networking
docker compose -f docker/docker-compose.yml -f docker/docker-compose.fork.yml up -d --build
```

#### 💡 Build Arguments
This image supports automatic mirror source switching, to speed up builds in mainland China:
*   `USE_MIRROR`:
    *   `auto` (default): automatically detects the network environment; if Google is unreachable, switches to a mainland China mirror (Alibaba Cloud / NPM Mirror).
    *   `true`: force using the mainland China mirror source.
    *   `false`: force using the official default source.

Example:
```bash
# Force using the mainland China mirror to speed up the build
docker build --build-arg USE_MIRROR=true -t antigravity-manager:latest -f docker/Dockerfile .
```

## ⚙️ Environment Variable Configuration

| Variable Name | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `8045` | Host port for the fork bridge override. The container port stays at 8045 |
| `ABV_API_KEY` | - | **[Important]** the proxy API key. The key clients (e.g. Claude Code) must provide when accessing |
| `ABV_WEB_PASSWORD` | - | **[Security]** the Web admin panel login password. Falls back to the API Key if not set |
| `ABV_MAX_BODY_SIZE` | `104857600` | **[Performance]** maximum request body size limit (bytes). Default 100MB, used to resolve 413 errors on large image uploads |
| `RUST_LOG` | `info` | Logging filter. Compose also accepts `LOG_LEVEL` as a fallback |
| `ABV_DIST_PATH` | `/app/dist` | path where frontend static assets are served from (already built into the Dockerfile) |
| `ABV_PUBLIC_URL` | - | public URL used for remote OAuth callbacks (optional) |

## 📂 Data Persistence
Make sure to mount a host directory to `/root/.antigravity_tools` inside the container, otherwise accounts and configuration will be lost when the container restarts.

## 🌐 Access URLs
*   **Admin UI**: [http://localhost:8045](http://localhost:8045)
*   **API Base**: [http://localhost:8045/v1](http://localhost:8045/v1)

## 📦 Docker Hub Distribution (Recommended)
To push to your own repository:
```bash
# Tag the version and push
docker tag antigravity-manager:latest lbjlaq/antigravity-manager:latest
docker tag antigravity-manager:latest lbjlaq/antigravity-manager:4.3.0
docker push lbjlaq/antigravity-manager:latest
docker push lbjlaq/antigravity-manager:4.3.0
```
