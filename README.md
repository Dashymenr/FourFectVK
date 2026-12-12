# FourFectVK — PanVK-G57

### Native Vulkan Driver Development for Mali-G57 MP6 · Valhall Gen 1 · Job Manager · Backported to KBase UAPI 11.21

> **An experimental PanVK repository focused on performance optimization, compatibility, and hardware efficiency for ARM Mali-G57 devices running legacy KBase kernel interfaces.**

---

## Table of Contents

- [Overview](#overview)
- [Target Hardware](#target-hardware)
- [Backport Engineering & Patch History](#backport-engineering--patch-history)
- [Current Status — Phase 1 r3](#current-status--phase-1-r3)
  - [Phase 1 r3 Optimization Switches (8 New)](#phase-1-r3-optimization-switches-8-new)
  - [Phase 1 r2 Retained Switches (7 Core)](#phase-1-r2-retained-switches-7-core)
  - [Key Benchmark Highlights](#key-benchmark-highlights)
- [Quick Start & Usage](#quick-start--usage)
- [Development Roadmap](#development-roadmap)
- [Architecture & Kernel Integration](#architecture--kernel-integration)
- [Engineering & Validation Methodology](#engineering--validation-methodology)
- [Known Limitations & Disclaimer](#known-limitations--disclaimer)
- [Credits & Attribution](#credits--attribution)

---

## Overview

**FourFectVK** is an independent PanVK development repository targeting the **ARM Mali-G57 MP6** GPU found in the **Huawei Kirin 820** platform.

Unlike upstream PanVK—which expects modern kernel interfaces—FourFectVK was built directly against the **Huawei Nova 7 SE kernel source code**, backporting the upstream driver down to **Mali KBase UAPI 11.21** so modern Valhall Vulkan development can run natively on Android 10 / legacy KBase environments.

Rather than stopping at basic Vulkan bring-up, FourFectVK emphasizes continuous source-level engineering, systematic bottleneck investigation, and measurable optimization. Its long-term goal is to deliver a Mali Vulkan driver that matches—and eventually exceeds—the performance and hardware efficiency of the original Huawei vendor driver across real-world workloads.

### Core Objectives

1. **Performance:** Reduce unnecessary CPU and GPU work, memory overhead, synchronization costs, and execution inefficiencies.
2. **Compatibility:** Expand Vulkan functionality and application support on older KBase interfaces while preserving rendering correctness.
3. **Hardware Efficiency:** Improve frame pacing, sustained performance, resource utilization, and performance per watt.

---

## Target Hardware

| Component | Specification |
| :--- | :--- |
| **Device** | Huawei Nova 7 SE |
| **SoC** | Huawei Kirin 820 |
| **GPU** | ARM Mali-G57 MP6 |
| **GPU Architecture** | Valhall Gen 1 |
| **Mesa Architecture Bucket** | `v9` |
| **GPU Frontend** | Job Manager (JM) |
| **Reported GPU ID** | `0x90800011` |
| **Android Version** | Android 10 |
| **Kernel Interface** | Mali KBase (Huawei Nova 7 SE kernel source) |
| **KBase UAPI** | `11.21` (backported from upstream) |
| **Build Environment** | Rootless Termux |

> **Hardware & UAPI Boundary:** The Mali-G57 MP6 on the Huawei Kirin 820 (`KBase UAPI 11.21`) is the sole validated target. While backporting down to `11.21` provides a strong baseline for older Mali devices, **compatibility with KBase UAPI versions lower than `11.21` is not claimed or guaranteed**, and other Mali GPUs remain unvalidated.

---

## Backport Engineering & Patch History

Bringing modern PanVK down to a legacy Android 10 / KBase `11.21` kernel required significant upfront adaptation:

- **KBase UAPI 11.21 Backport:** Built directly from the Huawei Nova 7 SE kernel source, adapting upstream PanVK memory allocation, job submission, property queries, and fence synchronization down to the `11.21` kernel interface.
- **Bring-Up Patch Series (~100–200 Patches):** The repository currently sits on top of roughly **100–200 initial bring-up and backport patches**. Much of this early series consists of exploratory changes and bring-up noise needed just to get the driver compiling and running on `11.21`.
- **Scheduled Phase 5 Patch Recovery & Audit:** Rather than leaving the tree cluttered permanently, every genuinely significant patch from that initial 100–200 patch stack will be systematically isolated, recovered, and cleaned up as part of **Phase 5 completion**.

---

## Current Status — Phase 1 r3

<details open>
<summary><strong>Repository & Build Status (Click to collapse)</strong></summary>

- **Current Phase:** Phase 1 — Foundational Efficiency Optimization
- **Latest Milestone:** `Phase 1 r3` (Commit `c10c43b`)
- **Total Configurable Switches:** 15 (`7` from r2 + `7` targeted in r3 + `1` experimental pass-merging switch)
- **Default State:** All 15 switches are **disabled (`0`)** by default for conservative behavior and isolated A/B evaluation
- **Validation Status:** Native operation microbenchmarks, GPU readback checks, and headless presentation cycles completed; comprehensive installed-game FPS benchmarking remains outstanding

</details>

Phase 1 focuses on eliminating CPU-side driver overhead and redundant bookkeeping on top of the KBase UAPI `11.21` backport. Revision **r3** consolidates the seven foundational switches from **r2** and introduces eight new optimization switches.

### Phase 1 r3 Optimization Switches (8 New)

| Optimization | Environment Variable | Purpose & Status |
| :--- | :--- | :--- |
| **Descriptor Layout Direct Indexing** | `PANVK_LAYOUT_DIRECT_INDEX=1` | Directly constructs binding-indexed representations for dense descriptor layouts. |
| **Descriptor Layout Hash Batching** | `PANVK_LAYOUT_HASH_BATCH=1` | Batches descriptor-layout hash updates (`v2` avoids earlier stack-frame overhead; *experimental*). |
| **Empty Descriptor Initialization** | `PANVK_DESCRIPTOR_INIT_SKIP_EMPTY=1` | Skips unnecessary initializer scans for sparse descriptor sets with mostly unused bindings. |
| **Legacy Format Query Cache** | `PANVK_LEGACY_FORMAT_CACHE=1` | Caches and reuses results from repeated legacy Vulkan format queries. |
| **Image Modifier Early Rejection** | `PANVK_IMAGE_MOD_EARLY_REJECT=1` | Rejects unsupported image-modifier paths early during image creation. |
| **Legacy Barrier Fast Path** | `PANVK_LEGACY_BARRIER_FAST=1` | Reduces CPU recording overhead on legacy barrier paths. |
| **TLS Best-Fit Allocation** | `PANVK_TLS_BEST_FIT=1` | Favors reusing suitable existing TLS allocations (*experimental; latency impact inconclusive*). |
| **Dynamic-Rendering Pass Merging** | `PANVK_MERGE_PASSES=1` | Merges compatible dynamic-rendering passes (*experimental; validated on empty passes only*). |

### Phase 1 r2 Retained Switches (7 Core)

| Optimization | Environment Variable | Purpose |
| :--- | :--- | :--- |
| **Format Sampler Capability** | `PANVK_FORMAT_SAMPLER_CAPS=1` | Reduces repeated format-capability query overhead. |
| **Descriptor Allocation Hint** | `PANVK_DESCRIPTOR_POOL_ALLOC_HINT=1` | Improves free-slot discovery during descriptor allocation. |
| **Empty Pool Return** | `PANVK_POOL_SKIP_EMPTY_RETURN=1` | Skips unnecessary command-pool cleanup bookkeeping when returning empty buffers. |
| **Descriptor Live-Slot Scanning** | `PANVK_DESCRIPTOR_POOL_LIVE_SCAN=1` | Scans allocated slots instead of traversing the entire descriptor pool on reset. |
| **Descriptor Trim Clearing** | `PANVK_DESCRIPTOR_POOL_TRIM_CLEAR=1` | Avoids unnecessary dynamic-offset clearing for static descriptor sets. |
| **Descriptor Free Cursor** | `PANVK_DESCRIPTOR_POOL_FREE_CURSOR=1` | Optimizes repeated descriptor-set freeing operations. |
| **Expired KBase Fence Wait** | `PANVK_KBASE_SKIP_EXPIRED_WAIT=1` | Skips unnecessary condition-variable waits when polling already-expired fences. |

### Key Benchmark Highlights

The following results summarize isolated native driver measurements across **Phase 1 r2** and **Phase 1 r3** (`OFF` vs. `ON`):

| Driver Operation / Workload | Baseline (`OFF`) | Optimized (`ON`) | Improvement | Milestone |
| :--- | ---: | ---: | ---: | :---: |
| **Empty Descriptor Init** (1,023 bindings, 2 active) | 2,400.9 ns/set | 48.4 ns/set | **98.0% faster** *(beats Huawei ref: 57.7 ns)* | `r3` |
| **Legacy Format Query Replay** (61,111 warm queries) | 4.652 ms | 0.716 ms | **84.6% faster** *(beats Huawei ref: 0.830 ms)* | `r3` |
| **Descriptor Layout Hash Batching** (sparse layouts) | — | — | **54–62% lower cost** *(targeted path)* | `r3` |
| **Dynamic-Rendering Pass Merging** (512 empty pairs) | 538.9 µs | 285.4 µs | **47.0% lower overhead** *(empty fixture)* | `r3` |
| **Image Modifier Early Rejection** (32 1-mip textures) | 62,630 ns | 48,568 ns | **22.5% faster** | `r3` |
| **Descriptor Layout Direct Indexing** (16 ordered bindings) | 4,919.2 ns | 3,886.5 ns | **21.0% faster** | `r3` |
| **Expired KBase Fence Polling** | 63.28 µs | 0.37 µs | **99.4% lower latency** | `r2` |
| **Format-Query Replay** (61,111 queries) | 35.17 ms | 6.72 ms | **80.9% faster** | `r2` |
| **Descriptor Freeing** (256 scattered sets) | 227.70 µs | 89.58 µs | **60.6% faster** | `r2` |
| **Descriptor Allocation** (4,096 sets) | 504.32 µs | 241.79 µs | **52.1% faster** | `r2` |
| **Command-Pool Reset** | 1.69 µs | 1.15 µs | **32.0% faster** | `r2` |

> **Important Context:** All figures above are **isolated driver microbenchmarks**, not real-world game FPS gains. Real-world impact depends on whether an application frequently hits these exact driver paths. Full per-workload tables, paired consistency counts (`8/8`), and caveats are documented in the [GitHub Releases](../../releases) tab.

---

## Quick Start & Usage

1. **Get a Build:** Download the latest prebuilt archive from the [Releases](../../releases) tab (`Phase 1 r3` or `PanVK-G57-phase1-r2.zip`) and verify its SHA-256 checksum, or build directly from source in a rootless Termux environment.
2. **Load in Winlator / Wrapper:** Extract the Vulkan ICD library (`.so`) and select it as your custom Vulkan driver in Winlator (or point `VK_ICD_FILENAMES` to the driver JSON in a native Linux/Termux environment).
3. **Enable Optimization Switches (Optional):** Because all 15 optimization flags default to `0`, pass the desired environment variables before launching your workload.

### Recommended Baseline Environment Variables

For initial workload evaluation (such as *Max Payne 2* under Winlator), start with the proven non-experimental CPU overhead flags:

```bash
export PANVK_FORMAT_SAMPLER_CAPS=1
export PANVK_DESCRIPTOR_POOL_ALLOC_HINT=1
export PANVK_POOL_SKIP_EMPTY_RETURN=1
export PANVK_LEGACY_FORMAT_CACHE=1
export PANVK_DESCRIPTOR_INIT_SKIP_EMPTY=1
export PANVK_KBASE_SKIP_EXPIRED_WAIT=1
```

*(Avoid enabling experimental flags like `PANVK_MERGE_PASSES=1`, `PANVK_TLS_BEST_FIT=1`, or `PANVK_LAYOUT_HASH_BATCH=1` unless you are actively benchmarking isolated regressions.)*

---

## Development Roadmap

FourFectVK follows a structured five-phase engineering roadmap. Incremental revisions (`r1`, `r2`, `r3`, ...) track progress within a phase; advancing to the next phase requires verified milestones and documented validation.

| Phase | Title | Status | Core Focus |
| :---: | :--- | :---: | :--- |
| **Phase 1** | **Foundational Efficiency Optimization** | **In Progress** (`r3`) | Eliminate obvious CPU overhead in format queries, descriptor pools, command pools, barriers, and KBase fence waits on top of the UAPI `11.21` backport. |
| **Phase 2** | **Performance Bottleneck Investigation** | Planned | Profile real workloads across KBase job submission, JM scheduling, shader compilation, memory bandwidth, tiler behavior, and swapchain sync. |
| **Phase 3** | **Bottleneck Elimination** | Planned | Resolve the verified bottlenecks identified in Phase 2 against known-good baselines; revert any change that causes regressions. |
| **Phase 4** | **Adaptive Optimization** | Planned | Introduce workload-aware runtime heuristics, dynamic resource management, and device-specific optimization profiles. |
| **Phase 5** | **Real-World Parity & Patch Audit** | Planned | Achieve performance/thermal parity with the Huawei vendor driver across real games, and audit/recover all significant patches from the ~100–200 initial bring-up series. |

### Long-Term Goal — Vendor Driver Superiority

Once the five-phase roadmap is complete on the Kirin 820, FourFectVK aims to **exceed the original vendor driver** in sustained FPS, frame-time consistency, CPU efficiency, memory footprint, and performance per watt—while expanding cleanly to additional legacy-KBase Mali devices.

---

## Architecture & Kernel Integration

- **GPU Architecture (`Valhall Gen 1` / `JM`):** Targets the Mali-G57 MP6 (`0x90800011`, Mesa `v9`), which uses ARM's Job Manager (JM) execution model rather than newer CSF interfaces.
- **Mali KBase UAPI `11.21` Backport:** Built against the Huawei Nova 7 SE kernel source (`KBase UAPI 11.21`). All userspace memory allocation, job submission, synchronization, and power-management paths are tailored to remain strictly compatible with UAPI `11.21` without relying on newer kernel ioctls.
- **Multi-Device Expansion Strategy:** Future support for other legacy Mali devices will use a shared optimization core paired with explicit kernel UAPI checks and graceful fallbacks. Kernels exposing UAPI versions below `11.21` are not guaranteed to work without additional backporting.

---

## Engineering & Validation Methodology

FourFectVK enforces strict evidence-based development. Every modification must pass through a nine-step validation pipeline before retention:

1. **Identify** a measurable inefficiency or compatibility gap.
2. **Investigate** the upstream Mesa/PanVK and KBase source paths.
3. **Baseline** the current behavior with reproducible measurements.
4. **Isolate** the change behind an opt-in environment variable.
5. **Compile** cleanly in the target rootless Termux environment.
6. **Verify Correctness** via shader/guard checks, GPU texture/texel readbacks, and headless presentation cycles.
7. **Compare** paired runs (`OFF` vs. `ON`) against the previous revision.
8. **Validate on Hardware** using the physical Kirin 820 target device.
9. **Retain or Revert** strictly based on measured evidence.

### Release Cadence & Retention

- **Official Releases:** Targeted approximately every **12 days**, containing verified changes, checksums, and documented limitations.
- **Developer Backups:** Clearly labeled experimental snapshots uploaded only when external constraints (e.g., connectivity or development credit limits) interrupt a normal cycle.
- **Build Retention:** Prior known-good releases remain archived for regression bisection and baseline comparisons.

---

## Known Limitations & Disclaimer

- **Experimental Repository Status:** FourFectVK is an experimental driver repository and does **not** claim full Vulkan conformance or universal application compatibility.
- **Microbenchmarks vs. Real Gameplay:** Current Phase 1 benchmarks measure isolated driver operations and offscreen/headless execution; comprehensive installed-game FPS validation is still pending.
- **Unfiltered Bring-Up Patch Series:** The repository currently sits atop ~100–200 noisy bring-up and backport patches; full patch isolation and recovery of the genuinely significant patches are scheduled for Phase 5.
- **Hardware & KBase UAPI Floor:** Built on the Huawei Nova 7 SE kernel source (`KBase UAPI 11.21`). Compatibility or performance gains are not guaranteed on other Mali GPUs or kernels exposing UAPI versions lower than `11.21`.

---

## Credits & Attribution

FourFectVK builds directly upon the foundational engineering of the **Mesa**, **Panfrost**, and **PanVK** communities. All upstream authorship, copyright notices, and open-source licensing terms are preserved.y overhead.
- Better performance per watt.
- More efficient resource management.

Superiority must be demonstrated through repeatable benchmarks and real application testing.

The goal is not simply to maximize benchmark scores. It is to make better use of the available hardware while maintaining rendering correctness, compatibility, and stability.

---

# Architecture and Kernel Integration

## Mali-G57 — Valhall Gen 1

FourFectVK targets the Mali-G57 MP6, based on ARM's Valhall Gen 1 architecture and using the Job Manager (JM) execution model.

The GPU architecture and kernel interface are central considerations in driver development.

Hardware capabilities, KBase behavior, memory management, job submission, synchronization, and power-management integration can all influence the performance and compatibility of the implementation.

Optimization work must account for the actual behavior of the target hardware rather than assuming that mechanisms used by other Mali architectures apply identically.

## Mali KBase

The target platform uses the Mali KBase kernel-driver interface and exposes KBase UAPI 11.38.

Kernel-dependent functionality requires particular attention because userspace driver behavior can depend on the interface and implementation provided by the device kernel.

Relevant areas include:

- GPU memory allocation.
- Memory mapping.
- Job submission.
- Synchronization.
- Fence handling.
- GPU properties.
- Runtime power management.
- Kernel-side scheduling behavior.

FourFectVK's optimizations must preserve compatibility with the target kernel and avoid unsupported assumptions about other KBase implementations.

## Future Multi-Device Compatibility

A long-term objective is to expand FourFectVK beyond its original Kirin 820 target.

The intended direction is a shared optimization core with device-specific compatibility adaptations where necessary.

Potential compatibility work includes:

- KBase interface adaptation.
- GPU identification and property handling.
- Kernel-version compatibility.
- Hardware-specific scheduling behavior.
- Device-specific memory management.
- Optional optimization feature detection.
- Graceful fallback when a kernel lacks required functionality.

A newer kernel is not automatically compatible with every older kernel implementation. Vendor modifications and KBase interface differences must still be evaluated.

Community-provided kernel source code and hardware information may help establish compatibility with additional devices.

**No additional Mali GPU is considered validated solely because it shares the Valhall architecture.**

---

# Performance Investigation

Functional Vulkan support and high application performance are separate engineering challenges.

A driver may correctly execute Vulkan commands while still performing significantly worse than a vendor implementation.

FourFectVK therefore evaluates four distinct areas:

1. **Functional correctness:** Whether the driver performs the requested operations correctly.
2. **Driver execution efficiency:** How much CPU, GPU, memory, and synchronization overhead the implementation introduces.
3. **Application performance:** How the driver performs in actual applications and games.
4. **Sustained hardware efficiency:** How consistently the device performs under prolonged workloads, including thermal and power constraints.

Microbenchmarks are useful for identifying improvements in individual operations, but they cannot independently establish real-world performance gains.

Application-level testing is required to determine whether an optimization meaningfully improves the overall workload.

---

# Release and Revision Strategy

FourFectVK uses incremental revisions within larger development phases.

Example revision sequence:

```text
Phase 1 r1
Phase 1 r2
Phase 1 r3
Phase 1 r4
Phase 2 r1
```

A revision number identifies development progress within a phase. It does not independently indicate that the phase has been completed.

## Release cadence

The intended target is approximately **one official release every 12 days**.

This is a development target, not a requirement to publish an unverified build.

## Official releases

Official releases should contain tested and documented improvements.

Each release should identify:

- The development phase and revision.
- Included optimizations and changes.
- Build configuration.
- Relevant validation results.
- Known limitations.
- Build identification and checksums where available.

## Developer backups

A developer backup may be uploaded when unexpected circumstances prevent completion of the normal release cycle.

Examples include:

- Exhausted development credits.
- Internet interruptions.
- Infrastructure problems.
- Unexpected development interruptions.

Developer backups must be clearly labeled as experimental and must not be confused with official releases.

## Build retention

Previous known-good releases should remain available for rollback, regression investigation, and performance comparison.

---

# Testing and Validation Policy

FourFectVK prioritizes reproducible evidence over unverified performance claims.

Development changes should follow this process:

1. Identify a potential inefficiency or compatibility problem.
2. Investigate the relevant source implementation.
3. Establish a measurable baseline.
4. Implement an isolated modification.
5. Build the modified driver.
6. Run relevant correctness tests.
7. Compare performance against the previous revision.
8. Test on the actual target hardware.
9. Retain or revert the modification based on the results.

A successful compilation does not establish runtime correctness.

Passing an isolated benchmark does not establish improved application performance.

Passing selected Vulkan tests does not establish complete Vulkan conformance.

Likewise, a performance improvement on one device or workload should not automatically be generalized to other Mali GPUs or applications.

---

# Known Limitations

The following limitations apply to the current documented development status:

- Phase 1 r2 has not completed comprehensive installed-game performance validation.
- The reported benchmark improvements are isolated driver-operation measurements.
- Full Vulkan conformance has not been established.
- Performance parity with the original vendor driver has not been established.
- Driver superiority has not been established.
- Additional Mali GPU models have not been validated.
- Kernel compatibility beyond the documented target environment remains to be tested.

These are known development boundaries, not claims that the corresponding goals are impossible.

They will be addressed through the roadmap and additional hardware validation.

---

# Credits and Prior Work

FourFectVK builds upon the work of the wider Mesa, Panfrost, and PanVK development communities.

The project acknowledges the foundational contributions of upstream Mesa and the developers whose research, implementations, and patches made further PanVK development possible.

Where code or patches are derived from other projects, their original authorship, licensing terms, and applicable attribution requirements must be preserved.

FourFectVK maintains its own development direction, optimization work, testing process, and release history.

---

# Project Disclaimer

FourFectVK is an experimental graphics-driver development project.

It is not currently presented as a fully Vulkan-conformant implementation.

Hardware validation and performance measurements apply only to the specific hardware, software configuration, and testing conditions documented.

Compatibility and performance must not be assumed across other Mali GPUs or Android devices without independent validation.

The project does not claim universal application compatibility or guaranteed performance improvements.

---

# Project Objective

**FourFectVK aims to develop a highly optimized, efficient, and compatible PanVK implementation for Mali hardware through systematic source-level engineering, measurable performance improvements, and progressive hardware support.**

The immediate priority is to complete the five-phase optimization and validation roadmap on the Kirin 820 before expanding toward broader device compatibility and the long-term goal of exceeding the original vendor driver in measurable performance and efficiency.
