# Abstract Realm: Real-Time Engine Application

## Design:

### Modules:

**Core:**
- Cycler: Contains execution cycling (Persistent routine to run a executer with).
- Exceptions: Exception handling.
- Execution: Contains the platform-agnostic entrypoint of the engine, and execution handling implementation.
- Dev: Engine Debug / Logging / Monitoring / Profiling.
- IO: File Input/Output
- Memory: Engine Level Memory Management
- Objects: Engine Level Objects

**LAL (Language Abstraction Layer):** C++ Language and STL Wrapping, contextual specifiers and scalability syntax helpers.

**Manifest:** 
- Cosmos: Global high level concept space. (Keeps track of a project scope implementation)
- Entities(Entity management system): A entity manager but its not like your usual ECS at all.
- Zone: Base for any area that can be placed in a world.
- Level: Your usual level.
- States: ECS states, state framework, management, etc.
- World: Multi-level, persistent large scale level spaces.

**Meta:** Engine Configuration, Specification

**PAL (Platform Abstraction Layer):** Platform related implementation and abstraction. All other modules in the engine are not intended (when completed) to interact directly with platform / thirdparty dependent code. This module provides an agnostic interface to achieve this. 

Submodules:

- HAL (Hardware Abstraction Layer):
> - GPU: GPU API Abstraction (Right now its only Vulkan supported)
> - HID (Human Interface Device): Input device management.
> - Audio: Sound / general audio device management.

- NAL (Networking Abstraction Layer): Abstracts away online platforms, remote procedure calls, etc

- OSAL (Operating System Abstraction Layer): 
> - Concurrency: Defines os concurrency abstraction (cpu, threading, etc).
> - Console: Defines os console abstraction types and api.
> - Entrypoint: Defines the optimal platform specific entrypoint.
> - Platform: Defines the basic os platform detection and setup.
> - Windowing: Platform agnostic windowing setup.

- SAL (Software Abstraction Layer): Thirdparty libraries / SDKs etc, are not directly used in HAL or OSAL (Exception: Vaulted Vulkan). They are instead wrapped here to be then hooked up and used by HAL or OSAL.
> - GLFW: Provides windowing for the engine/editor.
> - Imgui: Providing the UI low level interface for the GUI of the engine/editor.
- ThirdParty: 
> - Libraries: All foreign non-STL libraries used in engine implementation.
> - SDKs: All foreign SDKs which may contain more robust toolsets instead of just an implementation source.

Networking; High level networking system, multiplayer.

Renderer: All engine level rendering implementation.

- Shaders
- 

Resources: Asset Management for the engine / editor.

Simulation: Collision, Mathematical Constructs, Physics, Space, Units

User Management: Everything related to user / player interfacing

