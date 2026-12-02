---
name: plottwist-performance
description: Profile and improve Unity frame time, memory, rendering and large-scale crop or production simulation.
---

# plottwist-performance

1. Establish a repeatable representative scene with actual Unity version, build/editor context, hardware, quality settings and entity counts. Record baseline frame-time distribution, CPU/GPU bottlenecks, allocations, draw calls and memory using available Unity profiling tools.
2. Diagnose before optimizing: simulation scans, allocations, UI rebuilding, physics, shadows, transparency, draw calls and texture bandwidth are candidates, not assumed causes.
3. Prefer measured low-risk changes: avoid per-frame allocations and unnecessary updates, reuse assets, batch or instance compatible rendering, pool transients and use scalable scheduling when needed. Preserve simulation outcomes, timing, controls and readability.
4. Compare the same scene and workload before/after. Re-run correctness, pause/save and interaction tests. Do not invent performance targets or claim improvement without data; report limits of editor vs standalone measurements.
5. Use stress fixtures appropriate to current scope; do not build a premature industrial simulation just to benchmark it.
