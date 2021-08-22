C++ (Native) Provided:
- Engine Base Level Objects. 

LAL (Mostly Native) Provided:
- Any container with allocator specification will use the engine core memory manager.

Core Provided:
- Object (RTTI) or TObject (CTTI). Must be created and managed by the core memory manager.

Manifest Provided:
- Entity: Tracked by the EntityManager within the Cosmos construct. (This is NOT your usual kind of game engine "Entity")
