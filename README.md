<div align="center">

# V-Ray 7 Renderer: Photorealistic 3D Ray Tracing & GPU Acceleration for Windows 10 & 11

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://Clevates.github.io/v-ray-7-renderer/)

[![powershell](https://img.shields.io/badge/powershell-script-06b6d4?style=flat-square&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/channel-maintained-2ea44f?style=flat-square&labelColor=0d1117)]() [![license](https://img.shields.io/badge/license-x11-22d3ee?style=flat-square&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/os-windows_10_%7C_11-0891b2?style=flat-square&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/setup-246k-0e7490?style=flat-square&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/stars-4.8%2F5-f59e0b?style=flat-square&labelColor=0d1117)]()

</div>

---

V-Ray 7 Renderer is a Windows 10/11 desktop application that delivers photorealistic 3D rendering through global illumination, hardware-accelerated ray tracing, and GPU-accelerated path tracing. The renderer pairs a CPU/GPU hybrid engine with an interactive preview that shares shaders and light data with the final frame, letting architects and visualization professionals evaluate lighting, materials, and reflections before committing to full-resolution output. A configurable GPU device selector, adaptive sampling, and denoiser passes provide fine-grained control over render quality and hardware utilization across single-workstation and multi-node workflows. Command-line operation and headless scene rendering are fully supported, enabling automated batch and render-farm pipelines.

## 🔧 Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Hybrid Path Tracing Engine** — combines CPU and GPU render devices in a single pass, distributing sampling work across available hardware while maintaining a unified shader graph.

- **Adaptive Sampling with Variance Tracking** — allocates samples per pixel based on measured noise, converging on clean output with fewer total samples in flat and low-contrast regions.

- **Progressive Global Illumination Preview** — resolves indirect lighting interactively, allowing lighting and material adjustments to be evaluated against near-final illumination before committing to full resolution.

- **GPU Device Selector** — enumerates CUDA and OptiX devices individually, supports per-device VRAM budgeting, and allows render workloads to be split across multiple GPUs on a single workstation or node.

- **Light Cache and Irradiance Map Reuse** — stores indirect lighting solutions in a persistent cache keyed to scene geometry, accelerating repeated renders from adjacent camera angles.

- **V-Ray Frame Buffer** — provides render history, exposure and white balance controls, denoiser pass isolation, and render element inspection within the active session.

- **Denoiser Integration** — applies OptiX or Open Image Denoise to the beauty pass and to individual render elements, with per-element toggle control.

- **Material and Light Library Sync** — refreshes local V-Ray material presets, IES profiles, and light definitions from the bundled content library when a project is opened.

- **Headless CLI Rendering** — processes `.vrscene` files from a terminal with overrides for engine, resolution, sample cap, denoiser state, and device selection, suitable for batch and farm automation.

- **Distributed Rendering Support** — coordinates bucket rendering and DR spawner nodes against a shared license server, with per-node configuration inherited from machine-wide definitions.

- **Configurable Render Pipeline** — exposes engine defaults, sampling limits, VRAM caps, log verbosity, and update channel through a documented configuration file for reproducible workstation and node setups.

## How It Works

V-Ray 7 operates as a hybrid CPU/GPU rendering system in which a progressive path tracer and a shared real-time preview consume the same shader and light data, so lighting and material decisions can be evaluated before a final-resolution pass is committed. The architecture is organized around four cooperating subsystems: the sampling core, the light transport cache, the GPU device manager, and the Frame Buffer.

**Progressive Sampling Core.** The renderer resolves image noise incrementally across frames using an adaptive sampler that tracks per-pixel variance. Sampling concentrates effort where variance remains high and terminates when a configurable maximum sample count is reached, allowing an interactive preview to converge continuously while a final render proceeds to a higher quality threshold.

**Global Illumination and Light Caching.** Indirect lighting is computed through physically based global illumination and stored in a reusable light cache or irradiance map. Because the cache is decoupled from camera position, repeated viewpoints and animation sequences reuse previously computed indirect light rather than rebuilding it, which shortens iteration cycles on scenes with many emissive sources.

**Ray-Traced Material Response.** Reflections and refractions are traced against scene geometry with physically based material definitions, so glass, metal, and coated surfaces respond correctly to the surrounding environment. Material presets synchronize from the local content library when a project is opened, keeping shader definitions consistent across workstations and render nodes.

**GPU Acceleration and Device Management.** Rendering can be dispatched to CUDA-capable or OptiX-capable NVIDIA hardware through a device selector that enables or disables individual GPUs and enforces a per-render VRAM budget. Workloads spanning multiple devices distribute across the available GPUs, and the engine falls back to CPU execution when a device is unavailable or exceeds its memory allocation.

**Frame Buffer and Denoising.** The V-Ray Frame Buffer collects the beauty pass alongside individual render elements, exposing render history, exposure controls, and denoiser passes. OptiX or Open Image Denoise processing can be applied to the beauty pass or to selected elements, and denoising can be toggled independently to isolate artifacts during diagnosis.

**Headless and Distributed Operation.** The `vray.exe` command-line helper renders `.vrscene` files without a graphical session, accepting overrides for engine, resolution, sample count, device selection, and VRAM limits. Distributed rendering coordinates bucket assignment and spawner nodes against a shared license server, permitting farm and batch workflows to scale across networked workstations.

## Compatibility

V-Ray 7 Renderer is validated against the following operating environments and hardware configurations. Verify the target workstation or render node matches the baseline below before deployment; deviations may produce unsupported rendering paths or degraded preview responsiveness.

### Operating System Support

V-Ray 7 Renderer targets 64-bit Windows only. Windows 10 builds from 21H2 onward and Windows 11 builds from 23H2 onward are fully supported. Older Windows 10 feature updates are not validated and may exhibit driver-level instability during GPU rendering. Server editions of Windows are supported for render node deployments when the equivalent desktop build baseline is met.

### CPU Requirements

The renderer requires a 64-bit x86 processor with AVX2 instruction support. Quad-core processors satisfy the minimum for CPU rendering; sixteen cores or more are recommended for production scenes with dense geometry and large light caches. Processors lacking AVX2 are not supported by the CPU engine and will fall back to a reduced feature set.

### Memory and Storage

A minimum of 16 GB system RAM is required, with 64 GB recommended for large scenes, high-resolution textures, and concurrent light cache builds. Installation consumes approximately 10 GB; scratch space of 50 GB or more is recommended for caches and output, and an NVMe SSD with 200 GB of scratch capacity is advised for production workloads.

### GPU Acceleration

GPU rendering requires an NVIDIA device with 8 GB of VRAM or more, supporting CUDA or OptiX. For interactive lookdev and final-frame GPU output, an RTX-class device with 24 GB of VRAM is recommended. Multi-device configurations scale linearly with device count and are supported on render nodes. The GPU device selector allows individual devices to be enabled, disabled, or assigned a per-render VRAM budget.

### Display and Scaling

A 1920x1080 display satisfies the minimum for the Frame Buffer and render settings panels. A 2560x1440 display or higher at 100% scaling is recommended to accommodate the Frame Buffer layout, render history, and denoiser pass controls without panel overlap.

### Integrations and Scene Interchange

V-Ray 7 Renderer operates on `.vrscene` files and integrates with host 3D applications through the installed render engine definitions stored under the machine-wide program data path. Headless CLI rendering, distributed bucket rendering, and DR spawner nodes are supported across mixed CPU and GPU nodes, provided each node meets the OS and driver baselines above.

### Driver and Runtime Notes

Current NVIDIA Studio drivers are recommended for GPU rendering; game-ready drivers are supported but not validated for OptiX denoising paths. Render nodes should run the same driver branch as the workstation that authored the scene to avoid denoiser output differences between preview and final frames.

## FAQ

### Does V-Ray 7 produce identical output when rendering the same scene on CPU and GPU engines?

No. Sampling patterns, light cache construction, and denoiser behavior differ per engine, so frames are visually comparable but not bit-identical. Use the CPU engine for archival frames and the GPU engine for iteration, then validate final output on the engine you publish with.

### How can I distribute a render across multiple GPUs on a single workstation?

Assign explicit device IDs through `-devices`, or open the GPU device selector and enable the adapters you want to contribute. Set `gpu.vram.budgetMB` per device when the display or other applications need reserved VRAM, and confirm each device appears in `vray.log` at render start.

### Does the V-Ray Frame Buffer preserve render history between sessions?

Yes. History entries are written under `%LOCALAPPDATA%\Chaos\V-Ray\7\` and reload on the next launch. Deleting that folder resets history; on render nodes the folder can be pruned periodically to reclaim disk space without affecting scene assets.

### What is the difference between the `-samples` flag and the `render.samples` preference?

`render.samples` sets the persistent default in `vrayconfig.xml` and applies to interactive and final renders. `-samples` overrides that value for a single headless invocation only, leaving the stored preference untouched, which is useful for batch jobs that need a different quality ceiling than the workstation default.

### Can I run V-Ray 7 headlessly on a render node without a display session?

Yes. The `vray.exe` CLI renders `.vrscene` files without an interactive desktop, provided the node can reach the license server and the GPU driver supports compute-only contexts. Set `-engine cpu` on nodes without capable GPUs, and review exit codes `2` and `3` to distinguish licensing faults from device faults.

### How do I keep material and light presets consistent across a team?

Point each workstation at a shared asset root under `Documents\V-Ray Assets\` on network storage, and rely on the material library sync that runs on project open. Version the shared root alongside scene files so lighting and shader changes remain traceable across renders.

### Which denoiser should I select for previews versus final frames?

OptiX denoising is the lower-latency choice for interactive lookdev on RTX-class hardware. Open Image Denoise is CPU-based and suited to nodes without capable GPUs or to final passes where you want denoising decoupled from the render device. Toggle the pass at any time with `Alt+D` to compare raw and denoised output.

### Is a separate license required for distributed rendering nodes?

Yes. DR spawner nodes check out licenses from the shared LAN license server configured in `vrayconfig.xml`. Confirm the server hostname and port on each node, allow the license port through Windows Defender Firewall, and keep system clocks synchronized so borrow files under `%APPDATA%\Chaos\V-Ray\7\licenses\` remain valid.

## Disclaimer

V-Ray 7 is distributed as a commercial software product and is licensed, not transferred, to the end user. Use of the renderer is governed by the terms of the applicable license agreement. This document provides technical reference material for configuration and operation of the installed build and does not constitute a grant of rights beyond those terms.

Rendering output produced with V-Ray 7, including images, animation frames, and derived render elements, is subject to the licensing terms under which the software was obtained. Organizations deploying the renderer across workstations and render nodes are responsible for maintaining valid license entitlements for each participating machine, including distributed rendering spawner nodes that check out licenses from a shared server.

All rendering computations are performed locally on the host workstation or render node using the CUDA, OptiX, or CPU engines selected at render time. Scene files, textures, caches, and output images remain on the local system or on storage paths configured by the operator. No scene geometry, material definitions, or rendered output is transmitted off-device by the renderer; the optional telemetry channel is disabled by default and, when enabled, collects only aggregate usage statistics as described in the configuration reference.

V-Ray 7 ships as a closed-source commercial application. The render engines, Frame Buffer, material libraries, GPU device selector, and the `vray.exe` CLI helper are provided as compiled binaries. Reverse engineering, decompilation, or redistribution of the installed components is not permitted except where such restriction is prohibited by applicable law. Operators requiring scripted automation should use the documented CLI flags and configuration files rather than modifying shipped binaries.

Compatibility information, default values, and feature availability reflect the specific build installed and may change between releases. Performance characteristics vary with scene complexity, GPU class, driver branch, and system memory; benchmark results on one configuration do not guarantee equivalent results on another. The vendor's release notes for the installed version supersede any defaults or behavior described in this reference.

Windows, NVIDIA CUDA, and OptiX are trademarks of their respective owners. V-Ray 7 and V-Ray are trademarks of Chaos. References to third-party technologies describe integration points only and imply no affiliation beyond the documented interoperability.

## License

V-Ray 7 is distributed under the Chaos End User License Agreement (EULA) for the installed build. The license grants a non-exclusive, non-transferable right to install and operate the renderer on Windows 10/11 workstations and render nodes within the licensed seat count, and to use its render engines, V-Ray Frame Buffer, material and light libraries, and the vray.exe CLI helper for commercial and non-commercial production.

Licensing model and entitlements:

- **Seat-based activation** — each workstation consumes one seat; render nodes draw from the shared license server configured in vrayconfig.xml.
- **Borrowing** — seats can be borrowed for offline nodes, with borrow files stored under %APPDATA%\Chaos\V-Ray\7\licenses\ and expiry enforced at checkout.
- **Engine parity** — CPU, GPU CUDA, GPU OptiX, and multi-device rendering are covered under the same entitlement; no separate engine add-on is required.
- **Headless rendering** — batch and farm use through vray.exe inherits the seat or server entitlement of the invoking host.
- **Updates** — stable-channel updates are included for the licensed major version; beta-channel builds are opt-in and carry no production warranty.

Restrictions: the license does not permit redistribution of installer binaries, sublicensing, reverse engineering of the render engines or denoiser integrations, or operation beyond the licensed seat count. Redistribution of rendered output is unrestricted; redistribution of the software itself is not.

Warranty and liability: the software is provided on an as-is basis without warranties of merchantability, fitness for a particular purpose, or non-infringement. Chaos's aggregate liability is limited to the fees paid for the license in the twelve months preceding the claim. Governing law and dispute resolution follow the terms of the EULA accepted at install.

Compliance: telemetry.usage defaults to false and no usage data is transmitted from render nodes unless explicitly enabled. License checkout events are logged to %PROGRAMDATA%\Chaos\V-Ray\7\vray.log for audit purposes and retained per the EULA's record-keeping terms.

V-Ray and Chaos are trademarks of Chaos. Windows, NVIDIA CUDA, and OptiX are trademarks of their respective owners. License terms and entitlements vary by build; consult the EULA shipped with the installed version for the authoritative text.