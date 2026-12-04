
# unsloth-llama-docker

Drop-in replacements for the official `ghcr.io/ggml-org/llama.cpp` `llama-server` images, rebuilt automatically every 6 hours from [`ggml-org/llama.cpp`](https://github.com/ggml-org/llama.cpp) releases in two flavors:

- **Upstream (`:<variant>`):** Clean builds directly from the latest `ggml-org/llama.cpp` release tag.
- **Unsloth (`:<variant>-unsloth`):** Latest `ggml-org/llama.cpp` release with open PR pins from [`unslothai/llama.cpp`](https://github.com/unslothai/llama.cpp) (`scripts/unsloth/pr-set.json`) merged on top.

## Available Images

Every image is published with both a rolling tag and a pinned version tag:
- **Upstream pinned:** `:<variant>-<upstream_tag>` (e.g. `:server-cuda13-sm89-b12973`)
- **Unsloth pinned:** `:<variant>-unsloth-<upstream_tag>-<scripts_sha>` (e.g. `:server-cuda13-sm89-unsloth-b12973-a1b2c3d`)

| Variant | Target Hardware | Upstream | Unsloth |
| :--- | :--- | :--- | :--- |
| **CPU** | x86_64 CPU | `ghcr.io/kityr/unsloth-llama-docker:server` | `ghcr.io/kityr/unsloth-llama-docker:server-unsloth` |
| **CUDA 13 (General)** | All supported NVIDIA GPUs | `ghcr.io/kityr/unsloth-llama-docker:server-cuda13` | `ghcr.io/kityr/unsloth-llama-docker:server-cuda13-unsloth` |
| **CUDA 13 (`sm_89`)** | NVIDIA Ada Lovelace (RTX 40-series, RTX 2000/4000/6000 Ada, L4/L40) | `ghcr.io/kityr/unsloth-llama-docker:server-cuda13-sm89` | `ghcr.io/kityr/unsloth-llama-docker:server-cuda13-sm89-unsloth` |
| **ROCm** | AMD GPUs (HIP) | `ghcr.io/kityr/unsloth-llama-docker:server-rocm` | `ghcr.io/kityr/unsloth-llama-docker:server-rocm-unsloth` |
| **Vulkan** | Cross-vendor GPUs (AMD, Intel, NVIDIA) | `ghcr.io/kityr/unsloth-llama-docker:server-vulkan` | `ghcr.io/kityr/unsloth-llama-docker:server-vulkan-unsloth` |

### Quick Pull

```bash
# CPU (append -unsloth for patched build)
podman pull ghcr.io/kityr/unsloth-llama-docker:server

# CUDA 13 (all architectures)
podman pull ghcr.io/kityr/unsloth-llama-docker:server-cuda13

# CUDA 13 (Ada Lovelace / sm_89 only — smaller image)
podman pull ghcr.io/kityr/unsloth-llama-docker:server-cuda13-sm89
podman pull ghcr.io/kityr/unsloth-llama-docker:server-cuda13-sm89-unsloth

# ROCm
podman pull ghcr.io/kityr/unsloth-llama-docker:server-rocm

# Vulkan
podman pull ghcr.io/kityr/unsloth-llama-docker:server-vulkan

```

## Podman Quadlet Example

Save as `/etc/containers/systemd/llama-server.container` (rootful) or `~/.config/containers/systemd/llama-server.container` (rootless):

```ini
# llama-server.container
[Unit]
Description=llama-server via Podman Quadlet
After=network-online.target

[Container]
# Variants: :server, :server-cuda13, :server-cuda13-sm89, :server-rocm, :server-vulkan
# Append -unsloth (e.g. :server-cuda13-sm89-unsloth) to use Unsloth's PR-patched build
Image=ghcr.io/kityr/unsloth-llama-docker:server-cuda13
ContainerName=llama-server

# Expose port 8080 (use 127.0.0.1:8080:8080 to bind localhost only)
PublishPort=8080:8080

# Mount your GGUF directory into /models (use :z or :Z on SELinux systems)
Volume=/path/to/models:/models:z

# NVIDIA GPU access via CDI (requires nvidia-ctk cdi generate)
AddDevice=[nvidia.com/gpu=all](https://nvidia.com/gpu=all)
# For AMD GPUs (ROCm / Vulkan), use instead:
# AddDevice=/dev/kfd
# AddDevice=/dev/dri

# Uncomment to let podman-auto-update pull new builds automatically
# AutoUpdate=registry

# Single-model mode (--host 0.0.0.0 is required inside the container for PublishPort):
Exec=-m /models/your-model.gguf -ngl 99 -c 32768 --host 0.0.0.0 --port 8080
# Or router mode with a presets file:
# Exec=--models-preset /models/models.ini --host 0.0.0.0 --port 8080

SecurityLabelDisable=true

[Service]
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target

```

Enable and start the service (if rootless, add `--user` after `systemctl`, and omit `sudo`):

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now llama-server
journalctl -fu llama-server # watch the service logs as it pulls the image and starts up

```

```
