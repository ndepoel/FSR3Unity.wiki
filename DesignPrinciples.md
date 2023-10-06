# Design Principles

These are the core design philosophies that informed the way the FSR2 for Unity codebase was written.

- Stay as close to the original FSR2 codebase as possible, focus on maintainability
	- Minimal modification or hacking of the FSR2 HLSL code
	- Back-end code is restructured to fit the Unity mold, but most C# code can be traced back to its AMD C++ origins
	- Original code comments are kept intact to make correlation easier
	- Some code is broken up into smaller parts for readability sake
- Platform- and render pipeline-agnostic core
	- FSR2 Context only relies on CommandBuffers, Textures and RenderTargetIdentifiers
	- No prior knowledge about any render pipelines, graphics APIs or platform specifics
	- These details are left to the specific integrations (e.g. image effect for built-in render pipeline)
- RAII-style resource management
	- Any resource allocated in an init method needs to have a corresponding cleanup in a mirroring destroy method
	- When not in use, FSR2 should not consume any resources or cause any performance overhead
	- Ensure no memory is leaked, including when switching between FSR2 quality modes
- Allocation-free dispatch; per-frame rendering routines should adhere to the following rules:
	- Dispatch parameters are pre-allocated
	- Persistent resources are allocated ahead of time
	- Temporary resources are created using Unity's temporary render textures
	- "new" only allowed on value types (i.e. structs)
	- No string concatenation, formatting or interpolation