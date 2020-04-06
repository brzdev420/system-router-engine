# system-router-engine

A robust framework designed for dynamic routing, entity logic handling, and comprehensive system flow orchestration. This engine provides a unified mechanism for managing complex system interactions, state transitions, and external command execution within a cohesive environment.

## 🌟 Features

*   **Dynamic Routing:** Implements sophisticated logic for dynamically determining system pathways and flow execution based on defined criteria.
*   **Entity Logic Handling:** Manages complex operational logic for distinct entities within the system.
*   **System Flow Orchestration:** Provides the mechanisms necessary to sequence operations, manage events, and handle system states.
*   **Configuration Management:** Supports detailed configuration via structured file formats for module setup and environment specifications.
*   **Robust Utilities:** Includes specialized utility modules for file operations, shell command execution, locale management, and spatial analysis.
*   **System Interface:** Defines core interfaces for connecting various system components and defining internal command flows.
*   **Database Interaction:** Facilitates atomic tracking and management of system state (e.g., acknowledgements and reference counting).

## ⚙️ Structure Overview

The repository is structured as a modular framework built primarily in Rust, utilizing configuration files and highly specialized core modules to define system behavior.

### Core Components

The framework is built around core logical engines that manage routing, entity persistence, and security interactions:

*   **`dynamic_route_manager`**: The central module responsible for calculating and executing dynamic system routes.
*   **`system_interface`**: Defines the abstract layer for connecting modules and handling core interactions.
*   **`entity_logic`**: Manages the behavior and state transitions of entities within the system.
*   **`check_impl` / `permission_event_handler`**: Modules dedicated to handling approval checks and event-driven permission management.

### Utility & System Modules

A wide range of utility modules support the core system functionalities:

*   **Filesystem & Execution:** Utilities for filesystem operations, shell command execution (`shell_utils`), and worktree command handling.
*   **Data and State Management:** Handling entity references (`refcount`, `ack_vector`), handling system metrics, and spatial calculations (`lloyd_kmeans`).
*   **Communication & Tracing:** Custom network transport implementation (`rlpx_transport`), internal trace generation (`trace_module`), and protocol pattern definition.

### Configuration

The system relies on structured configuration files to initialize and define runtime parameters:

*   `module_config.toml`: Defines core system module arrangements.
*   `zero_native.toml`: Configuration related to native environment settings.
*   `supabase_config.toml`: Configuration for external data store connections.

## 🚀 Getting Started

Due to the reliance on configurations and specialized core logic, typical setup involves configuring environment variables before building or running test suites.

### Prerequisites

*   Rust Toolchain (1.x recommended)

### Installation

Clone the repository:

```bash
git clone https://github.com/brzdev420/system-router-engine.git
cd system-router-engine
```

### Configuration Example

Ensure your runtime environment is set up with the necessary TOML configuration files, defining routing modules, system entity permissions, and database paths appropriately.

### Running Tests

Execute unit and integration tests provided by the framework:

```bash
cargo test
./tests/ffi_test.rs
./tests/approval_request_tests.rs
```