# Phase 0 performance feasibility — revised 30 FPS objective

**Verdict: UNPROVEN on the reference hardware.** Owner revised target on 2026-12-13: at least 30 average genuinely rendered FPS AND at least 30 FPS 1% lows, at fixed native 1920×1080 and full Series S fidelity/correct gameplay including hardware RT. Higher FPS desirable, not required. Max 6,000,000,000 bytes VRAM and 10,000,000,000 bytes runtime RAM; no frame generation, upscaling, dynamic resolution, dropped required rendering work, quality reductions, excessive swapping or GPU spillover. Development time unrestricted; full product development not authorized. The 33.333 ms target doubles the former 16.667 ms budget and makes the existing-runtime optimization route more plausible, but no qualifying run demonstrates it.

[Active research ledger and consolidated Codex experiment](phase-0-ledger.md) supersedes all former 60 FPS acceptance targets. Original report preserved in Git history at be7c1f39577755062952eb50c6367c8c7a7d01a7 and historical ledger findings retained.

## Reference system

CachyOS, Ryzen 7 3700X (8 cores, 16 threads), RTX 5060 Ti 8 GiB, NVIDIA 620.85.02 at prior test, about 16 GB system RAM and SATA SSD. GPU negotiated PCIe Gen3 ×8. Synthetic Vulkan copies measured 6.20–6.35 GB/s H2D, 6.40–6.47 GB/s D2H, independent of gameplay.

## Historical evidence (not qualifying)

| Run | Findings | Qualification |
| --- | --- | --- |
| LarpCity 1.3.1-linux | 26.56 title FPS over 10,458 frames; >=8,000 draw/frame windows 17.94 title FPS; median window P95/P99 54.9/69.0 ms; peak reported local GPU memory 7,098 MiB | 1080p output, DLSS 640×368 context and 2× FG; no native 1% low or pooled percentiles |
| VODKA 0.7.0 cold | World entry, RT enabled, native streaming budgets; peak process VRAM 6,213,861,376 B; process-tree PSS 10,099,672,064 B; first-use pipeline waits 6.592 s; separate peak SwapPss 1.228 GB | Requested native scale/no FG/upscaling; exceeded both caps before controllable gameplay verified |
| VODKA warm diagnostic | Title access violation before world entry | No warm gameplay or GPU phase data |

Owner observations: ~20 FPS city, 25–30 indoors, 40 beach, occasional 60 water with other apps closed; settings and frame counts unverified. Cold startup: NVIDIA compiler 75.27% of 7,415 sampled user-mode CPU cycles; render-phase fence wait 926.689 s. Streaming deadlock followed pool reduction 3,977→2,493 MiB; [budget lending fix](https://github.com/larpcity/larp/commit/1543b9a650b677271908989c0639ca1138f5a687) untested on host. No causal claim about warm crash. No measured new gain.

## Quantitative model and acceptance

| Quantity | Revised target / implication |
| --- | --- |
| Average and worst-1%-interval mean | <=33.333333... ms both |
| 26.56 FPS historical mean gap | 37.65 ms →33.33 ms; 11.47% reduction |
| 17.94 FPS high-draw historical mean gap | 55.74 ms→33.33 ms; 40.20% reduction |
| PCIe H2D synthetic interval capacity | 206.67–211.67 MB, not guaranteed workload allowance |
| Rated GPU DRAM traffic per interval | 14.93 GB at 448 GB/s peak, not capacity or actual traffic |
| CPU clock cycles at 3.6 GHz | 120M/core/interval, theoretical |
| SATA nominal raw throughput per interval | 20 MB at 600 MB/s; actual demand/service unknown |
| Startup memory deficits | 213,861,376 B VRAM; 99,672,064 B PSS, separate peaks |

Use genuine completed-render timestamps, not presentation counters. Project measurement convention (since 1% low definitions vary): for N consecutive positive frame intervals dt in ms and k=max(1,ceil(.01N)), average FPS=1000*N/sum(dt); 1% low=1000*k/sum(k largest dt). Report P99, P95, P50, max, 0.1% low and threshold/burst counts separately; no converting median window P99 to pooled 1% low. Measure actual tail intervals, not independent stage percentile sums. Headroom goal for steady work 25–28ms is an engineering guide, not mandatory third target. Startup metrics separate from gameplay but memory limits unchanged. Require joint performance, fidelity and simultaneous memory compliance; no invented results or exceptions. Memory minimums, intrinsic CPU/GPU cost, recoverable overhead, storage needs unknown. Historical means are not native predictions.

## Priorities and architecture

1. Stable warm startup and valid cache reuse; identify actual first-use pipeline misses and causal stalls, preserve compatible cache seed. VKD3D upstream includes identifier miss/fallback tracing and optional creation feedback (see ledger); do not suppress required draws.
2. Streaming deadlines and memory pressure: validate upstream lending without breaching caps; bound staging/prefetch, avoid eviction oscillations and PCIe spill. Assess retained RT indices, compaction, duplicate backing and fragmentation with simultaneous peak accounting.
3. Tail-latency attribution: correlate genuine slow frames with CPU ready/blocked, GPU service and synchronization, compile, I/O and allocations; separate intrusive diagnostics from baseline.
4. Existing Wine/VKD3D-Proton control first; test narrow upstream fixes with matched scenes and memory. Direct Vulkan conditional on demonstrated removable overhead and NVIDIA mapping/fidelity gates. Full rewrite not currently justified, not ruled out; development complexity alone not a rejection criterion.

## Shader translation correctness checkpoint (cycle 015)

Previously unaudited LarpCity [c35dbc4](https://github.com/larpcity/larp/commit/c35dbc4c77486bdd7622b606b9f544a3d6bf087a) implements selective two-logical-lanes-per-host-thread lowering for certain one-wave compute groups with divergent loop barriers on wave32 hosts, and refuses unsupported hazardous split forms. Scoped cache keys and shader replacement interfaces changed. Correctness candidate, not measured speedup; register pressure, spill, output equivalence and cache compatibility remain unverified. A native Vulkan backend still must preserve guest subgroup semantics. No causal link to historical warm crash established. See cycle 015 ledger; no new local test requested beyond existing conditional E0/E2/E3.

## Command-state deduplication checkpoint (cycle 016)

Boxon [c8eb42d](https://github.com/CaullenOmdahl/Boxon/commit/c8eb42dcb7a21ca9734aba1d3d3f02d31f961b4b) reports ~24.7% fewer taped commands and ~7871 to <=254 pipeline layouts from state/layout reuse, but bare outside 1% low remains 22.9 FPS, not qualifying. CPU critical-path gain and physical memory reduction on NVIDIA unmeasured. [Separate upstream negative evidence](https://github.com/CaullenOmdahl/Boxon/commit/3e3beb8696ce5a5af9b5cd24c5769e02bc5d5cf3) rejects indiscriminate coarse promotion and descriptor-level mirroring in tested workloads. See cycle 016 ledger for precise compatibility, cache invalidation and measurement gates; no product implementation.

## Directional PCIe checkpoint (cycle 017)

Boxon [upstream RX 6800 profiling](https://github.com/CaullenOmdahl/Boxon/commit/56bc18307f03e6f4acbfc8f7a026972e7f3589b3) attributes ~79.9 MB/frame to suspected redundant full-screen readbacks in bare outside traces; Series S may share heuristic but magnitude unmeasured. Existing stage-1 fix unvalidated locally. Gen3 x8 theoretical encoded data ceiling ~7.877 GB/s per direction, measured synthetic H2D 6.20–6.35 and D2H 6.40–6.47 GB/s. Full-duplex directional demand, actual counter scope, critical dependencies and backlog matter; aggregate traffic is not an impossibility proof. See cycle 017 for sensitivity and E2 attribution protocol. No reference FPS gain or new mandatory experiment.

## CPU streaming scheduling checkpoint (cycle 018)

MiniXS [b33d725](https://github.com/Androtim/MiniXS/commit/b33d7254f90b54bde71bd67e58c8c479da9ac770) restores normal Windows decompression-worker priority and revises in-world compile worker cap; both old/new formulas yield 2 at 16 logical threads. Host Wine scheduling behavior unmeasured. Streaming scheduler default 32 MiB staging is an admission charge, allows oversized solitary jobs and bounded head-of-line bypass, not a physical RAM cap or time guarantee. See cycle 018 for causal request/CPU/GPU measurements, no new mandatory test. Independent research diminishing returns without E0/E1/E2 or materially new evidence.

## Decisive local evidence

Existing runtime warm native gameplay (or precise startup failure); predeclared downtown/traversal/indoor windows; genuine render timing including all gameplay stalls; simultaneous runtime VRAM/RAM/swap, fidelity and hardware RT; short matched profiling if available. Use [cycle 011 consolidated Codex request](phase-0-ledger.md) and do not rerun completed experiments unnecessarily. No full product development.

Tested revisions: [LarpCity Linux 1.3.1](https://github.com/larpcity/larp/commit/616b4395f154fcd0c8fc456225a0d1020d921add), [VODKA 0.7.0](https://github.com/skuza-oss/vodka/commit/ad61e45734ef790fe2de3f16e425eb566e48fc2d). References: [MiniXS](https://github.com/Androtim/MiniXS/tree/8a58d63b2cd66435ad793b5ccfa008dedda8e1a0), [Boxon](https://github.com/CaullenOmdahl/Boxon/tree/56bc18307f03e6f4acbfc8f7a026972e7f3589b3).

**No qualifying result yet.** Preserve old findings as historical evidence, not current performance requirements.
