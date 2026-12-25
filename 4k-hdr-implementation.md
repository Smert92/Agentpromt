# 4K UHD + HDR Implementation Prompt

Implement and verify 4K/HDR support in the project's actual engine and platform.

Requirements:
- support 3840×2160 output where the platform/display permits
- configurable resolution, fullscreen/windowed mode and render scale
- correct engine color management and tone mapping
- HDR output pipeline only when supported (e.g. compatible HDR display and OS/browser/runtime)
- clear SDR fallback and UI readability
- optional dynamic resolution / upscaling for performance
- quality presets for textures, shadows, reflections, anti-aliasing, post-processing and view distance
- display current output resolution and render scale separately

Do not fake HDR by increasing saturation, brightness or bloom. Verify APIs and runtime support, test the fallback path, and document platform limitations.
