One of the key goals of the FSR2 for Unity project was to keep the FSR2 compute shader code as close to original as possible. This makes future updates to the FSR2 shaders much easier to manage. Most of the Unity-specific adaptations of the shaders are contained within the .compute wrapper assets.

However it was unavoidable that *some* modifications had to be made to the FSR2 shader code. This page documents the changes that were made and why.

- PSSL: added `SHADER_API_PSSL` type definitions to `ffx_common_types.h`
	- This is required to make the shaders compile for PS4/5
	- Since these changes are contained to a single file that rarely changes, this shouldn't cause much trouble in the future.
- Removed GLSL shader files
	- Unity only needs the HLSL source to translate shaders to all supported graphics APIs
- Removed `#extension` directives meant for GLSL
	- These were causing compiler warnings in Unity
- ~~Added a dummy field to `cbFSR2` constant buffer~~
	- ~~This pads the data buffer to exactly 128 bytes, avoiding alignment issues on some platforms (e.g. iOS Metal)~~
	- No longer necessary as FidelityFX SDK 1.1 already comes with the required padding fields.
- Added macro overrides for input and output buffers in `ffx_fsr2_callbacks_hlsl.h`
	- This allows the use of texture arrays for color, depth and motion vectors inputs
	- Required for HDRP integration on DX11, DX12 (except Xbox), PS4/5 and Vulkan
	- This is a rather major modification and I'm not a fan of it, but supporting texture array in/outputs is simply required. Likely necessary for VR support as well.
- ~~Removed empty parentheses from `FFX_GROUP_MEMORY_BARRIER` macro definition in `ffx_core_hlsl.h`~~
	- ~~The shader compiler in Unity 2020.1 gets confused over these empty parentheses and breaks.~~
	- ~~There is nothing in the HLSL sources that depends on those parentheses being there, so this is a safe change.~~
	- No longer necessary with the FidelityFX SDK 1.1 code.
- Initialize `PreviousLumaBilinearSamplesData` struct to 0 in shading change pyramid pass.
	- Unity shader compiler complains if structs are not fully initialized.
- Initialize `AccumulationPassData` struct to 0 in accumulate pass.
	- Unity shader compiler complains if structs are not fully initialized.
- Redefined `ComputeReprojectedUVs` function for the accumulate pass, copying implementation from other passes.
	- Fixes compiler errors about params not being fully initialized by this function.
- Changed register bindings for pre- and post-alpha color resources in `ffx_fsr2_callbacks_hlsl.h`
	- Fixes compiler complaining about overlapping registers.
- Force loop unrolling in shading change pyramid pass.
	- Fixes compiler warnings about array l-values, which would force an unroll anyway.
- Changed relative include path names for `ffx_core.h`, `ffx_fsr1.h` and `ffx_spd.h` in a few files.
	- This is necessary for organizing the shader code such that both FSR2 and FSR3 can live side-by-side and share dependencies.
- FSR3: Removed one mip level from SPD passes for OpenGL Core to stay within an 8 UAV limit on Nvidia GPUs
	- Uses `SHADER_API_GLCORE` guards in various places
- FSR2: Added clamp to >= 0 for luma calculation in auto-exposure
	- Fixes artifacting issue with OpenGL Core on Nvidia GPUs
- FSR2: Initialize auto-exposure value to 1, changed reset threshold value to 1e4f
	- Fixes black screen flashing issue on history reset with OpenGL Core on Nvidia GPUs