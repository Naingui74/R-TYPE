# R-Type

[![CI - GitLeaks](https://github.com/Naingui74/R-TYPE/actions/workflows/gitleaks.yml/badge.svg)](https://github.com/Naingui74/R-TYPE/actions/workflows/gitleaks.yml)
[![CI - R-Type](https://github.com/Naingui74/R-TYPE/actions/workflows/ci.yml/badge.svg)](https://github.com/Naingui74/R-TYPE/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![C++23](https://img.shields.io/badge/C++-23-blue.svg)](https://en.cppreference.com/w/cpp/23)

This project reimagines **R-Type** using a **modular game engine** entirely written in **C++23**.  
It features:
- A **multithreaded server**
- A **graphical client**
- A **plugin-based engine** (audio, rendering, networking)
- A custom **Entity–Component–System (ECS)**

Each subsystem (client, server, and engine) is completely decoupled and communicates via well-defined interfaces.

## Supported Platforms
| Platform | Compiler | Status |
|----------|----------|--------|
| Linux    | g++      | ✅      |
| macOS    | g++      | ✅      |
| Windows  | MSVC     | ✅      |

## Project Structure
```mermaid
flowchart LR
    subgraph App
        subgraph client [Client]
            A[Client]
            A -->|.a/.lib| B[Engine]
            B -->|.a/.lib| C[ECS]
            A -->|.so/.dll| D[IGameClient]
            B -->|.so/.dll| E[IAudio]
            B -->|.so/.dll| F[INetworkClient]
            B -->|.so/.dll| G[IRenderer]
        end
    
        subgraph server [Server]
            H[Server]
            H -->|.so/.dll| I[IGameServer]
            H -->|.so/.dll| J[INetworkServer]
        end
    
        A <==>|TCP/UDP| H
    end
```

## Prerequisites
Make sure you have the following dependencies installed on your system:
- [CMake 4.0.0](https://cmake.org/)
- [C++23](https://en.cppreference.com/w/cpp/23)

## Build and Run
> [!IMPORTANT]
> When cloning the project, you should also initialize the submodules:
> ```bash
> git clone --recurse-submodules git@github.com:Naingui74/R-TYPE.git
> ```
> If you already cloned the project, you can initialize the submodules with:
> ```bash
> git submodule update --init --recursive
> ```

### Unix (Linux, macOS)
```bash
./scripts/unix/build.sh release
## Or
cmake -S . -B cmake-build-release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=g++ -DCMAKE_C_COMPILER=gcc
cmake --build cmake-build-release -- -j4
## Then
./cmake-build-release/bin/r-type_client ## client
./cmake-build-release/bin/r-type_server ## server
```

### Windows
```powershell
cmake -S . -B cmake-build-release -G "Visual Studio 17 2022" -A x64 -DCMAKE_BUILD_TYPE=Release
cmake --build cmake-build-release --config Release
## Then
cmake-build-release\bin\r-type_client.exe ## client
cmake-build-release\bin\r-type_server.exe ## server
```

## Documentation
API documentation is generated using Doxygen. You can find the documentation as PDF [here](documentation/R-Type.pdf).

More specific documentation for each part of the project can be found in their respective directories:
  - [Client documentation](client/README.md)
  - [Server documentation](server/README.md)
  - [Network protocol specification](documentation/network_protocol_specification.md)
  - [Plugins documentation](plugins/README.md)
  - [Modules documentation](modules/README.md)
  - [Comparative study](documentation/comparative_study.md)

## External Libraries
All dependencies are included as submodules in the [third-party](third-party) directory.

## Contributing
➡️ Want to contribute? See [CONTRIBUTING.md](CONTRIBUTING.md).

We welcome contributions! Please read our [Code of Conduct](CODE_OF_CONDUCT.md) first.

## Security
If you discover a security vulnerability, please refer to our [Security Policy](SECURITY.md).

## Changelog
See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE.md) file for details.

## Authors
- Masina Elliot
- Piquet Moana
- Comet Arthur
- Groux Aaron