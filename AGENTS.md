# AGENTS.md

## Cursor Cloud specific instructions

This repository ("DistractionFree.Selectors") is currently empty — it contains only a `README.md`.
The PascalCase.Namespace naming convention suggests a planned .NET/C# library, but no source code,
project files, or dependencies exist yet.

- **No build system, package manager, or dependencies** are configured.
- **No services** need to run.
- **No lint, test, or build commands** are available.
- The .NET SDK is **not pre-installed** in the Cloud Agent VM. If .NET code is added in the future,
  install the SDK (e.g. via `dotnet-install.sh`) and update this file with build/test instructions.

When source code is added, update this file with:
1. How to install dependencies (e.g. `dotnet restore`).
2. How to build (`dotnet build`).
3. How to run tests (`dotnet test`).
4. How to run the application, if applicable.
