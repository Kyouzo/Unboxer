# Unboxer

## Overview

Windows x64 C++ project organized as a Visual Studio solution. The source tree contains UI, schema/offset support, model-preview, movement, customization, and unboxer-related modules, plus a separate injector project.

## Architecture

- `source/chadware2/` contains the main application modules, configuration, menu, rendering, and feature areas.
- `source/cs2/` contains game data structures and schema-related types.
- `source/chadware2/utils/` contains memory, pattern, schema, and offset support.
- `injector/` is a separate Visual Studio project.
- `external/` contains bundled ImGui, JSON, and MinHook/kiero dependencies.
- `data/` and `offsets/` contain supporting data files; `CHANGELOG.txt` records project changes.

## Build metadata

`Unboxer.sln`, `Unboxer.vcxproj`, and `BUILD.bat` define the Windows build setup. The project targets x64 Debug/Release, uses platform toolset v143, and declares Windows SDK 10.0.26100.0. This README does not provide deployment steps.

## Compatibility

The repository does not declare a verified application build or compatibility range. Build-specific data and interfaces require validation against the intended version.