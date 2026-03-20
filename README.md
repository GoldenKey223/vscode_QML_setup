# visual studio code QML setup

This is a simple Qt 6 project that demonstrates how to set up a C++ and QML application using CMake.

## Building the Project

This project uses CMake presets to configure the build.

### Generator Issue

The `CMakePresets.json` file is configured to use a specific CMake generator. The default generator is `Visual Studio 18 2026`. If you encounter issues with the current generator, you can find a list of available generators by running `cmake --help`.

The original `CMakePresets.json` was configured to use the `Ninja` generator. This failed because the `ninja.exe` executable was not in the system's `PATH`. The preset has been updated to use the `Visual Studio 18 2026` generator.

### Building with the Debug Preset

To build the project for debugging, use the following commands from the root of the project:

```bash
# Configure the project using the preset
cmake --preset qt-msvc-debug

# Build the project
cmake --build --preset qt-msvc-debug
```

The debug executable will be located at `build/qt-msvc-debug/Debug/hello_world.exe`.

### Building with the Release Preset

To build the project for release, use the following commands from the root of the project:

```bash
# Configure the project using the preset
cmake --preset qt-msvc-release

# Build the project
cmake --build --preset qt-msvc-release
```

The release executable will be located at `build/qt-msvc-release/Release/hello_world.exe`.

## Installing the Project

After building the project, you can install it by running the appropriate command from the project's root directory.

### Installing the Debug Build

```bash
cmake --install build/qt-msvc-debug --config Debug
```

This will install the application and its dependencies to the `install` directory.

### Installing the Release Build

```bash
cmake --install build/qt-msvc-release --config Release
```

This will also install the application and its dependencies to the `install` directory.
