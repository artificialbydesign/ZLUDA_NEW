# ABD Fork Notes — ZLUDA_NEW

This is the Artificial By Design (ABD) fork of [vosen/ZLUDA](https://github.com/vosen/ZLUDA).
Running narrative of fork-level decisions, environment state, and milestones.
Per-change detail lives in commits and PRs.

## Purpose

Part of the ABD stack for running CUDA workloads across heterogeneous GPUs.
ZLUDA provides the CUDA → ROCm/HIP translation layer for AMD GPU targets.

## Relationships & Strategic Context

- Direct relationship with **Andrzej Janik** (ZLUDA maintainer). Shared mutual ideas on direction.
- Posture: track upstream cleanly, contribute back where appropriate, maintain ABD-specific
  changes on isolated branches to keep PR formation clean.
- Test infrastructure has improved significantly under recent active maintenance.

## Branch Strategy

```mermaid
flowchart TD
    upstream["upstream/master (vosen/ZLUDA)"] --> master["master (our fork mirror)"]
    master --> abd_main["abd/main (protected, PR-only)"]
    abd_main --> abd_ari["abd/ari-team (integration)"]
    abd_ari --> feat_human["feature/ari/* (human work)"]
    abd_ari --> feat_cc["feature/ari-cc/* (Claude Code work)"]
```

- Branch protection rules on `master` and `abd/main`: PR required, no force-push.
- No review-required (solo dev currently). Add when team grows.
- Default branch on GitHub: `abd/ari-team` (most active).
- Upstream sync flow: `master` ← `upstream/master` → merge to `abd/main` → merge to `abd/<name>-team`.

## Hardware

| Machine | OS | GPU | Role |
|---|---|---|---|
| P8 (3960X) | WSL Ubuntu 24.04 + Win11 | RTX 3090 | Build/dev for non-GPU tasks. NVIDIA unused for ZLUDA. |
| T7910 (Dell) | Native Ubuntu 24.04 LTS | AMD R9700 (gfx1101) | ZLUDA build + execution + validation. Truth machine. |
| SER8 (Beelink) | TBD (Proxmox planned) | iGPU only | Future hypervisor node. Pending SSD swap. |
| Antsle | edgeLinux (currently dead) | — | Recovery pending. May be repurposed. |

Lab/home VLAN segmented but routed. SSH from home → lab works.

## Dev Workflow

- **Local dev:** RustRover (Windows on 3960X) → JetBrains Remote Development → backend on T7910.
- **Execution:** T7910 is build + run host.
- **Headless access:** SSH (terminal) + RustDesk (GUI) on T7910. RustDesk auto-starts on boot, 2FA enabled.
- **Parallel agent work (planned):** Claude Code on T7910 in its own worktree at
  `~/ABD/platform/ZLUDA_NEW-cc` on `feature/ari-cc/*` branches.

## Required Setup (machine-by-machine)

### Common
- Ubuntu 24.04 LTS (do not upgrade to interim releases)
- `build-essential git curl pkg-config libssl-dev cmake clang`
- `git-lfs` (required — ZLUDA stores `.bc` device libs via LFS)
- Rust via rustup (no version pin in repo as of v6-preview.69; stable works)
- SSH key on GitHub, with SSO authorized for `artificialbydesign` org

### After clone
- `git lfs pull` (or LLVM build fails with "git lfs stub" message)
- `git submodule update --init --recursive` (pulls vendored LLVM, multi-GB, slow)

### Linux execution host (T7910)
- ROCm 7.2.0+ installed natively (not WSL-style)
- User in `render` and `video` groups
- Verify with `rocminfo` showing the AMD GPU

## Build State

### 3960X WSL
- Reached `zluda_ml` link step. Failed as expected (no ROCm installed).
- Toolchain, LFS, submodules, LLVM compile validated.
- Not pursuing full build here — wrong machine for execution.

### T7910
- Full build clean on ROCm 7.2.0 (May 10, 2026).
- Artifacts in `target/release/`:
    - `libnvcuda.so` (85 MB) — main CUDA shim
    - `libnvml.so` — NVML shim
    - `libzluda_redirect.so` — preload helper
- Note: library named `libnvcuda.so`, not `libcuda.so`. Use LD_PRELOAD accordingly.

## Test State (T7910, May 11, 2026)

`cargo test --release` → first failing binary halts cargo (use `--no-fail-fast` for full sweep).

**`nvcuda` binary: 26 passed, 5 failed:**

Failing-as-expected (no NVIDIA hardware on T7910 — reference comparison tests):
- `library_loads_without_context_nvidia`
- `unknown_ptr_attributes_nvidia`
- `cudart_interface_fn2_creates_inactive_primary_ctx_nvidia`

Real failures, deferred (texture handling, not on ML/AI critical path):
- `texref_formats_channels_dimensions_zluda` (got garbage int instead of expected value)
- `texref_s32coord_formats_channels_dimensions_zluda` (same pattern)
- Flag to Andrzej as info. May relate to upstream `textures` / `texrefs` branches.

Other binaries (`zoc`, `inject`, `nvml`, `zluda_redirect`) not yet exercised — cargo halted.

Compile warnings noted:
- Rust 1.95 `integer_to_ptr_transmutes` lint in `zluda/src/impl/pointer.rs:177-178`
- `unused_imports` in `ptx/src/pass/mod.rs:9`
- Not actionable for us; upstream cleanup likely.

## Open Questions / Backlog

### Near-term
- Run `cargo test --release --no-fail-fast` to see full test surface.
- First actual ZLUDA-translated CUDA workload on R9700 (real demo).
- Set up Claude Code on T7910 in parallel worktree.

### Mid-term
- Containerize dev environment (Dockerfile + .devcontainer/devcontainer.json) once build is stable.
- Self-host RustDesk relay (originally planned on antsle; SER8/Proxmox is alternate).
- Decide: ABD-specific texture-test handling — skip with `#[cfg]` or leave as known failures?

### Infrastructure
- Antsle recovery: VGA/keyboard diagnose, decide revive edgeLinux vs reinstall.
- SER8 → Proxmox: SSD swap, fresh install, becomes hypervisor node.
- Tailscale or similar for off-home access (future).

## Cross-Session Practice

Claude conversations don't sync automatically across tabs or machines.
Keep this file current. At start of new Claude session, paste relevant sections as context.
For complex resumption, ask current Claude to generate a "restart context block" before closing.

## Log

### 2026-05-08
- Fork created from `vosen/ZLUDA` at tag `v6-preview.69`.
- Branch structure established.
- WSL 24.04 + Rust + git-lfs + submodules on 3960X.
- Initial naive build attempt: failed at ROCm linkage (expected on 3960X).

### 2026-05-10
- T7910 base setup, ROCm 7.2.0 install, full ZLUDA build succeeded.
- (Done in parallel Claude.ai session on T7910 — not visible in main project chat.)

### 2026-05-11
- RustDesk on T7910 (auto-start + 2FA + permanent password).
- SSH from 3960X → T7910 with key auth, cross-VLAN routing confirmed.
- JetBrains Gateway / RustRover Remote Development working (via RustRover entry point, not Gateway directly).
- First `cargo test --release` run: 26/31 pass on `nvcuda` binary; failure modes understood.
- Notes system formalized in this file.

## 2026-05-13 — Tier 1 device query: PASS on R9700 / ROCm 7.2

First successful CUDA Driver API test against ZLUDA on AMD hardware in the ABD stack.

**Environment**
- Host: dell-T7910-ari-4 (Ubuntu 24.04 native)
- GPU: AMD Radeon AI PRO R9700 (RDNA 4, **gfx1201**)
- ROCm: 7.2.0
- ZLUDA: this fork (`artificialbydesign/ZLUDA_NEW`), `target/release/libnvcuda.so` linked against `libamdhip64.so.7`
- Test harness: [`artificialbydesign/zluda-tests`](https://github.com/artificialbydesign/zluda-tests) — sibling repo, tier1_device_query
- Link mode: ZLUDA-direct (rpath to `target/release`, `-lnvcuda`). System-link mode (`-lcuda`) deferred — no NVIDIA driver on AMD-only nodes is the realistic state.

**Tier 1 results (Driver API surface, no kernels)**

| Check | Value |
|---|---|
| `cuInit(0)` | OK |
| `cuDriverGetVersion` | 13000 (CUDA 13.0 advertised) |
| Device count | 1 |
| Device name | "AMD Radeon AI PRO R9700 [ZLUDA]" |
| Total memory | 31.86 GiB |
| **Compute capability** | **8.8** (ZLUDA-chosen, not a real NVIDIA SM) |
| Multiprocessor count | 32 |
| Warp size | 32 (wave32, correct for RDNA 4) |
| Memory bus width | 256 bit |
| Max threads/block | 1024 |
| `cuCtxCreate` / `cuMemGetInfo` / `cuCtxDestroy` | All OK; 31.65 / 31.86 GiB free at context create |

Full log: `zluda-tests/results/20260513-110649-dell-T7910-ari-4-tier1.log`

**Corrections folded in from this session**
- R9700 is **gfx1201** (RDNA 4), not gfx1101 (which is RDNA 3 / Navi 32). Earlier handoff notes had this wrong. Any build flags, env vars (`AMDGPU_TARGETS`, `PYTORCH_ROCM_ARCH`, `HCC_AMDGPU_TARGET`), or CMake target lists referencing gfx1101 need to be gfx1201 for this hardware.
- Upstream ZLUDA now officially supports ROCm 7 (merged Dec 2025, shipped in preview.34). Single build can target ROCm 6 and 7 — only two ABI breaks between them, neither used by ZLUDA.

**Known issues surfaced, deferred to tier2**
- `ZLUDA_NEW/compiler/src/main.rs:14` has `DEFAULT_ARCH = "gfx1100"`. Doesn't affect tier1 (no kernel compilation), but will need override (env var, CLI flag, or source change) before tier2 vectorAdd, or kernels will silently target the wrong ISA.
- `libnvcuda.so` has no SONAME set. Direct-link mode handles this fine; if we ever need system-link mode on an AMD node, we'll need a symlink or build-flag fix upstream.
- CC=8.8 is not a real NVIDIA SM value. Tier2 `nvcc` invocations will need to target an actual SM (likely `sm_86` or `sm_89`) and let ZLUDA translate from there. PTX targeting `sm_88` would confuse `nvcc` itself.

**Next**
- Tier 2: vectorAdd kernel — first exercise of the compiler/translation path. Will determine real-world status of the gfx1100 default.

