# dpssim — Python + Rust Hybrid Monte Carlo Combat Simulator & Gear Optimizer

*Public engineering showcase and architecture overview. Domain-specific game schemas, binary parsers, and full source are kept private and available for live walkthroughs upon request.*

## Overview

`dpssim` is an offline, deterministic + Monte Carlo combat simulator and multi-basin equipment optimizer built in **Python 3.11+ (stdlib-only core)** with an optional **Rust/Rayon native accelerator** verified for strict numerical parity (`< 1e-9`) against the Python reference implementation.

The project was designed and verified through an AI-assisted engineering workflow focused on **empirical accuracy, numerical parity, automated regression testing, and graceful fault tolerance** (460+ commits, 47/47 offline unit/parity tests).

## Key Engineering Highlights

### 1. Deterministic & Monte Carlo Parity
- Rebuilt a complex reference spreadsheet model cell-for-cell in pure Python (`python3 -m dpssim verify`) before extending it with burst windows, attack-speed (APM) curves, active ability rotations, and debuff modeling.
- Paired the analytical expected-value engine with a **25,000-roll Monte Carlo simulator** to capture proc variance, critical-hit distributions, and short-fight burst behavior.

### 2. Python + Rust/Rayon Hybrid Acceleration
- Offloaded hot simulation and search loops to a native **Rust + Rayon** extension while keeping the pure-Python engine as the ground-truth reference oracle.
- Enforced continuous numerical parity (`< 1e-9` tolerance) between Python and Rust outputs across regression fixtures, including an explicit pure-Python fallback mode (`DPSSIM_NO_RUST=1`) tested in CI/local pytest runs.

### 3. Multi-Basin Constraint Gear Optimizer
- Built a multi-slot combinatorial equipment optimizer that respects stacking rules, set bonuses, augmentation slots, and stat targets.
- Supports scenario diffing (`--vs`), swap recommendations, and automated verification against known optimal baselines.

### 4. Distributed SSH Worker Offload with Local Fallback
- Added optional SSH worker offload (`remote.py`) to dispatch heavy search/simulation workloads to a stronger Linux workstation, with automatic graceful fallback to local execution when the remote host is unreachable.

### 5. Offline Binary Data Verification
- Built read-only offline parsers to cross-check item stats, effect tables, and animation timing directly against static data archives rather than relying on manually transcribed wiki tables—catching silent discrepancies before they skew simulation outputs.

## Verification & Quality Controls
- **47/47 offline pytest checks** covering analytical parity, Monte Carlo convergence, Rust/Python numerical equivalence, gear-solver constraints, and remote offload fallback.
- **Zero live-client interaction:** strictly offline, read-only modeling and static-data verification.

*Full private repository, benchmark scripts, and live architecture walkthroughs are available upon request during technical interviews.*
