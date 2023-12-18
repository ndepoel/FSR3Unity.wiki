One of the key goals of the FSR2 for Unity project was to keep the FSR2 compute shader code as close to original as possible. This makes future updates to the FSR2 shaders much easier to manage. Most of the Unity-specific adaptations of the shaders are contained within the .compute wrapper assets.

However it was unavoidable that *some* modifications had to be made to the FSR2 shader code. This page documents the changes that were made and why.

- PSSL: added `SHADER_API_PSSL` type definitions to `ffx_common_types.h`
	- This is required to make the shaders compile for PS4/5
	- Since these changes are contained to a single file that rarely changes, this shouldn't cause much trouble in the future.
- Removed GLSL shader files
	- Unity only needs the HLSL source to translate shaders to all supported graphics APIs
- Removed `#extension` directives meant for GLSL
	- These were causing compiler warnings in Unity
- Added a dummy field to `cbFSR2` constant buffer
	- This pads the data buffer to exactly 128 bytes, avoiding alignment issues on some platforms (e.g. iOS Metal)
- Added macro overrides for input buffers in `ffx_fsr2_callbacks_hlsl.h`
	- This allows the use of texture arrays for color, depth and motion vectors inputs
	- Required for HDRP integration on DX11, DX12 (except Xbox), PS4/5 and Vulkan
	- This is a rather major modification and I'm not a fan of it, but supporting texture array in/outputs is simply required. Likely necessary for VR support as well.
- Removed empty parentheses from `FFX_GROUP_MEMORY_BARRIER` macro definition in `ffx_core_hlsl.h`
	- The shader compiler in Unity 2020.1 gets confused over these empty parentheses and breaks.
	- There is nothing in the HLSL sources that depends on those parentheses being there, so this is a safe change.