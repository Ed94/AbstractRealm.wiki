# Abstract Realm: Real-Time Engine Application

## Design:

### Modules:

**Core:**
- Cycler: Contains execution cycling (Persistent routine to run a thread with).
- Execution: Contains the platform-agnostic entrypoint of the engine, and execution handling implementation.
- Dev: Engine Debug / Logging / Monitoring / Profiling.
- IO: File Input/Output
- Memory: Engine Level Memory Management

**LAL (Language Abstraction Layer):** C++ Language and STL Wrapping, contextual specifiers and scalability syntax helpers.

**Meta:** Engine Configuration, Specification

**PAL (Platform Abstraction Layer):** Platform related implementation and abstraction. All other modules in the engine are not intended (when completed) to interact directly with platform / thirdparty dependent code. This module provides an agnostic interface to achieve this. 

Submodules:
- HAL (Hardware Abstraction Layer):
> - GPU
> - HID
- OSAL (Operating System Abstraction Layer): 
> - Concurrency: Defines os concurrency abstraction (cpu, threading, etc).
> - Entrypoint: Defines the optimal platform specific entrypoint.
> - Platform: Defines the basic os platform detection and setup.
> - Console: Defines os console abstraction types and api.

- SAL (Software Abstraction Layer): Thirdparty libraries / SDKs etc, are not directly used in HAL or OSAL (Exception: Vaulted Thermals). They are instead wrapped here to be then hooked up and used by HAL or OSAL.
> - GLFW: Provides windowing for the engine/editor.
> - Imgui: Providing the UI low level interface for the GUI of the engine/editor.
- ThirdParty: 
> - Libraries: All foreign non-STL libraries used in engine implementation.
> - SDKs: All foreign SDKs which may contain more robust toolsets instead of just an implementation source.




