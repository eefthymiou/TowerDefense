# Tower Defense

A university course project for Graphics and Virtual Reality, implemented in
C++17 with OpenGL. The game renders a 3D battlefield with towers, aircraft,
animated robots, lighting, shadows, and particle effects.

![image](assets/image0.png)

## Requirements

- CMake 3.10 or newer
- A C++17 compiler
- A graphics driver that supports OpenGL 3.3
- TBB development files on macOS and Linux (required by the CMake project)

The repository vendors GLFW, GLEW, GLM, Assimp, Dear ImGui, SOIL, and tinyxml2
under `external/`; CMake builds the compiled dependencies from there.

On macOS with Homebrew, install the main system dependencies with:

```sh
brew install cmake tbb
```

On Linux, install CMake, a C++ compiler, TBB and OpenGL development packages,
plus the X11 development packages required by GLFW.

## Build

Run these commands from the repository root:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel
```

The executable is placed in `source_code/` as `source_code` (macOS/Linux) or
`source_code.exe` (Windows).

## Run

The game loads shaders, models, and textures using paths relative to the
`source_code/` directory. Run it with that directory as the working directory:

**macOS / Linux**

```sh
cd source_code
./source_code
```

**Windows PowerShell**

```powershell
Set-Location source_code
.\source_code.exe
```

The window opens at 1024×768 and can be resized. The viewport and camera aspect
ratio adjust to the current framebuffer size.

## Controls

| Input | Action |
| --- | --- |
| Mouse | Look around |
| W / A / S / D | Move the camera |
| E / Q | Move the camera vertically |
| Up / Down arrows | Zoom in / out |
| P | Pause / resume |
| Z | Toggle shadows |
| Escape | Exit |

## Project layout

- `source_code/` — application entry point and game loop
- `common/` — camera, models, animation, lighting, and gameplay code
- `shaders/` — GLSL shaders
- `OBJ_files/`, `Textures/` — game models and textures
- `external/` — bundled third-party libraries
