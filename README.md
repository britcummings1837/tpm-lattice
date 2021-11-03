# tpm-lattice

Manages hardware-backed cryptographic boundaries and low-level memory fabric interactions with verifiable system states.

This repository implements a low-level framework for interfacing with hardware security modules (like the TPM) and underlying memory and processor structures. Its primary goal is to provide highly reliable, verifiable views of system states and controlled cryptographic operations executed within these hardware boundaries.

## Features

*   **Hardware-Backed Boundaries:** Establishes cryptographic boundaries relying on hardware trust anchors.
*   **Memory Fabric Interaction:** Provides mechanisms for low-level interaction and management of system memory architecture.
*   **Verifiable System States:** Facilitates the gathering and management of verifiable states for security and integrity checking.
*   **Cryptographic Operations:** Implements functions for data encryption, handling sensitive operations via dedicated hardware.
*   **Kernel and Low-Level Access:** Provides bindings and core logic necessary for interacting directly with system kernel entities and hardware devices (e.g., NV, I2C).

## Setup

This project is implemented using C and requires standard cross-compilation environments.

### Prerequisites

*   A standard cross-compiler toolchain (e.g., GCC)
*   Development environment setup for target architecture.

### Building the Project

The source code defines a library of low-level hardware and system primitives. Compilation will typically involve linking these components into a module or kernel context.

(Detailed compilation instructions are managed by the accompanying `ci.yaml` pipeline and associated build scripts.)

## Structure

The repository is organized into specific functional modules:

*   **`src/core/`**: Contains the fundamental memory fabric management, page tables, and core system controls.
*   **`src/crypto/`**: Handles cryptographic routines and hardware-backed encryption features.
*   **`src/tpm2/`**: Contains modules for interacting with TPM (Trusted Platform Module) functions, such as certification examples.
*   **`src/hardware/`**: Interfaces dealing with specific hardware components, including NVIDIA (NV) interface and memory bus drivers (WMBUS).
*   **`src/utils/`**: Common utilities for logging, constants, localization, and arc resource access.
*   **`src/db/`**: Handlers for interacting with system-defined data structures.
*   **`examples/`**: Provides demonstration programs illustrating the use of the implemented functionalities.