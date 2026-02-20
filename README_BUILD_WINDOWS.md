# Quick Windows build instructions

Prerequisites (install on your machine):

- Visual Studio 2022 (Desktop development with C++)
- CMake (>= 3.15)

Basic steps to configure & build locally:

```powershell
cd path\to\GD-2.206-Decompiled-main
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release -- /m
```

Notes:
- The repository is a decompiled codebase and may reference external libraries (FMOD, cocos2d libs, etc.). The bundled `cocos-headers` submodule provides headers but not all libraries; CI will attempt to build and logs will show missing link deps.
- If CI fails due to missing libraries, we can add vcpkg or fetch prebuilt libs in the workflow.
