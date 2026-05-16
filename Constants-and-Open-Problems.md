# Constants

## Defined in ptolemy.h

```c
#define MONAD_N_DEFAULT      25000      // Riemann zeros in the field
#define MONAD_L_GROUND      (-1.888)   // Monad rest energy — field at σ=0
#define MONAD_D_STAR         0.24600   // spectral coordinate lower bound
#define MONAD_OMEGA_ZS       0.56714   // Lambert W fixed point — spectral upper bound
#define MONAD_PHI            1.6180339887498948482  // golden ratio — word hash base
#define MONAD_ALPHA_LEARN    0.01      // β deepening rate per token encounter
#define MONAD_LAMBDA         0.05      // recency decay exponent
#define MONAD_TAU            5.0       // recency half-life in learn() calls
#define MONAD_BETA_SAT       7.552     // β saturation = |L_GROUND| × 4
#define MONAD_EMIT_THRESH    3.776     // emission threshold = |L_GROUND| × 2
```

---

## D_STAR — The 4 Values

d* is a 4-component object in radial complex spherical polar algebra space — one component per Cayley-Dickson stratum (ℝ, ℂ, ℍ, 𝕆). All four are necessary to perform ln(10) in that space.

| Symbol | Name | Value | Role |
|---|---|---|---|
| d* | The Boundary | 0.24600 | BK spectral coordinate — σ=½ fixed point. ℂ-projection. Used in `word_coords()` and the Monad. |
| d*_taut | The Flow | Ω / ln(10) = 0.24631… | Tautological ceiling — the value d* must reach to close the gap. d*_taut × ln(10) = Ω exactly. |
| d*_ln(10) | The Translator | d* × ln(10) = 0.56644… | Bridge between natural log geometry and decimal scale. |
| d*_RG | The Stability | 0.24682 | Renormalization group fixed point — where coupling stabilises. |

`MONAD_D_STAR = 0.24600` is the ℂ-projection used in the engine. The word energy range is `[D_STAR, OMEGA_ZS]`.

D_STAR appears in:
- `monad_word_coords()` — lower bound of E
- Version output (`-V` flag)

---

## OMEGA_ZS = 0.56714

The Lambert W fixed point: `W(1) × e^{W(1)} = 1`. This is the upper bound of the word energy range. It also appears as the BAO (Baryon Acoustic Oscillation) convergence target in `monad_bao_check()`.

---

## L_GROUND = -1.888

The Monad rest energy at σ=0. Before any corpus:

```
β[i] = |L_GROUND| / N = 1.888 / 25000 = 7.55 × 10⁻⁵   for all i
```

This is the ground state. All zeros have equal, minimal depth.

`β_sat = |L_GROUND| × 4 = 7.552` — maximum β value.
`emit_thresh = |L_GROUND| × 2 = 3.776` — minimum β for a word to appear in speak() output.

---

## GAP = 0.000707

Yang-Mills mass gap / J^μ propagation clamp. GAP and the d* gap are the same object:

```
gap = |Ω − d* × ln(10)| = |0.56714 − 0.56644| = 0.000707 = GAP
```

The full octonionic radial measure of d* over all four Cayley-Dickson strata (ℝ, ℂ, ℍ, 𝕆) generates ln(10). The gap 0.000707 is the contribution of the ℝ, ℍ, and 𝕆 strata — the part that 0.24600 (the ℂ-projection alone) cannot reach.

Used as `0.000707` directly in monad.c (not a named constant in ptolemy.h). Appears in:
- A-coupling denominator in `learn()`: prevents divergence at near-zero distance
- J^μ clamp in `speak()`: `min(A[i,j], 1/GAP)` caps propagation

One problem, one constant, two regulators.

---

## PHI = 1.6180339887498948482

The golden ratio. Used as the word hash multiplier in `monad_word_coords()`. The irrational nature of φ ensures no rational clustering in the zero address space — maximum entropy distribution of words across zeros.

---

## ALPHA = 0.01, LAMBDA = 0.05

`α` (ALPHA_LEARN): β deepening rate. Each encounter of a word deepens its zero by `α × E²`. At E=0.4 (typical), each encounter adds 0.0016 to β. Saturation requires ~4720 encounters.

`λ` (LAMBDA): recency decay. Age weight = `exp(-λ × age)`. A zero last activated 14 learn() calls ago has weight `exp(-0.05 × 14) ≈ 0.5`. At 46 calls ago: weight ≈ 0.1.

---

## N = 25000

Number of Riemann zeros in the field. First 20 are Odlyzko exact values. Rest computed by Newton iteration on `N(T) ≈ T/(2π) × ln(T/(2πe)) + 7/8`.

N=25000 covers γ values from 14.134 to approximately 20,000 on the imaginary axis. Increasing N extends the address space but increases memory (200KB per doubling of β array).
