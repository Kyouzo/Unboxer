# Unboxer

## Overview

Windows x64 C++ project organized as a Visual Studio solution. The source tree contains model-preview, movement, cosmetic customization, local-spray, and unboxer-related modules, plus a separate injector project.

## Project behavior

The main `ChadWare2` components connect configuration and menu code to the feature modules. Model preview, movement, skin customization, and unboxer components live in separate directories. Shared game data and schema types sit beside the application modules; supporting data and offset files are tracked separately.

## Main components and dependencies

- `source/chadware2/` contains application setup, configuration, menu, rendering, and feature modules.
- `source/chadware2/features/model_preview/`, `movement/`, `skinchanger/`, and `unboxer/` contain the primary feature groups.
- `source/cs2/` contains game data structures and schema-related types.
- `source/chadware2/utils/` contains shared memory, schema, and offset support code.
- `injector/` is a separate Visual Studio project.
- `external/` contains bundled ImGui, JSON, and MinHook/kiero dependencies.
- `data/` and `offsets/` contain supporting data files; `CHANGELOG.txt` records project changes.

## Build metadata

`Unboxer.sln`, `Unboxer.vcxproj`, and `BUILD.bat` define the Windows build setup. The project targets x64 Debug/Release, uses platform toolset v143, and declares Windows SDK 10.0.26100.0. This README does not provide deployment steps.

## Compatibility and status

The repository does not declare a verified application build or compatibility range. Build-specific data and interfaces require validation against the intended version.