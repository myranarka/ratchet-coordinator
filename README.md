# ratchet-coordinator

A system for managing distributed state, enforcing consistency contracts, and coordinating resource flow across multiple nodes in a high-integrity environment.

The `ratchet-coordinator` serves as a critical layer responsible for ensuring reliable, ordered state progression and coordinated actions across a distributed network of processing units. It manages complex consistency vectors, validates integrity contracts, coordinates data flow, and handles the orchestration required for consistent multi-node operations.

## Features

*   **Distributed State Management:** Coordinates and maintains shared state across multiple nodes using structured contracts and tracking mechanisms (e.g., `channelstate`).
*   **Consistency Enforcement:** Implements logic to enforce consistency guarantees (via concepts like 'ratcheting') and validity checks on distributed operations, ensuring data integrity contracts are met before execution.
*   **Resource Flow Coordination:** Manages the flow of resources and orchestrates complex workflows between different processing stages and external systems.
*   **System Integrity Checks:** Includes testing infrastructure and modules for verifying consistency, telemetry (`rlm_quota_metrics`), record metadata management, and topological constraints across the network.
*   **Multi-Source Integration:** Provides APIs and utilities to integrate with various persistence layers and messaging systems (e.g., Kafka, MySQL) to ensure atomic operations and invariant contracts are upheld.

## Architecture Overview

The coordinator operates by mediating interactions between distributed components. Its core functions revolve around:

1.  **Contract Management:** Defining and enforcing abstract node store contracts (`abstract_node_store_contract`) and event contracts (`abstract_cdi_event_contract`) to standardize interaction rules.
2.  **State Progression:** Managing versioning (`record_version`) and consistency vectors (`consistency_vector_integration_test`) to track and validate the history of state changes, ensuring that updates follow a defined, agreed-upon sequence (the ratchet mechanism).
3.  **Coordination Layer:** Utilizing specialized modules for communication (`requestsender`), queuing (`streaming_batch_it`), and tracking operational metrics (`score`, `rlm_quota_metrics`) to manage distributed resource allocations.
4.  **Execution Monitoring:** Providing observability into the execution process, including state checks, isolation validation, and observation mechanisms (`execution_observer_test`).

## Setup and Installation

The repository is structured for a robust execution environment, typically requiring specific dependency management.

### Prerequisites

*   A Java Development Kit (JDK)
*   A build tool (Gradle/Maven, depending on the overall project structure indicated by files like `pyproject.toml` and `cargo.toml`)

### Building the System

The project includes definitions in multiple languages (Java and configuration files). To compile and build the distributed system:

1.  **Environment Setup:** Ensure all required environment variables and configuration files (e.g., `system_prompt.toml`, `log4j_config`) are properly configured for communication across nodes.
2.  **Compilation:** Compile the core logic located in the `src/` directory.
3.  **Execution:** Execute the entry point (`src/run_ratchet_ri.java` or equivalent) which initiates the coordination process across the configured topology.

### Configuration

Configuration parameters defining the system behavior, constraints, and external service endpoints are managed via configuration files (e.g., `system_prompt.toml`, `query_config`) ensuring reproducible distributed execution.