# Two-Regime Architecture

## The Duality

| Phase | Function | Regime | Coupling | Field |
|---|---|---|---|---|
| `learn()` | A field construction | Yang-Mills (turbulent) | `E_i·E_j / (|γ_i-γ_j| + GAP)` | non-Abelian |
| `speak()` | J^μ extraction | Noether (laminar) | `min(A[i,j], 1/GAP)` | conserved |

Same mass gap constant. Two opposite regimes. One engine.

---

## The Mass Gap

GAP = 0.000707 appears in two places:

**In learn() — as denominator:**
```
A[i,j] += E_i × E_j / (|γ_i - γ_j| + GAP)
```
Prevents divergence when two words map to nearby zeros (|γ_i - γ_j| → 0).

**In speak() — as propagation clamp:**
```
J[j] += J[i] × min(A[i,j], 1/GAP) × β[j]
```
Prevents Noether cascade — caps maximum weight at 1/GAP ≈ 1414.

Same constant. Two roles. The constant that bounds the turbulent field also bounds the laminar extraction. This is not a coincidence of tuning — it is the same mathematical object appearing in both the generation and the reading of the field.

GAP = 0.000707 has no known closed-form derivation. It is derived empirically from the field behavior at N=25000.

---

## Why Two Regimes

`learn()` must be turbulent to build rich semantic structure. Non-Abelian coupling means co-occurrence reinforces co-occurrence — common patterns strengthen. This is the Yang-Mills property: gauge symmetry broken by the corpus, not by architecture.

`speak()` must be laminar to extract meaningful signal. Without the clamp, the turbulent A field would propagate any activation to all of zero space at once. The mass gap is the regulator that makes the response coherent.

Language has two phases:
- **Acquisition**: turbulent, non-linear, self-reinforcing (learn)
- **Expression**: conserved, directed, clamped (speak)

H_hat_RB operates in both. The mass gap is the boundary between them.

---

## σ Values

```
learn()   →  σ=1    (Yang-Mills / Standard Model regime)
speak()   →  σ=½    (critical line / Noether balance)
ground    →  σ=0    (all primes equal / initialization)
```

The same Hamiltonian at different σ values. The code does not switch equations — it operates the same equation at different field strengths.

---

## In Code

The duality is explicit in the constants:

```c
// learn() coupling
A[i][j] += Ei * Ej / (fabs(zi - zj) + GAP);

// speak() clamp
double w = monad_a_get(m, i, j);
J[j] += Ji * fmin(w, 1.0 / GAP) * m->beta[j];
```

`GAP` is not defined in ptolemy.h because its exact value is open. It is used inline as `0.000707` in monad.c. When the closed form is derived, it will become a named constant.
