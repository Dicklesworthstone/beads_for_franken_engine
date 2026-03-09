# Project Issues

## 🔗 [View Live Dashboard](https://Dicklesworthstone.github.io/beads_for_franken_engine/)

## 📊 Executive Summary

**1180** total issues | **72%** complete | **63** ready to work | **264** blocked

⚠️ **Health Warning:** More issues are blocked than actionable. Focus on clearing blockers.

## 🎯 Top Priorities

The graph analysis identified these as the highest-impact items to work on:

### 1. [RGC-502] Implement runtime IFC labels, declassification policy checks, and receipt linkage
**ID:** `bd-1lsy.6.2` | **Impact Score:** 0.35 | **Unblocks:** 3 issues

**Why this matters:**
- 🎯 Completing this unblocks 3 downstream issues (bd-1lsy.6.5, bd-1lsy.7.25, bd-1lsy.7.25.1)
- 🚧 In progress - already being worked
- 🚨 High priority (P0) - prioritize this work

### 2. [RGC-603] Implement optimized compilation tier (Cranelift-backed) with deopt guards
**ID:** `bd-1lsy.7.3` | **Impact Score:** 0.30 | **Unblocks:** 1 issues

**Why this matters:**
- 🔓 Unblocks 1 item(s): bd-1lsy.7.6.1
- 🚧 In progress - already being worked
- 🚨 High priority (P1) - prioritize this work

### 3. [RGC-205A] Convert high-impact TS-only constructs to syntax-aware normalization passes
**ID:** `bd-1lsy.3.4.1` | **Impact Score:** 0.29 | **Unblocks:** 2 issues

**Why this matters:**
- 🔓 Unblocks 2 item(s): bd-1lsy.3.5.1, bd-1lsy.3.5.2
- 🚧 In progress - already being worked
- 🚨 High priority (P0) - prioritize this work

## 🚧 Critical Bottlenecks

These issues are blocking the most downstream work. Clearing them has outsized impact:

| Issue | Title | Unblocks | Status |
|-------|-------|----------|--------|
| `bd-1lsy.6.2` | [RGC-502] Implement runtime IFC label... | **3** issues | Ready |
| `bd-1lsy.3.4.1` | [RGC-205A] Convert high-impact TS-onl... | **2** issues | Ready |
| `bd-1lsy.3.5.3` | [RGC-204C] Add shipped-path JS/TS par... | **2** issues | Blocked by 2 |
| `bd-1lsy.5.2` | [RGC-402] Implement CJS loader and ES... | **2** issues | Ready |
| `bd-1lsy.7.6.1` | [RGC-606A] Implement the canonical sh... | **2** issues | Blocked by 1 |

## 📈 Graph Analysis

- **Dependency Density:** 0.001 (🟢 Healthy) — Issues are well-isolated and can be parallelized
- **Graph Size:** 1180 issues with 1916 dependencies
- **Cycles:** None detected ✓

## 🏃 Quick Wins

Low-effort items that clear the path forward:

- **bd-1lsy.3.4.1**: [RGC-205A] Convert high-impact TS-only constructs to syntax-aware normalization passes (unblocks 2)
  - *Unblocks 2 items, high priority*
- **bd-1lsy.7.6.1**: [RGC-606A] Implement the canonical shape-transition algebra and property-cell invalidation contract (unblocks 2)
  - *Unblocks 2 items, high priority*
- **bd-2mds.1.7.2**: [PSRP-07.2] Execute x86_64 and arm64 reproducibility matrix (unblocks 2)
  - *Unblocks 2 items, high priority*
- **bd-1lsy.1.7.2**: [RGC-017B] Compute entitlement verdicts, minimal cut sets, and impossibility certificates for blocked claims (unblocks 1)
  - *Unblocks 1 items, high priority*
- **bd-1lsy.11.20.1**: [RGC-066A] Define deterministic sampling, sketch, and distortion contracts for engine telemetry (unblocks 1)
  - *Unblocks 1 items, high priority*

## 📋 Status Summary

**By Priority:** P0: 294 | P1: 432 | P2: 413 | P3: 39 | P4: 2

**By Type:** bug: 11 | epic: 58 | feature: 20 | initiative: 1 | task: 1089 | test: 1

---

*Generated Mar 8, 2026 at 7:19 PM CDT by [bv](https://github.com/Dicklesworthstone/beads_viewer)*

**[Open Interactive Dashboard](https://Dicklesworthstone.github.io/beads_for_franken_engine/)** for full details, dependency graph, search, and time-travel.
