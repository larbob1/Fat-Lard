# Phase 0 performance feasibility

**Verdict: UNPROVEN on the reference hardware.** No run demonstrated sustained 60 genuinely rendered FPS at fixed native 1920×1080 with Series S fidelity and correct simulation, while staying within 6 GB VRAM and 10 GB runtime RAM. These findings block acceptance of the tested paths. They do not establish a hardware-wide lower bound.

## Reference system

CachyOS, Ryzen 7 3700X (8 cores, 16 threads), RTX 5060 Ti 8 GiB, NVIDIA 620.85.02, about 16 GB system RAM and a SATA SSD. The GPU negotiated PCIe Gen3 ×8 under load. Synthetic Vulkan copies measured 6.20–6.35 GB/s host to device and 6.40–6.47 GB/s device to host. These are transfer measurements, independent of gameplay.

## Gameplay and startup evidence

| Run | Findings | Qualification |
| --- | --- | --- |
| LarpCity 1.3.1-linux, existing gameplay log | 26.56 title FPS over 10,458 frames. Windows averaging at least 8,000 draws/frame ran at 17.94 title FPS. Median window P95 and P99 were 54.9 and 69.0 ms. Peak reported local GPU memory was 7,098 MiB. | Series S profile with 1080p output, DLSS from a 640×368 context and 2× frame generation. Scene labels were unavailable. Window percentiles cannot reconstruct full-run percentiles. |
| VODKA 0.7.0, instrumented cold run | Reached world entry with hardware RT enabled and native streaming budgets preserved. Peak process-attributed VRAM was 6,213,861,376 bytes (6.214 GB). Peak runtime process-tree PSS was 10,099,672,064 bytes (10.100 GB). First-use pipeline waits reached 6.592 s. | Requested 1/1 scale at 1080p with upscaling and frame generation off. Both memory caps were exceeded before controllable gameplay was verified. Peak SwapPss was 1.228 GB at a separate sample. |
| VODKA 0.7.0, cache-reuse diagnostic | Startup hit a title access violation before world entry. The available GPU timestamp windows covered menu work. | No qualified warm gameplay result or GPU phase breakdown. |

The owner separately reported about 20 FPS in city scenes, 25–30 indoors, 40 on the beach and occasional 60 on the water with other applications closed. Settings and frame counting for those observations were unverified.

## Bottlenecks and architectural decision

- **Compilation.** During VODKA's cold startup, 75.27% of 7,415 sampled user-mode CPU cycles landed in NVIDIA's GPU compiler. The title waited 926.689 seconds at the render-phase fence. This identifies startup overhead. Gameplay simulation, render-worker scaling and the 12 ms CPU critical-path target remain unmeasured.
- **Streaming stability.** The latest LarpCity gameplay log identified a prestream deadlock after the automatic policy cut the title's streaming pool from 3,977 to 2,493 MiB. Upstream has a targeted fix that temporarily lends budget during the pause. Its peak memory cost and behavior on this host remain untested. [LarpCity fix](https://github.com/larpcity/larp/commit/1543b9a650b677271908989c0639ca1138f5a687)
- **Residency.** Observed peaks include runtime overhead and startup allocations. Minimum live resource residency remains unknown. Evaluate fence-safe aliasing, duplicate backing, sparse mapping, acceleration-structure compaction and bounded pipeline caches against the same rendering workload. Account for host placement, PCIe traffic and swaps alongside VRAM.
- **Architecture.** Use Wine and VKD3D-Proton as the measured control. Boxon is a direct Vulkan reference with an AMD RADV test target. A hybrid Vulkan renderer is worth comparing once matched captures identify recoverable command translation, descriptor or GPU execution costs. Current evidence does not justify committing to a full native rewrite.

The decisive experiment is a repeatable warm native-1080p Series S gameplay run on a quiet desktop, with verified unique renders, simulation and fidelity, simultaneous external memory measurements, and a separate GPU timestamp pass. Downtown and fast traversal should be included. The roughly 14 ms GPU target and both memory caps must hold across the same workload.

Tested release revisions: [LarpCity Linux 1.3.1](https://github.com/larpcity/larp/commit/616b4395f154fcd0c8fc456225a0d1020d921add), [VODKA 0.7.0](https://github.com/skuza-oss/vodka/commit/ad61e45734ef790fe2de3f16e425eb566e48fc2d). Architecture references: [MiniXS](https://github.com/Androtim/MiniXS/tree/8a58d63b2cd66435ad793b5ccfa008dedda8e1a0), [Boxon](https://github.com/CaullenOmdahl/Boxon/tree/56bc18307f03e6f4acbfc8f7a026972e7f3589b3).
