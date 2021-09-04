# Abstract Realm: Real-Time Engine Application

## Design:

### Modules:

**Core:**
- Concurrency: Core level execution parallelism. 
- Dev: Engine debug, logging, monitoring, and profiling.
- Events: Event handling and related implementation.
- Exceptions: Exception handling.
- Execution: Platform-agnostic entrypoint of the engine, and engine execution handling.
- Interface: General interfaces used for multiple classes throughout the engine.
- IO: File input and output
- Memory: Engine level Memory Management
- Objects: Engine core level reflection.
- Reflection: Engine core level reflection.

**LAL (Language Abstraction Layer):** C++ Language and STL Wrapping, contextual specifiers and scalability syntax helpers.

**Manifest:** 
- Cosmos: Global high level concept space. (Keeps track of a project scope implementation)
- Entities(Entity management system): A entities and their manager but its not like your usual ECS at all.
- Zone: Base for any area that can be placed in a world.
- Level: Your usual level.
- States: State framework, management, etc.
- World: Multi-level, persistent large scale level spaces.

**Meta:** Engine configuration, specification, and general helper implementation used for organization.

**PAL (Platform Abstraction Layer):** Platform related implementation and abstraction. All other modules in the engine are not intended (when completed) to interact directly with platform / third-party dependent code. This module provides the agnostic interface to achieve this. 

Submodules:

- HAL (Hardware Abstraction Layer):
> - GPU: GPU API Abstraction, and engine geared drivers
> > - Methane (Not setup)
> > - Vulkan (Has barebones setup)
> - HID (Human Interface Device): Input device management.
> - Audio: Sound / general audio device management.

- NAL (Networking Abstraction Layer): Abstracts away online platforms, remote procedure calls, etc

- OSAL (Operating System Abstraction Layer): 
> - Concurrency: Defines OS concurrency abstraction (CPU, threading, etc).
> - Console: Defines OS console abstraction types and API.
> - Entrypoint: Defines the optimal platform specific entrypoint.
> - Platform: Defines the basic OS platform detection and setup.
> - Windowing: Platform agnostic windowing setup.

- TPAL (Third-party Abstraction Layer): Third-party libraries / SDKs etc, are not directly used in HAL or OSAL (Exception: Hardware APIs). They are instead wrapped here to be then hooked up and used by HAL or OSAL.
> - GLFW: Provides windowing for the engine/editor.
> - Imgui: Providing the UI low level interface for the GUI of the engine/editor.
- ThirdParty: 
> - Libraries: All foreign non-STL libraries used in engine implementation.
> - SDKs: All foreign SDKs which may contain more robust toolsets instead of just an implementation source.

Networking; High level networking system, multiplayer.

Renderer: All engine level rendering implementation.
- Shaders
- 

Resource: Asset Management for the engine / editor.

Simulation: Collision, Mathematical Constructs, Physics, Space, Units

User: Everything related to user / player interfacing

## Backend Files

The `ModuleName#_Backend.hpp/cpp` files provide module setup, and minimum required shared implementation used throughout the module.