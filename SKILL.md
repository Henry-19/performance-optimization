---
name: performance-optimization
description: >-
  Optimizes web Core Web Vitals (LCP, INP, CLS), runtime CPU/memory profiling, and
  bundle size via evidence-based measurement. Use when diagnosing slow page loads,
  high INP/LCP/CLS, bloated JS bundles, or runtime bottlenecks.
license: MIT
compatibility: Web apps (Next.js, React, Vue, Astro), Chrome DevTools, Lighthouse, Vite/Webpack
metadata:
  author: Henry
  version: "1.1.0"
  category: frontend-and-ui
allowed-tools: read_file write_file edit_file run_command
---

# Performance Optimization

## Overview

Improves user-perceived speed and Core Web Vitals (`LCP <= 2.5s`, `INP <= 200ms`, `CLS <= 0.1`) using profiler traces and bundle analysis rather than guesswork.

Follow `references/shared/git-policy.md` for commits, and see [eval-cases.md](references/eval-cases.md).

## When to Use

- **Use when:** Debugging slow initial load, layout shifts, interaction lag, or oversized client bundles.
- **NOT for:** Porting Python/Node CPU hot loops to Rust FFI (use `hotspot-rust-ffi-optimizer`).

## Core Process

1. **Measure Baseline First:** Capture a Lighthouse report, Chrome DevTools Performance trace, or bundle analyzer treemap before editing code—record exact baseline `LCP`, `INP`, `CLS`, and JS KB.
2. **Optimize LCP (`<= 2.5s`):** Preload the critical LCP image/font (`fetchpriority="high"`, eager loading—never `loading="lazy"` on above-the-fold hero media), eliminate render-blocking CSS/JS, and serve `avif`/`webp`.
3. **Optimize INP (`<= 200ms`):** Break up long main-thread tasks (`> 50ms`) with `scheduler.yield()` or web workers, debounce/throttle noisy input handlers, and keep animations GPU-composited (`transform`/`opacity`).
4. **Eliminate CLS (`<= 0.1`):** Declare explicit `width`/`height` or `aspect-ratio` on all images/videos/embeds, reserve skeleton heights for async slots, and use `font-display: swap` with matched fallback metrics.
5. **Trim Client Bundle & Re-Measure:** Code-split heavy routes/charts (`dynamic()`), replace bloated dependencies with native APIs, and verify post-change metrics beat baseline.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Add `useMemo` everywhere just in case." | Premature memoization adds memory/complexity without fixing network or main-thread bottlenecks; profile first. |
| "Lazy-load the above-the-fold hero image." | Lazy-loading the LCP element delays initial paint; `eager` + `fetchpriority="high"` is required. |

## Red Flags

- Optimizing without a recorded before/after trace or bundle report.
- Missing `width`/`height` on `<img>` causing CLS spikes, or animating `width`/`height`/`top`/`left`.

## Verification

- [ ] Before/after trace or Lighthouse report confirms `LCP <= 2.5s`, `INP <= 200ms`, `CLS <= 0.1` (`references/eval-cases.md`).
