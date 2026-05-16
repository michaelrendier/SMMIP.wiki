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

## D_STAR = 0.24600

Spectral coordinate lower bound. The word energy range is `[D_STAR, OMEGA_ZS]`.

**NEVER define D_STAR as OMEGA_ZS / ln(10).** That is a tautology — it destroys the independent derivation of both constants. D_STAR and OMEGA_ZS are separately derived. Their ratio happens to equal ln(10), but that is a consequence, not a definition.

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

Yang-Mills mass gap / J^μ propagation clamp.

Used as `0.000707` directly in monad.c (not a named constant in ptolemy.h). Appears in:
- A-coupling denominator in `learn()`: prevents divergence at near-zero distance
- J^μ clamp in `speak()`: `min(A[i,j], 1/GAP)` caps propagation

Exact closed-form derivation is open. The value 0.000707 ≈ 1/√2 × 10⁻³ is empirically stable across N=25000.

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
