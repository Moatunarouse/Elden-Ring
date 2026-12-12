# Elden Ring

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-9333ea?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-16a34a?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-e11d48?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0369a1?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0891b2?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

Elden Ring is a full‑featured, open‑source framework designed to streamline the development of console‑grade action‑RPGs on modern PC hardware. The repository contains a modular engine written in C++20, a robust set of tools for asset management, a highly‑customizable rendering pipeline, and a suite of demos that illustrate the core capabilities of the system. Whether you’re an independent studio looking to prototype a new world or an academic group researching game‑AI, Elden Ring offers a clean, documented, and production‑ready foundation to build upon.

---

## Overview

The Elden Ring engine is built around three core principles:

1. **Modularity** – Each subsystem (graphics, audio, physics, AI, UI, networking) is encapsulated in a separate library. This allows developers to drop in or replace components without touching unrelated code.
2. **Performance** – The rendering pipeline is built on Vulkan and DirectX12, with optional OpenGL fallback. Multi‑threaded job systems and GPU‑side compute shaders are used for real‑time lighting, dynamic shadows, and particle effects.
3. **Extensibility** – A data‑driven approach is used throughout. Entities, components, and systems are defined by JSON/GLTF files and hot‑reloaded at runtime, enabling rapid iteration on gameplay mechanics without recompilation.

The repository contains:

- **Core Engine** – The heart of the system, handling window creation, input, timing, and basic ECS (Entity‑Component‑System) architecture.
- **Rendering Module** – A Vulkan‑first rendering engine with support for deferred shading, SSAO, volumetric fog, and HDR tone‑mapping. A DirectX12 wrapper is available for Windows‑only builds.
- **Physics Module** – A wrapper around PhysX/Box2D that exposes collision shapes, rigid bodies, and a simple constraint system.
- **Audio Module** – Integration with FMOD Studio for spatial audio, with an API that allows runtime patching of audio events.
- **AI Module** – A behavior tree framework and a navigation mesh generator for pathfinding.
- **UI Module** – A declarative UI system based on ImGui and an optional theming engine for in‑game menus.
- **Networking Module** – A lightweight, lock‑step simulation framework suitable for multiplayer co‑op or competitive modes.
- **Tools** – An asset pipeline, level editor, and runtime debugger that can be bundled into the final build.
- **Examples** – A series of small projects that demonstrate character movement, combat, boss fights, and environmental interactions.

---

## Key Features

- **Vulkan‑First Rendering** – Full control over the graphics pipeline, including programmable shaders, multi‑sample anti‑aliasing, and GPU‑side culling.
- **DirectX12 Compatibility** – Windows users can build the engine with DirectX12 to take advantage of its advanced resource binding model.
- **OpenGL Fallback** – For quick prototyping or older hardware, an OpenGL 4.6 backend is provided.
- **Entity‑Component‑System (ECS)** – A lightweight ECS that supports up to millions of entities with minimal overhead.
- **Data‑Driven Gameplay** – Game logic, animations, and assets are defined in external files that can be edited with any text editor or JSON‑aware tool.
- **Hot Reloading** – Changes to shaders, scripts, or asset files are reflected in the running game without restarting.
- **Cross‑Platform** – Builds on Windows, Linux, and macOS (via MoltenVK for Vulkan on macOS).
- **Modular Audio** – FMOD Studio integration allows complex soundscapes, 3D positional audio, and real‑time audio effects.
- **AI Framework** – Behavior trees, state machines, and navigation meshes give designers powerful tools for NPC behavior.
- **Networking** – A deterministic lock‑step simulation engine that keeps clients in sync for fast‑paced action games.
- **Tool Suite** – Level editor, asset importer, and real‑time profiler are bundled to accelerate production.
- **Documentation** – Comprehensive API docs, tutorials, and design documents are included to reduce onboarding time.

---

## Configuration

The engine uses CMake for cross‑platform builds. The following steps outline a typical configuration on a Linux or Windows machine.

### Prerequisites

| Component | Description | Version |
|-----------|-------------|---------|
| CMake | Build system generator | ≥ 3.22 |
| Git | Source control | ≥ 2.30 |
| Vulkan SDK | Header files and validation layers | ≥ 1.3 |
| DirectX SDK (Windows) | For DirectX12 backend | – |
| FMOD Studio API | Audio integration | – |
| PhysX SDK | Physics engine | – |
| ImGui | UI library | – |
| OpenGL (optional) | Fallback renderer | – |

> **Tip**: On macOS, install **MoltenVK** via Homebrew (`brew install molten-vk`) to enable Vulkan support.

### Clone the Repository

```bash
git clone --recursive https://github.com/yourorg/Elden-Ring.git
cd Elden-Ring
```

The `--recursive` flag ensures that submodules (third‑party libraries) are pulled.

### Build Options

The engine exposes several CMake options. Use `ccmake` or `cmake-gui` to view and adjust them:

| Option | Purpose | Default |
|--------|---------|---------|
| `EldenRing_BUILD_EDITOR` | Build the level editor and tools | ON |
| `EldenRing_BUILD_EXAMPLES` | Compile demo projects | ON |
| `EldenRing_USE_VULKAN` | Enable Vulkan backend | ON |
| `EldenRing_USE_DIRECTX12` | Enable DirectX12 backend | OFF |
| `EldenRing_ENABLE_DEBUG` | Build with debug symbols and validation layers | ON |
| `EldenRing_FMOD_PATH` | Path to FMOD Studio API | Auto-detect |
| `EldenRing_PHYSX_PATH` | Path to PhysX SDK | Auto-detect |

### Example Configuration

```bash
mkdir build && cd build
cmake .. \
 -DEldenRing_BUILD_EDITOR=ON \
 -DEldenRing_BUILD_EXAMPLES=ON \
 -DEldenRing_USE_VULKAN=ON \
 -DEldenRing_USE_DIRECTX12=OFF \
 -DEldenRing_ENABLE_DEBUG=ON \
 -DEldenRing_FMOD_PATH=/opt/fmodstudio \
 -DEldenRing_PHYSX_PATH=/opt/physx
cmake --build . --config Release
```

The resulting binaries will be placed in `build/bin`. The editor executable is `EldenRingEditor`, while the demo projects are located under `build/examples`.

---

## Usage

### Running the Demo Projects

Each demo is a self‑contained executable that showcases a specific aspect of the engine.

| Demo | Description |
|------|-------------|
| `HeroDemo` | Demonstrates character movement, combat, and animation blending. |
| `BossFightDemo` | Shows complex AI, multi‑phase boss logic, and particle effects. |
| `EnvironmentDemo` | Highlights dynamic lighting, volumetric fog, and weather systems. |
| `MultiplayerDemo` | Illustrates lock‑step networking and client prediction. |

To run a demo:

```bash
cd build/bin
./HeroDemo
```

The window will open with a default scene. Use **WASD** to move, **Space** to jump, and **Left Mouse Button** to attack. The demo includes an in‑game console (`~`) that accepts commands such as `godmode on`, `spawn enemy`, and `toggle debug`.

### Custom Project Structure

A typical project layout is:

```
MyGame/
├─ assets/
│ ├─ models/
│ ├─ textures/
│ ├─ audio/
│ └─ scenes/
├─ src/
│ ├─ main.cpp
│ └─ systems/
├─ CMakeLists.txt
└─ project.json
```

- **assets/** – All runtime data. The engine loads assets from this directory automatically.
- **src/** – C++ source files. The ECS systems, game logic, and custom components reside here.
- **project.json** – Metadata describing the project (name, version, entry point, etc.). The editor reads this file to load the project.
- **CMakeLists.txt** – Build script. It includes the engine submodule and compiles the project.

### Building a Custom Game

1. **Create the project folder** and copy the `CMakeLists.txt` template from the repository.
2. **Add your own source files** under `src/` and declare them in `CMakeLists.txt`.
3. **Add assets** to the `assets/` folder.
4. **Configure and build** using the steps in the Configuration section.

The resulting executable will automatically load the assets and run the game loop.

### Using the Editor

The **EldenRingEditor** is a powerful level design tool. Launch it:

```bash
./EldenRingEditor
```

Key features:

- **Scene Hierarchy** – Drag‑and‑drop entities, set transforms, and inspect component values.
- **Asset Browser** – Browse the `assets/` directory, preview textures, models, and audio.
- **Real‑time Preview** – The viewport updates instantly as you edit.
- **Blueprint System** – Create visual scripts for AI and gameplay events.
- **Profiler** – Monitor CPU/GPU usage, frame times, and memory allocation.

Press **F5** to launch the current scene in a separate window. The editor supports hot‑reloading; any change to scripts or assets will be reflected immediately.

---
