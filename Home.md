# Project Analysis: `native-sizing` - A Modular C++ Framework for Network Traffic Sizing

## Abstract

This report details the architectural design and functional overview of `native-sizing`, a C++ application engineered for comprehensive network traffic analysis and resource sizing. Diverging from conventional monolithic C++ development, `native-sizing` adopts a highly modular, framework-inspired architecture, akin to modern web frameworks such as Laravel. This design paradigm facilitates clear separation of concerns across application entry points, core business logic, data models, configuration management, and auxiliary scripting, thereby significantly enhancing maintainability, scalability, and cross-platform adaptability.

## I. Introduction

The increasing complexity of network infrastructures necessitates robust tools for traffic analysis and resource estimation. The `native-sizing` project addresses this need by providing a C++-based solution capable of processing Packet Capture (PCAP) files to derive critical sizing metrics. A key distinguishing feature of `native-sizing` is its architectural philosophy, which prioritizes modularity and extensibility. This document elucidates the system's architecture, delineates the responsibilities of its constituent modules, and outlines the typical operational workflow.

## II. System Architecture

The `native-sizing` system is structured into several distinct layers, each with well-defined responsibilities, promoting a decoupled and maintainable codebase. Figure 1 illustrates the high-level architectural components.

### A. Application Layer (`Apps/`)
This layer serves as the primary execution entry point for the `native-sizing` application. The `Apps/Sizing/SizingMain.cpp` file contains the `main()` function, responsible for initial application setup, command-line argument parsing, and orchestrating the invocation of the core business logic residing within the Controller Layer.

### B. Controller Layer (`Sources/SizingController/`, `Headers/SizingController/`)
The Controller Layer acts as the central coordination unit, managing the flow of data and execution within the application. Files such as `SizingMainCaller.cpp`, `LinuxSizingMainCaller.cpp`, and `WindowsSizingMainCaller.cpp` embody this layer. The `SizingMainCaller` class, analogous to a controller in an MVC framework, receives directives from the Application Layer. It then delegates tasks to the Model Layer for data processing and analysis, subsequently managing the output of results. The provision of platform-specific implementations (`LinuxSizingMainCaller`, `WindowsSizingMainCaller`) underscores the system's commitment to cross-platform compatibility.

### C. Model Layer (`Models/`)
The Model Layer is dedicated to data abstraction, processing, and encapsulation. It comprises specialized modules for handling various data types and operations:
- **`Models/PCAP/`**: Contains the specific logic for parsing and interpreting PCAP file formats.
- **`Models/FileParsers/`**: Provides generalized utilities for file parsing, potentially reusable across different data types.
- **`Models/Commons/`**: Houses common data structures, utility functions, and interfaces shared across multiple model components.
This modular design ensures that data manipulation logic is independent of the application's core business flow, facilitating isolated testing and modification.

### D. Configuration Management (`Settings/`)
System parameters and operational settings are externalized and managed within the Configuration Management layer. This includes `.ini` files (e.g., `SizingMain.ini`) for application-specific parameters and `.json` files (e.g., `globalDependencies.json`) for broader system configurations or dependency definitions. This approach enables dynamic adjustment of application behavior without requiring recompilation, a critical feature for deployment flexibility.

### E. Scripting Utilities (`Shells/`)
Complementing the C++ codebase, a suite of shell scripts provides automated auxiliary functionalities, mirroring the role of command-line interfaces in framework-based systems. Notable scripts include:
- **`iniParser.sh`**: Likely used to parse `.ini` configuration files, potentially converting them into C++-readable formats during the build process.
- **`makeVersion.sh`**: Automates the generation of version information for the application.
- **`installVendor.sh`**: Manages the installation and integration of third-party dependencies.
These scripts streamline development, build, and deployment workflows.

### F. Build System (`CMakeLists.txt`, `Makefile`)
The project leverages CMake for its build system, with `CMakeLists.txt` files distributed across various module directories to define a highly modular compilation process. The root `Makefile` typically provides a simplified interface for common build operations (e.g., `make all`, `make clean`), abstracting the underlying CMake commands.

## III. Core Functional Workflow

The typical operational sequence for a sizing task within `native-sizing` is as follows:

1.  **Initiation**: The application is launched, either directly via its executable in `Bin/` or through a build system command (e.g., `make run`).
2.  **Configuration Loading**: Upon startup, the `SizingMain.cpp` module may invoke `iniParser.sh` to load operational parameters from `Settings/SizingMain.ini`. This includes specifying the target PCAP file path (e.g., `ExternalData/172.22.2.51_1521.v1.pcap`) and other analysis-specific settings.
3.  **Controller Instantiation**: The `main()` function dynamically instantiates the appropriate `SizingMainCaller` object (e.g., `LinuxSizingMainCaller` or `WindowsSizingMainCaller`), based on the detected operating system.
4.  **Data Acquisition**: The instantiated `SizingMainCaller` invokes the relevant parser from the `Models/PCAP/` module, providing the path to the input PCAP file.
5.  **Packet Processing**: The PCAP parser systematically reads and processes network packets, extracting pertinent information (e.g., IP addresses, port numbers, payload sizes) and transforming it into a structured data representation.
6.  **Sizing Analysis**: The `SizingMainCaller` then applies the core sizing algorithms to the structured data. This involves computing various metrics such as traffic peaks, average bandwidth utilization, connection counts, and other relevant indicators.
7.  **Result Output**: Upon completion of the analysis, the `SizingMainCaller` formats the derived results and persists them to designated files within the `Outputs/` directory.

## IV. Conclusion

`native-sizing` exemplifies a modern approach to C++ application development, emphasizing modularity, clear architectural layering, and automation. Its framework-inspired design significantly enhances maintainability, facilitates independent module development and testing, and promotes scalability for complex network analysis tasks. This robust architecture positions `native-sizing` as an adaptable tool for evolving network infrastructure requirements.

## Appendix: Directory Structure Overview

- **`Apps/`**: Application entry points.
- **`Bin/`**: (Ignored in analysis) Compiled executables.
- **`build/`**: (Ignored in analysis) Intermediate build artifacts.
- **`ExternalData/`**: External data sources, e.g., `.pcap` files for analysis.
- **`googletest/`**: Google Test framework for unit testing.
- **`Headers/`**: C++ header files (`.hpp`, `.h`) for module interfaces.
- **`Logs/`**: Application log files.
- **`Models/`**: Core modules for data processing and business logic.
- **`Outputs/`**: Directory for analysis results.
- **`Settings/`**: Configuration files (`.ini`, `.json`).
- **`Shells/`**: Automation and utility shell scripts.
- **`Sources/`**: C++ source code implementation files (`.cpp`).
- **`Tests/`**: Test cases for various modules.
- **`Vendors/`**: Third-party libraries and dependencies.
- **`wiki/`**: Project documentation in Markdown format.
