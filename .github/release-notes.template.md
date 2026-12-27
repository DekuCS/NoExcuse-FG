# NoExcuse-FG __TAG__ (Pre-Release) — OptiScaler / Streamline / DLSSG Channel & Base FPS Limiter Fix

> [!WARNING]
> **Pre-Release Build (`__TAG__`):** Built cleanly on top of stable **`v1.7.1`** with **only** the OptiScaler / Streamline / DLSSG bridge and `TargetBaseFps` limiter fixes for [#14](https://github.com/versodv/NoExcuse-FG/issues/14). No experimental shader or pacer changes are included.

> [!NOTE]
> **OptiScaler Plugin Install:** Extract `optiscaler-plugin-noexcuse-fg-__TAG__.zip` into your game folder (or run `Setup_NoExcuse_FG_OptiScaler.bat`), then select **NoExcuse-FG** in OptiScaler (`Frame Gen -> FSR FG Provider` or DLSSG/FlipMeter channel). Existing RDNA 2 / RDNA 3 shader packs (`v1.5.6+`) are reused immediately with zero recompile wait.

## What's New in __TAG__ (vs `v1.7.1`)

### 1. OptiScaler / Streamline / Nvngx DLSSG Channel Fixes ([#14](https://github.com/versodv/NoExcuse-FG/issues/14))
- **Streamline & Nvngx ABI Conformance:**
  - Exposes `DLSSG.GetCurrentSettingsCallback` (`DLSSG.MustCallEval = 1`) and `DLSSG.EstimateVRAMCallback` in `NVSDK_NGX_D3D12_PopulateParameters_Impl`.
  - Copies the real backbuffer into `DLSSG.OutputReal` when supplied by Streamline / DLSSG-via-Nvngx callers.
  - Supports late device acquisition from `InCmdList` in `NVSDK_NGX_D3D12_CreateFeature` when a host skips explicit `Init`.
- **Correct Camera, Depth & HUDLess Handling in Pure-Compute DLSSG Bridge:**
  - Sets `FFX_FRAMEGENERATION_FLAG_NO_SWAPCHAIN_CONTEXT_NOTIFY` (`1 << 3`), passes camera basis vectors (`CameraPos`/`Up`/`Right`/`Fwd`), passes unswapped `cameraNear`/`cameraFar` with finite clamping for infinite far planes (`camFar == 0` / `+inf`), and converts degree-based `CameraFOV` to radians.
  - Validates `HUDLess` format precision group compatibility against the backbuffer (`ffxFormatPrecisionGroup`) and chains `FFX_API_CREATE_CONTEXT_DESC_TYPE_FRAMEGENERATION_HUDLESS` when compatible (or safely ignores incompatible formats instead of corrupting output).
  - Adds live `emaEvalDtMs` FPS telemetry in DLSSG bridge mode.
- **OptiScaler `NoExcuse-FG` Tab Polish:**
  - Clearly locks & labels SwapChain/multiplier controls managed by OptiScaler/FlipMeter in DLSSG mode.
  - Adds live `HUDLess` diagnostic badge (`YES` / `HUD-FIX` / `NO` + Extended HudFix hint), `HUD-FIX` toggle, `HUDLess Mode` selector (`Auto` / `Force Off` / `Keep`), and async `Collect Log` button.

### 2. Smoother Native `Base FPS Cap` (`TargetBaseFps`)
- Moves `TargetBaseFps` pacing onto the Game Thread phase-locked limiter (`hybridWaitUntil` in `mfg_proxy_present.h` / `mfg_dispatch.h`) instead of stalling AMD's Presenter thread inside `ffxDispatch`, eliminating stutter when using NoExcuse-FG's native frame limiter.

---

<details>
<summary><b>Technical Verification Summary (__TAG__)</b></summary>

| Verification Suite | Scope | Result |
| :--- | :--- | :--- |
| Binary Dependency Audit | `objdump -p` zero-MinGW audit (10/10 binaries) | **AUDIT PASS** |
| Synthetic DX12 GPU Suites | RDNA 3 `6×`, RDNA 2 `FAST`, Cross-Engine Stress (**`44/44`**), OptiScaler DLSSG (**incl. `FazB.B7c` Streamline/Nvngx + `OutputReal` + infinite depth + incompatible HUDLess**) | **4/4 PASS** |

</details>

---

> [!CAUTION]
> **Single-Player Only — Anti-Cheat Warning:** Do not use this project in online or multiplayer games protected by Anti-Cheat (EAC, BattlEye, Ricochet, Vanguard, VAC, etc.).

> [!IMPORTANT]
> **Zero Proprietary Binaries / Local Shader Generation:** No AMD DLLs, neural weights, or derived shaders are included in this repository or its release archives; the wrapper DLL is compiled from source on GitHub Actions and audited for zero MinGW/pthread runtime dependencies.
