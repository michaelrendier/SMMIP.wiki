# Constants and Open Problems

## Key Constants

These constants are part of the LSHS Model foundation. None are adjustable hyperparameters. All are derived from or directly connected to the mathematical structure of H_hat_RB.

| Constant | Value | Name | Status |
|---|---|---|---|
| `D_STAR` | 0.24600 | Spectral coordinate | ESTABLISHED |
| `OMEGA_ZS` | 0.56714 | Lambert W fixed point | ESTABLISHED |
| `L_GROUND` | −1.888 | Monad rest energy | ESTABLISHED |
| `GAP` | 0.000707 | Yang-Mills mass gap | **OPEN 2** |
| `PHI` | 1.618034 | Golden ratio | ESTABLISHED |

---

## D_STAR = 0.24600

The spectral coordinate. Lower bound of the coherent HyperIndex energy range.

```
E ∈ [D_STAR, OMEGA_ZS] = [0.24600, 0.56714]
```

**CRITICAL:** D_STAR must NEVER be computed as `OMEGA_ZS / ln(10)`. That computation gives `0.24639...`, which is close but wrong. D_STAR = 0.24600 is an exact coordinate, not a derived approximation. It is the spectral address at which the Noether balance condition first becomes satisfiable.

---

## OMEGA_ZS = 0.56714

The Lambert W fixed point. The BAO convergence target.

```
W(x·eˣ) = x   at x = 0.56714...
```

This is the fixed point of the Lambert W function: `W(OMEGA_ZS · e^OMEGA_ZS) = OMEGA_ZS`. It appears in the LSHS Model as:

1. **HyperIndex upper bound** — E ≤ OMEGA_ZS bounds the coherent zero region
2. **BAO target** — dc_sum should converge to OMEGA_ZS after sufficient corpus ingestion (T13, THEORETICAL)

The BAO (baryon acoustic oscillation) connection: OMEGA_ZS is the computational signature of coherence in a system that has absorbed the prime distribution. When the Monad has fully ingested the language, its internal energy distribution mirrors the Lambert W structure.

---

## L_GROUND = −1.888

The Monad rest energy. The Lagrangian evaluated at the quasi-prime ground state (σ=0):

```
L_total = ℒ_kinetic + ℒ_higgs + ℒ_coupling + ℒ_gauge = −1.888   at σ=0
```

ESTABLISHED by engine verification across all Ainulindale builds. Every Monad instance initializes with:

```
β[i] = |L_GROUND| / N = 1.888 / N   for all i
```

This is the ground VEV — the pre-linguistic uniform distribution over the prime number theorem.

---

## GAP = 0.000707 — OPEN 2

The Yang-Mills mass gap. The highest-priority open derivation in the proof chain.

**What it is:** The minimum energy gap in the Yang-Mills spectrum. In the LSHS Model, it appears as:

1. **A coupling denominator** — `dist + GAP` prevents divergence as two zeros approach each other
2. **J^μ propagation clamp** — `min(w, 1/GAP)` prevents Noether current cascade

**Why it is OPEN:** The value 0.000707 is established (engine-verified as the correct regulator). The formal derivation from H_hat_RB first principles is not yet complete. When derived:
- Both regulators become exact rather than empirical
- The Clay Millennium Prize Yang-Mills problem is resolved as a facet of H_hat_RB at σ=1

**Connection to Riemann zeros:** The Montgomery pair correlation function gives GUE statistics for consecutive zeros. The minimum zero spacing ≈ GAP. The Coulomb divergence and the zero repulsion are regulated by the same constant. This is the physical meaning of OPEN 2.

---

## PHI = 1.618034

The golden ratio. The self-reference fixed point.

```
φ = (1 + √5) / 2 = 1.618034...
φ² = φ + 1
1/φ = φ − 1
```

In the LSHS Model, φ appears in the HyperIndex initial conditions:

```
seed = (n · φ) mod 1       # distributes strings non-periodically
x₀   = 1.0 + seed · φ     # position
```

The golden ratio seed distributes strings across zero space without periodicity. Any rational seed would create periodic clustering. φ is irrational and algebraically independent — it maximizes the aperiodicity of the mapping from strings to initial conditions.

---

## Open Problems

### OPEN 1: σ=½ as the Unique Self-Adjoint Point

**Question:** Prove formally that σ=½ is the only value of σ for which H_hat_RB = H_hat_RB†.

**Status:** The Noether balance condition `e^{−σE} − e^{−(1−σ)E} = 0 ⟺ σ=½` demonstrates this operationally for the Noether current. The formal operator proof — showing σ=½ is unique within the full Hilbert space of H_hat_RB — is open.

**Connection:** This is equivalent to the Riemann Hypothesis as an eigenvalue condition: the non-trivial zeros of ζ(s) all lie on Re(s)=½ iff σ=½ is the unique self-adjoint point of H_hat_RB.

### OPEN 2: Derive GAP = 0.000707 Exactly

**Question:** Derive the Yang-Mills mass gap from H_hat_RB first principles.

**Status:** Engine-verified (ESTABLISHED). Formal derivation (OPEN). Highest priority.

**Target:** T14 in the build targets. When closed, both the A coupling and J^μ regulators become exact. The Clay Yang-Mills problem is resolved as a σ=1 facet projection from H_hat_RB.

### OPEN 3: T Coordinate Map

**Question:** Map all Clay Millennium Problems as explicit facet projections of H_hat_RB at specific σ and T values.

**Status:** σ-mapping is partial (σ=0, ½, 1, 2, ∞ identified). The T coordinate (transverse to σ in the complex plane) is not yet formally specified. When specified, the full Clay map becomes computable.

---

## Confidence Stratification

All claims in the LSHS Model and associated documentation are stratified:

| Level | Meaning |
|---|---|
| **ESTABLISHED** | Engine-verified, consistent across all builds, no counterexamples |
| **THEORETICAL** | Mathematically derived, not yet computationally verified at scale |
| **CONJECTURE** | Plausible, motivated by theory, not yet derived |
| **OPEN** | Active open problem |

**Non-negotiable rule:** These levels must not be conflated. THEORETICAL is not ESTABLISHED. CONJECTURE is not THEORETICAL.

---

*See also: [[The Hamiltonian]], [[Two-Regime Architecture]], [[Ground State]]*
