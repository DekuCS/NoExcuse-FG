# NoExcuse-FG __TAG__ (Pre-Release) — Experimental `RegisterUiResourceDX12` HUD-FIX & scRGB HDR Polish

> [!WARNING]
> **Pre-Release Build (`dev` branch):** This is an experimental preview built on top of `v1.7.0` specifically to validate the `#12` HUD flickering fix in live gameplay before promoting to a stable release.

> [!NOTE]
> **Easy Upgrade:** Install via `install_game.bat` from the release ZIP (or replace your existing `version.dll` / `amd_fidelityfx_framegeneration_dx12.dll`). Existing RDNA 2 / RDNA 3 shader packs (`v1.5.6+`) are reused immediately with zero recompile wait.

## What's New in __TAG__ (vs `v1.7.0`)

### 1. Experimental `RegisterUiResourceDX12` (`0x00030002`) HUD-FIX Support ([#12](https://github.com/versodv/NoExcuse-FG/issues/12) — *Experimental, Awaiting Test*)
- **Status:** **Experimental — awaiting real-game verification** (targeted at *Warhammer 40,000: Space Marine 2* and any other DX12 title that composites its HUD via FidelityFX SwapChain's `RegisterUiResourceDX12` API rather than `HUDLessColor` or `presentCallback`).
- **What changed:**
  - Intercepts `ffxConfigure` descriptor `0x00030002` (`ffxConfigureDescFrameGenerationSwapChainRegisterUiResourceDX12`) and automatically activates the existing 1-dispatch GPU `HUD-FIX` transfer (`G0 -> G1..G4`) plus clean `pass190_clean_*` interpolation (`clean=1, hudRawFused=1`), skipping the unnecessary `HUDLess=NO` post-pass.
  - Logs `ffxConfigure RegisterUiResource:` transitions (`res`, `dim`, `flags`), `ffxConfigure FG:` `[STATE-CHANGE]` transitions, and `HUD-FIX: ACTIVE (... src=UiResource)` so live game logs can confirm activation cleanly.
- **How to help verify `#12`:** Keep `HudFix=1` (default) in `rdna3_mlfg.ini`, test `3×–6×` and `Auto`, and attach your `rdna_mlfg.log` confirming whether `ffxConfigure RegisterUiResource:` and `HUD-FIX: ACTIVE (... src=UiResource)` appear and whether HUD flickering is resolved.

### 2. `HUD-FIX` scRGB FP16 HDR Highlight Safety
- Preserves highlights `> 1.0` on `R16G16B16A16_FLOAT` (scRGB HDR) backbuffers during semi-transparent UI transfer (`max(..., 0.0f)` instead of `saturate(...)`) and guards the `1.02f - rC` division against HDR values `>= 1.0`.

---

<details>
<summary><b>Technical Verification Summary (__TAG__)</b></summary>

| Verification Suite | Scope | Result |
| :--- | :--- | :--- |
| Binary Dependency Audit | `objdump -p` zero-MinGW audit (10/10 binaries) | **AUDIT PASS** |
| Synthetic DX12 GPU Suites | RDNA 3 `6×`, RDNA 2 `FAST`, Cross-Engine Stress (**`44/44`** incl. `CASE 46` `RegisterUiResourceDX12` HUD-FIX), OptiScaler DLSSG (HDR10 & BGRA8 `4×`) | **4/4 PASS** |

</details>

---

> [!CAUTION]
> **Single-Player Only — Anti-Cheat Warning:** Do not use this project in online or multiplayer games protected by Anti-Cheat (EAC, BattlEye, Ricochet, Vanguard, VAC, etc.).

> [!IMPORTANT]
> **Zero Proprietary Binaries / Local Shader Generation:** No AMD DLLs, neural weights, or derived shaders are included in this repository or its release archives; the wrapper DLL is compiled from source on GitHub Actions and audited for zero MinGW/pthread runtime dependencies.
