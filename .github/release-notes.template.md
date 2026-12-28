# NoExcuse-FG __TAG__ — Depth-Aware Halo & GPU Optimization, OptiScaler DLSSG Channel & Anti-Lag 2 Pause Fix

> [!NOTE]
> **Seamless Upgrade:** Existing RDNA 2 / RDNA 3 local shader packs (`v1.5.6+`) are reused immediately with zero recompile wait.

## What's New in __TAG__ (vs `v1.7.1`)

### 1. Depth-Aware Weapon/Character Halo Fix & Lower MLFG GPU Cost
- **Cleaner Foreground Silhouettes (`Depth-Aware ON`):** Extends depth-aware disocclusion handling across all fractional `t` steps (including `t = 0.50`), adds `w4` log-depth rejection and `flow → splat` depth rescue for first-person weapons and fast character motion, and synchronizes flat-surface coherence guards across `clean_z*` / `clean_d*` shaders.
- **Lower `mlfgGpu` Frame Time (`~0.4–0.5 ms` faster):** Skips redundant 29.5 MB full-resolution splat-vs-splat reads in the `flow` channel when depth is active and wave-gates initial depth loads on static waves — verified in *Crimson Desert* (`2.11–2.81 ms` at `K=4..5`, 1440p) and *Cyberpunk 2077* (`2.10 ms` session avg, zero weapon trailing).
- **Async Depth Pipeline Prewarm:** Compiles the depth-linearization PSO asynchronously and enables Depth-Aware capture in Adaptive `K≤2` without render-thread hitching.
- **Shader Safety Cleanups:** Guards `noHud` mask writes against `u7` ScratchBuffer aliasing and aligns `pass190_t50_clean` with dynamic `maskRowStride` and standard linear `computeHudAlpha`.

### 2. OptiScaler / Streamline / Nvngx DLSSG Channel Fixes ([#14](https://github.com/versodv/NoExcuse-FG/issues/14))
- **Streamline & Nvngx ABI Conformance:** Exposes `DLSSG.GetCurrentSettingsCallback` (`DLSSG.MustCallEval = 1`) and `DLSSG.EstimateVRAMCallback`, copies the real backbuffer into `DLSSG.OutputReal` when provided, and supports late device acquisition from `InCmdList`.
- **Correct Camera, Depth & HUDLess Handling:** Sets `FFX_FRAMEGENERATION_FLAG_NO_SWAPCHAIN_CONTEXT_NOTIFY`, passes camera basis vectors and finite-clamped `cameraNear`/`cameraFar` with radian FOV, validates `HUDLess` format precision compatibility, and adds live `emaEvalDtMs` telemetry.
- **OptiScaler `NoExcuse-FG` Tab Polish:** Locks OptiScaler-managed SwapChain/multiplier controls in DLSSG mode and adds live `HUDLess` diagnostic badges, `HUD-FIX` toggle, `HUDLess Mode` selector, and async `Collect Log`.

### 3. Smoother Native `Base FPS Cap` & Anti-Lag 2 Pause Menu Fix
- **Phase-Locked `TargetBaseFps` ([#14](https://github.com/versodv/NoExcuse-FG/issues/14)):** Moves `TargetBaseFps` pacing onto the Game Thread (`hybridWaitUntil`) instead of stalling AMD's Presenter thread inside `ffxDispatch`.
- **Anti-Lag 2 Pause/ESC Menu Fix (`Al2PauseFix=1`, [#7](https://github.com/versodv/NoExcuse-FG/issues/7)):** Multi-signal guarded fallback prevents `amdxc64.dll` Delag from sleeping ~26 ms/frame when a game stops sending `0x20` (`kFlagEndOfFrame`) in pause/ESC menus.

## Known Issues
- **Ray-Traced Shadows (RT Shadows):** In games with Ray-Traced Shadows enabled (e.g., *Cyberpunk 2077* RT Psycho), moving or shifting RT shadows do not carry dedicated 3D motion vectors and can occasionally leave trails/ghosting on generated frames.

---

<details>
<summary><b>Technical Verification Summary (__TAG__)</b></summary>

| Verification Suite | Scope | Result |
| :--- | :--- | :--- |
| Toolchain & Binary Audit | DXC `1.8.2502.8` pin + `objdump -p` zero-MinGW audit (10/10 binaries) | **AUDIT PASS** |
| Synthetic DX12 GPU Suites | RDNA 3 `6×`, RDNA 2 `FAST`, OptiScaler DLSSG (`FazB.B7c`), Cross-Engine Stress (48 cases) | **VERIFIED** |

</details>

---

> [!CAUTION]
> **Single-Player Only — Anti-Cheat Warning:** Do not use this project in online or multiplayer games protected by Anti-Cheat (EAC, BattlEye, Ricochet, Vanguard, VAC, etc.).

> [!IMPORTANT]
> **Zero Proprietary Binaries / Local Shader Generation:** No AMD DLLs, neural weights, or derived shaders are included in this repository or its release archives; the wrapper DLL is compiled from source on GitHub Actions and audited for zero MinGW/pthread runtime dependencies.
