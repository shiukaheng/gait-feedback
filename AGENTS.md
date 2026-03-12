# AGENTS.md

This document provides an overview of the repository structure for AI agents working on this codebase.

## Project Overview

This is an **ESP32/Zephyr RTOS development environment** for the **gait-feedback** project. The repo is a fork of [ShawnHymel/vscode-env-zephyr](https://github.com/ShawnHymel/vscode-env-zephyr), providing a Docker-based Zephyr development environment.

**Upstream:** `https://github.com/ShawnHymel/vscode-env-zephyr.git`

## Architecture

```
├── Dockerfile.espressif    # Docker image for ESP32 toolchain (Zephyr SDK 0.16.8)
├── serial-server.py        # Serial communication helper
├── workspace/              # Mounted into Docker container
│   ├── apps/               # Application source code
│   │   ├── blink/          # Example: LED blink with custom library
│   │   └── cmake_test/     # Example: CMake project structure
│   └── modules/            # Custom Zephyr modules (empty)
└── scripts/
    ├── espressif/west.yml  # West manifest for ESP32 modules
    └── zephyr.code-workspace
```

## Key Directories

| Path | Purpose |
|------|---------|
| `workspace/apps/` | Your application code goes here |
| `workspace/modules/` | Custom Zephyr modules |
| `Dockerfile.espressif` | Docker image definition with Zephyr SDK |

## Example Application: `blink/`

A minimal Zephyr app demonstrating:
- GPIO LED control via devicetree
- Custom library integration (`lib/say_hello`)
- Zephyr kernel APIs (`k_msleep`)

**Build command (inside Docker container):**
```sh
cd apps/blink
west build -p always -b esp32s3_devkitc/esp32s3/procpu
```

**Flash command (on host):**
```sh
python -m esptool --port "<PORT>" --chip auto --baud 921600 \
  write_flash 0x0 workspace/apps/blink/build/zephyr/zephyr.bin
```

## Zephyr Project Conventions

- **CMakeLists.txt**: Each app has one; uses `find_package(Zephyr)` and `target_sources(app PRIVATE ...)`
- **prj.conf**: Kconfig options for the project (e.g., `CONFIG_GPIO=y`)
- **Board overlays**: `.overlay` files for board-specific devicetree modifications

## Docker Workflow

1. Build image: `docker build -t env-zephyr-espressif -f Dockerfile.espressif .`
2. Run container: `docker run --rm -it -p 8800:8800 -v "$(pwd)/workspace:/workspace" env-zephyr-espressif`
3. Open browser: `http://localhost:8800` for VS Code

## Notes for Agents

- All source code lives under `workspace/apps/`
- The Docker container has Zephyr pre-installed at `/opt/toolchains/zephyr`
- Flashing is done from the **host**, not inside Docker
- Follow Zephyr coding conventions when adding new code
- Each new app needs: `CMakeLists.txt`, `prj.conf`, `src/main.c`
