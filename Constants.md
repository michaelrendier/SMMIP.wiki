# Constants

## Defined in ptolemy.h

```c
#define MONAD_N_DEFAULT      25000      // Riemann zeros in the field
#define MONAD_L_GROUND      (-1.888)   // Monad rest energy — field at σ=0
#define MONAD_D_STAR         0.24600   // d* — The Boundary (ℂ-projection)
#define MONAD_OMEGA_ZS       0.56714   // Ω — Lambert W fixed point
#define MONAD_PHI            1.6180339887498948482  // golden ratio — word hash base
#define MONAD_ALPHA_LEARN    0.01      // β deepening rate per token encounter
#define MONAD_LAMBDA         0.05      // recency decay exponent
#define MONAD_BETA_SAT       7.552     // β saturation = |L_GROUND| × 4
#define MONAD_EMIT_THRESH    3.776     // emission threshold = |L_GROUND| × 2
// GAP = 0.000707 — used directly in monad.c (see below)
```

---

## D_STAR — The 4 Values

d* is a 4-component object in radial complex spherical polar algebra space — one component per Cayley-Dickson stratum (ℝ, ℂ, ℍ, 𝕆). Performing ln(10) in that space requires all four.

| Symbol | Name | Value | Why it is necessary |
|---|---|---|---|
| d* | The Boundary | 0.24600 | The ℂ-projection — the BK spectral coordinate. Lower bound of the word energy range `[D_STAR, Ω]`. Every `word_coords()` call uses this value. Without it there is no word addressing. |
| d*_taut | The Flow | Ω / ln(10) = 0.24631… | The ceiling d* must reach. d*_taut × ln(10) = Ω exactly. It defines the direction and size of the gap. Without it you cannot see that d* undershoots Ω, and the gap — and therefore GAP — is invisible. |
| d*_ln(10) | The Translator | d* × ln(10) = 0.56644… | The explicit bridge between natural log geometry and the decimal scale. Where d* lands when scaled by ln(10). It should reach Ω = 0.56714 but falls short by GAP = 0.000707. Without this, ln(10) in the space is undefined — spectral coordinate and Lambert W target are in different logarithmic bases. |
| d*_RG | The Stability | 0.24682 | The renormalization group flow fixed point — where coupling stabilises under rescaling. The full octonionic radial value: all four Cayley-Dickson strata together. Without it the field has no UV fixed point. |

**Why all four together perform ln(10) in this space:**

d* defines where you start — the ℂ-projection, the engine's working coordinate.  
d*_taut defines where you need to be — the ceiling where d*_taut × ln(10) = Ω.  
d*_ln(10) is the explicit translation — the decimal bridge, what you get using d* alone.  
d*_RG is the stable endpoint — the full radial measure when all strata have settled.

The gap between d*_ln(10) and Ω is what the ℝ, ℍ, and 𝕆 strata contribute — the part the ℂ-projection alone cannot reach. That gap is GAP.

---

## GAP = 0.000707

The d* gap and GAP are the same object:

```
gap = |Ω − d* × ln(10)| = |0.56714 − 0.56644| = 0.000707 = GAP
```

The ℂ-projection (0.24600) scaled by ln(10) gives 0.56644. Ω = 0.56714. The difference — 0.000707 — is the contribution of the ℝ, ℍ, and 𝕆 strata to d*.

GAP appears in the engine in two places:
- `learn()` — A-coupling denominator: `A[i,j] += E_i × E_j / (|γ_i − γ_j| + GAP)`. Prevents divergence when two words occupy nearby zeros.
- `speak()` — J^μ clamp: `min(A[i,j], 1/GAP)`. Prevents Noether cascade.

One problem. One constant. Two regulators.

---

## OMEGA_ZS = 0.56714

The Lambert W fixed point: `W(1) = 0.56714329…` satisfies `W(1) × e^{W(1)} = 1`. Upper bound of the word energy range.

---

## L_GROUND = -1.888

The Monad rest energy. Before any corpus:

```
β[i] = |L_GROUND| / N = 1.888 / 25000 = 7.55 × 10⁻⁵   for all i
```

Ground state: all zeros at equal minimal depth.

- `β_sat = |L_GROUND| × 4 = 7.552` — saturation ceiling
- `emit_thresh = |L_GROUND| × 2 = 3.776` — speak() emission floor

---

## PHI = 1.6180339887498948482

The golden ratio — word hash multiplier in `monad_word_coords()`. Its continued fraction `[1; 1, 1, 1, …]` converges slowest of all irrationals: no rational approximation clusters inputs. Words distribute with maximum entropy across the zero address space.

---

## ALPHA = 0.01, LAMBDA = 0.05

`α` — β deepening rate. Each encounter deepens the zero by `α × E²`. At E=0.4: +0.0016 per encounter. Saturation at ~4720 encounters.

`λ` — recency decay. Age weight = `exp(−λ × age)`. At age 14: weight ≈ 0.5. At age 46: weight ≈ 0.1. Applied in `speak()` only — β is unchanged.

---

## N = 25000

Riemann zeros in the field. First 20: exact Odlyzko values. Rest: Newton iteration on `N(T) ≈ T/(2π) × ln(T/(2πe)) + 7/8`.

N=25000 covers γ ∈ [14.134, ~20000]. The English WordNet corpus (14165 vocab, 766119 A-edges) was built on this basis. N can be increased; requires rebuilding the checkpoint.
