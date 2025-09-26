# A Modular C++ Architecture for Network Traffic Sizing and Analysis

## Abstract

This paper presents the architecture of `native-sizing`, a C++ application designed for network traffic analysis and resource sizing. The system employs a modular, framework-inspired design that diverges from traditional monolithic C++ structures. By enforcing a clear separation of concerns (SoC), the architecture enhances maintainability, scalability, and cross-platform portability. Key architectural layers include the Application, Controller, and Model layers, supported by externalized configuration management and automated scripting utilities. This document provides a detailed exposition of the system architecture, its operational workflow, and the build environment.

## I. Introduction

The escalating complexity of network systems requires sophisticated tools for performance analysis and resource estimation. The `native-sizing` project fulfills this requirement by providing a high-performance C++ solution for deriving critical sizing metrics from Packet Capture (PCAP) files. The cornerstone of `native-sizing` is its architectural philosophy, which prioritizes modularity and extensibility, drawing parallels to modern software frameworks. This paper elucidates the system's layered architecture, defines the responsibilities of its constituent modules, and details the operational workflow.

## II. System Architecture

The `native-sizing` system is decomposed into several distinct layers, each with precisely defined responsibilities to foster a decoupled and maintainable codebase.

### A. Application Layer (`Apps/`)
This layer constitutes the primary execution entry point. The `Apps/Sizing/SizingMain.cpp` file contains the `main()` function, which is responsible for application initialization, command-line argument processing, and orchestrating the invocation of the Controller Layer.

### B. Controller Layer (`Sources/SizingControllers/`, `Headers/SizingControllers/`)
Functioning as the central orchestration unit, the Controller Layer manages the application's data flow and execution logic. This layer is embodied by classes such as `SizingMainCaller`, which receives directives from the Application Layer and delegates tasks to the Model Layer for data processing. The provision of platform-specific implementations, namely `LinuxSizingMainCaller` and `WindowsSizingMainCaller`, ensures cross-platform compatibility.

### C. Model Layer (`Models/`)
The Model Layer is responsible for data abstraction, processing, and encapsulation. It is composed of specialized modules:
- **`Models/PCAP/`**: Implements the logic for parsing and interpreting PCAP file formats.
- **`Models/FileParsers/`**: Provides generalized utilities for file parsing.
- **`Models/Commons/`**: Contains common data structures, utility functions, and interfaces shared across the model components.
This design ensures that data manipulation logic remains independent of the application's control flow.

### D. Configuration Management (`Settings/`)
System parameters are externalized and managed within the `Settings/` directory. This includes `.ini` files for application-specific parameters (e.g., `SizingMain.ini`) and `.json` files for global configurations (e.g., `globalDependencies.json`). This approach permits the dynamic adjustment of application behavior without recompilation.

### E. Scripting Utilities (`Shells/`)
A suite of shell scripts provides auxiliary automation capabilities, including configuration parsing (`iniParser.sh`), version management (`makeVersion.sh`), and dependency installation (`installVendor.sh`). These scripts streamline the development and deployment workflows.

## III. Operational Workflow

The standard operational sequence for a network sizing task is as follows:

1.  **Initiation**: The application is launched via its compiled executable or a `make` command.
2.  **Configuration Loading**: The `SizingMain.cpp` module loads operational parameters from configuration files, specifying the target PCAP file and other analysis settings.
3.  **Controller Instantiation**: The `main()` function instantiates the appropriate platform-specific `SizingMainCaller` object (`LinuxSizingMainCaller` or `WindowsSizingMainCaller`).
4.  **Data Acquisition**: The `SizingMainCaller` invokes the PCAP parser from the Model Layer, supplying the input file path.
5.  **Packet Processing**: The parser processes the network packets, extracting relevant data and transforming it into a structured format.
6.  **Sizing Analysis**: The `SizingMainCaller` applies sizing algorithms to the structured data to compute metrics such as peak bandwidth, average utilization, and connection counts.
7.  **Result Output**: The analysis results are formatted and persisted to files in the `Outputs/` directory.

## IV. Build and Environment

### A. Build System
The project utilizes CMake for modular compilation, with `CMakeLists.txt` files distributed throughout the module directories. A root `Makefile` provides a high-level interface for common build operations.

### B. System Requirements
The project is supported on the following platforms:
- Red Hat Enterprise Linux (RHEL)
- Windows (via MSYS2/MinGW64)

### C. Software Prerequisites
Development requires the following software packages:
- `g++` (GCC 8.5.0 or later)
- `gcc` (GCC 8.5.0 or later)
- `GNU Make` 4.2.1 or later
- `cmake` 3.20.2 or later
- `jq` 1.6 or later
- `unzip`
- `GNU Awk` 4.2.1 or later
- `git`

### D. Compilation
To compile the project, execute the following command from the root directory:
```bash
bash processMake.sh
```

## V. Conclusion

The `native-sizing` project demonstrates a modern architectural approach to C++ application development. Its emphasis on modularity, clear architectural layering, and workflow automation results in a system that is maintainable, scalable, and adaptable. This robust architecture positions `native-sizing` as a capable tool for addressing complex network analysis requirements.

## Appendix: Directory Structure

- **`Apps/`**: Application entry points.
- **`Bin/`**: Compiled executables.
- **`build/`**: Intermediate build artifacts.
- **`ExternalData/`**: Static data assets for analysis (e.g., `.pcap` files).
- **`googletest/`**: Google Test framework for unit testing.
- **`Headers/`**: C++ header files (`.hpp`, `.h`).
- **`Logs/`**: Application log files.
- **`Models/`**: Modules for data processing and business logic.
- **`Outputs/`**: Directory for analysis results.
- **`Settings/`**: Configuration files (`.ini`, `.json`).
- **`Shells/`**: Automation and utility shell scripts.
- **`Sources/`**: C++ source implementation files (`.cpp`).
- **`Tests/`**: Test suites for project modules.
- **`Vendors/`**: Third-party libraries and dependencies.
- **`wiki/`**: Project documentation.
