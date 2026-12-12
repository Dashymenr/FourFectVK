# FourFectVK — PanVK-G57

### Native Vulkan Driver Development for Mali-G57 MP6 · Valhall Gen 1 · Job Manager · Backported to KBase UAPI 11.21

**An experimental PanVK development project focused on performance optimization, compatibility, and hardware efficiency for ARM Mali-G57 devices running older KBase interfaces.**

---

## Overview

**FourFectVK** is an independent PanVK development project targeting the ARM Mali-G57 MP6 GPU found in the Huawei Kirin 820 platform.

A core engineering milestone of this repository is **backporting upstream PanVK down to Mali KBase UAPI 11.21** using the Huawei Nova 7 SE kernel source code. While upstream PanVK typically expects newer kernel interfaces, FourFectVK brings modern Valhall Vulkan driver development to older Android 10 / KBase 11.21 environments.

Rather than focusing exclusively on enabling Vulkan functionality, FourFectVK emphasizes continued source-level engineering, systematic bottleneck investigation, and measurable optimization.

Its long-term objective is to develop a highly optimized Mali Vulkan implementation that can match—and potentially exceed—the performance and efficiency of the original vendor driver across representative workloads.

### Target Hardware

| Component | Specification |
|---|---|
| Device | Huawei Nova 7 SE |
| SoC | Huawei Kirin 820 |
| GPU | ARM Mali-G57 MP6 |
| GPU architecture | Valhall Gen 1 |
| Mesa architecture bucket | v9 |
| GPU frontend | Job Manager (JM) |
| Reported GPU ID | `0x90800011` |
| Android version | Android 10 |
| Kernel interface | Mali KBase (Nova 7 SE kernel source) |
| KBase UAPI | 11.21 (backported from upstream) |
| Development environment | Rootless Termux |

**Primary target:** Mali-G57 MP6 on the Huawei Kirin 820 (KBase UAPI 11.21).

Other Mali devices—especially those stuck on older KBase UAPI versions—are potential future compatibility targets. They are not considered supported or validated unless independently tested.

---

## Project Direction

FourFectVK is built around three primary engineering objectives:

1. **Performance:** Reduce unnecessary CPU and GPU work, memory overhead, synchronization costs, and execution inefficiencies.
2. **Compatibility:** Expand Vulkan functionality and application compatibility on older KBase interfaces while preserving rendering correctness.
3. **Hardware efficiency:** Improve frame pacing, sustained performance, resource utilization, and performance per watt.

Development follows a staged approach based on source investigation, measurable bottlenecks, isolated modifications, and regression testing.

The project avoids treating speculative optimizations as established improvements. Changes should be supported by relevant measurements and correctness checks before being retained.

---

# Current Development Status

## FourFectVK Phase 1 r2

<details>
<summary><strong>Development status</strong></summary>

- Current phase: Phase 1 — Foundational Efficiency Optimization
- Current revision: r2
- Optimization switches: 7
- Default configuration: All seven switches disabled
- Validation: Offscreen and targeted driver-operation testing
- Comprehensive installed-game performance validation: Outstanding

</details>

Phase 1 focuses on foundational driver efficiency improvements on top of the KBase UAPI 11.21 backport.

Revision r2 introduces seven optional optimization switches targeting CPU-side overhead, descriptor management, format queries, command-pool bookkeeping, and KBase fence handling.

These changes are intended to reduce unnecessary driver work without changing the expected rendering behavior.

### Phase 1 r2 optimizations

| Optimization | Environment variable | Purpose |
|---|---|---|
| Format sampler capability optimization | `PANVK_FORMAT_SAMPLER_CAPS=1` | Reduces repeated format-capability query overhead. |
| Descriptor allocation hint | `PANVK_DESCRIPTOR_POOL_ALLOC_HINT=1` | Improves descriptor allocation slot selection. |
| Empty pool return optimization | `PANVK_POOL_SKIP_EMPTY_RETURN=1` | Avoids unnecessary bookkeeping when returning empty buffers. |
| Descriptor live-slot scanning | `PANVK_DESCRIPTOR_POOL_LIVE_SCAN=1` | Optimizes descriptor-pool reset handling. |
| Descriptor trim clearing | `PANVK_DESCRIPTOR_POOL_TRIM_CLEAR=1` | Avoids unnecessary dynamic-offset clearing for static descriptor sets. |
| Descriptor free cursor | `PANVK_DESCRIPTOR_POOL_FREE_CURSOR=1` | Optimizes descriptor-freeing operations. |
| Expired KBase fence wait optimization | `PANVK_KBASE_SKIP_EXPIRED_WAIT=1` | Avoids unnecessary waits when polling already-expired fences. |

**All seven switches are disabled by default.**

Each optimization can be enabled independently, allowing controlled comparisons and helping identify which changes benefit a particular workload.

### Phase 1 benchmark results

The following measurements demonstrate improvements in specific, isolated driver operations.

| Workload | Before | Optimized | Improvement |
|---|---:|---:|---:|
| Format-query replay (61,111 queries) | 35.17 ms | 6.72 ms | 80.9% faster |
| Image-format queries (1,482 queries) | 0.628 ms | 0.274 ms | 56.4% faster |
| Descriptor allocation (4,096 sets) | 504.32 µs | 241.79 µs | 52.1% faster |
| Descriptor freeing (256 scattered sets) | 227.70 µs | 89.58 µs | 60.6% faster |
| Expired fence polling | 63.28 µs | 0.37 µs | 99.4% lower latency |
| Command-pool reset | 1.69 µs | 1.15 µs | 32.0% faster |

These are **microbenchmark results**, not overall game-FPS improvements.

Their impact on real applications depends on how frequently the corresponding operations occur and whether they represent meaningful bottlenecks in the tested workload.

### Phase 1 validation

The r2 development build has undergone the following targeted checks:

- Image-format query comparisons.
- GPU texture and texel readback checks.
- Descriptor allocation and GPU readback validation.
- Fence correctness checks.
- Testing with all seven optimization switches enabled.
- 120 headless presentation cycles per configuration through the Winlator wrapper.

The current validation establishes progress on isolated driver operations and offscreen execution.

Comprehensive installed-game performance testing on the target device remains outstanding.

### Build identification

| Field | Value |
|---|---|
| Artifact | `PanVK-G57-phase1-r2.zip` |
| SHA-256 | `e0925fd004565e6a3757c480c84163d9c2172f972ed3efda102e966701de5b3d` |

---

# Development Roadmap

FourFectVK follows five major development phases.

Each phase represents a substantial engineering milestone. Revisions such as r2, r3, and r4 represent incremental development within a phase.

A new revision does not automatically mean that the next phase has begun. Phase completion depends on implementation progress, validation, and documented results.

## Phase 1 — Foundational Efficiency Optimization

**Status: In development**

**Objective:** Reduce unnecessary driver overhead and establish a more efficient foundation on the KBase UAPI 11.21 backport.

Areas of development:

- Format-capability query optimization.
- Descriptor allocation and freeing.
- Command-pool management.
- Fence and synchronization overhead.
- CPU-side bookkeeping.
- Memory-management efficiency.
- Reduction of unnecessary driver operations.

The priority is to improve the efficiency of existing functionality before introducing more aggressive performance changes.

## Phase 2 — Performance Bottleneck Investigation

**Status: Planned**

**Objective:** Identify where FourFectVK loses performance under actual workloads.

Investigation areas:

- KBase job-submission overhead.
- GPU scheduling and job dependencies.
- Job Manager execution behavior.
- Synchronization and fence waits.
- Shader execution and compiler efficiency.
- Memory allocation and bandwidth.
- Cache coherency and memory transfers.
- Render-pass and tiler behavior.
- Texture-sampling overhead.
- Command-buffer recording.
- CPU-side driver overhead.
- Swapchain and presentation synchronization.

The goal is to identify the subsystems that actually limit performance instead of assuming a particular component is responsible.

## Phase 3 — Bottleneck Elimination

**Status: Planned**

**Objective:** Address the bottlenecks identified during Phase 2.

Potential development areas:

- Removing unnecessary synchronization.
- Improving job-submission efficiency.
- Reducing CPU overhead.
- Improving GPU workload utilization.
- Optimizing memory access and allocation.
- Reducing unnecessary rendering work.
- Improving shader execution efficiency.
- Resolving verified scheduling and execution inefficiencies.

Each modification should be evaluated against a known-good baseline. Changes that introduce regressions or fail to demonstrate a meaningful benefit should be reconsidered or reverted.

## Phase 4 — Adaptive Optimization

**Status: Planned**

**Objective:** Develop workload-aware optimization mechanisms.

Potential areas:

- Adaptive memory allocation.
- Workload-dependent scheduling decisions.
- Dynamic resource management.
- GPU workload optimization.
- Runtime performance decisions.
- Device-specific optimization profiles.

The intention is to move beyond fixed optimization settings where workload-dependent decisions can provide a measurable advantage.

Adaptive mechanisms must also account for correctness, stability, and the overhead of making runtime decisions.

## Phase 5 — Real-World Performance Parity & Patch Audit

**Status: Planned**

**Objective:** Establish performance parity with the original vendor driver across representative real-world workloads and audit the initial backport patch series.

Testing and cleanup priorities:

- **Initial patch recovery & audit:** Review the ~100–200 initial bring-up and backport patches (much of which consists of exploratory or noisy changes) to isolate, clean up, and preserve every genuinely significant patch.
- Actual game performance and sustained FPS.
- Frame-time consistency, stuttering, and frame pacing.
- CPU and GPU utilization.
- Memory efficiency and thermal behavior.
- Compatibility and rendering correctness.

Comparisons must use equivalent rendering configurations, workloads, and testing conditions.

Matching the vendor driver in one application is not sufficient to establish overall performance parity.

---

# Long-Term Objective — Vendor Driver Superiority

After the five development phases, FourFectVK can pursue a more ambitious objective:

**Exceeding the original vendor driver in measurable performance and hardware efficiency.**

Potential comparison areas include:

- Higher sustained frame rates.
- Lower frame times.
- Reduced stuttering.
- Better CPU efficiency.
- Improved GPU workload utilization.
- Lower memory overhead.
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

## Mali KBase (UAPI 11.21 Backport)

The target platform uses the Mali KBase kernel-driver interface built from the **Huawei Nova 7 SE kernel source code**, which exposes **KBase UAPI 11.21**.

Because upstream PanVK targets newer KBase UAPI revisions, FourFectVK backports the driver down to **11.21** to run natively on this kernel baseline.

Kernel-dependent functionality requires particular attention because userspace driver behavior depends directly on the interface and implementation provided by the device kernel.

Relevant areas include:

- GPU memory allocation and mapping.
- Job submission and kernel-side scheduling behavior.
- Synchronization and fence handling.
- GPU properties and runtime power management.

FourFectVK's optimizations preserve compatibility with the UAPI 11.21 target kernel without making unsupported assumptions about newer KBase implementations.

## Future Multi-Device Compatibility

A long-term objective is to expand FourFectVK beyond its original Kirin 820 target.

The intended direction is a shared optimization core with device-specific compatibility adaptations where necessary.

Because the driver is already backported to KBase UAPI 11.21, it provides a strong starting point for other older Mali devices running legacy Android kernels—though compatibility with UAPI versions lower than 11.21 is not guaranteed or claimed.

Potential compatibility work includes:

- KBase interface adaptation across UAPI revisions.
- GPU identification and property handling.
- Kernel-version compatibility and graceful fallback when a kernel lacks required functionality.
- Hardware-specific scheduling behavior and device-specific memory management.

A newer kernel is not automatically compatible with every older kernel implementation, and an older UAPI version (such as `< 11.21`) may lack critical ioctls or behaviors required by the driver.

Community-provided kernel source code and hardware information may help establish compatibility with additional devices.

**No additional Mali GPU or KBase UAPI version is considered validated solely because it shares the Valhall architecture.**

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

- **Unfiltered initial patch base:** The repository currently sits on top of ~100–200 initial bring-up and backport patches that contain substantial noise; isolating and recovering the genuinely significant patches is scheduled for Phase 5 completion.
- **KBase UAPI floor:** The driver is backported specifically to KBase UAPI 11.21 (via the Huawei Nova 7 SE kernel source) and is not guaranteed to run on kernels exposing UAPI versions lower than 11.21.
- Phase 1 r2 has not completed comprehensive installed-game performance validation.
- The reported benchmark improvements are isolated driver-operation measurements.
- Full Vulkan conformance has not been established.
- Performance parity with the original vendor driver has not been established.
- Driver superiority has not been established.
- Additional Mali GPU models have not been validated.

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

Compatibility and performance must not be assumed across other Mali GPUs, Android devices, or lower KBase UAPI versions without independent validation.

The project does not claim universal application compatibility or guaranteed performance improvements.

---

# Project Objective

**FourFectVK aims to develop a highly optimized, efficient, and compatible PanVK implementation for Mali hardware—starting with KBase UAPI 11.21 devices—through systematic source-level engineering, measurable performance improvements, and progressive hardware support.**

The immediate priority is to complete the five-phase optimization and validation roadmap on the Kirin 820 before expanding toward broader device compatibility and the long-term goal of exceeding the original vendor driver in measurable performance and efficiency.y overhead.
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
