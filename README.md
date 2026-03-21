# VS Code QML Setup

This is a simple Qt 6 project that demonstrates how to set up a C++ and QML application using CMake and Visual Studio Code.

## Prerequisites

Before building the project, ensure that you have installed Qt 6 and set the `QTDIR` environment variable to your Qt installation path.

Your QTDIR should be something like `C:\Qt\6.10.2\msvc2022_64` since we are using msvc.

## Building the Project

This project uses CMake Presets for a simplified build experience. Generator is set to "Visual Studio 18 2026"

### Preset

```bash
cmake --preset msvc
```

### Build

To build the project, use one of the corresponding build presets:

-   **MSVC (Debug):** `cmake --build build --config debug`
-   **MSVC (Release):** `cmake --build build --config release`

### Install

After building, you can install the project. The installation directory is configured in the presets.

-   **MSVC (Debug):** `cmake --install build --config debug`
-   **MSVC (Release):** `cmake --install build --config release`

## Running the Application

```bash
./install/bin/hello_world.exe
```