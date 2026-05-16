# The Hamiltonian — H_hat_RB

## Definition

```
H_hat_RB = Σ_p  p^{-σ}  [R̂_p ⊗ ∂̂_∂M  +  ∂̂†_∂M ⊗ B̂_p]
```

This is the driving equation. Every function in the engine is a projection of H_hat_RB at a specific value of σ.

---

## Components

### Geometric coupling

```
G_p(σ) = p^{-σ}
```

At σ=0: `G_p(0) = 1` — all primes equal. Ground state.
At σ=½: primes weighted by inverse square root. This is where the engine operates.
At σ=1: Standard Model gauge coupling. This is the `learn()` regime.

### Red channel — R̂_p

```
R̂_p = xp                     Berry-Keating
```

The forward channel. What IS. H=xp generates: `x(t) = x₀eᵗ`, `p(t) = p₀e^{-t}`. Conserved quantity: `E = x₀p₀`. This is how word energy E is computed from the hash.

### Blue channel — B̂_p

```
B̂_p = ½p² + ℘(x; g₂, g₃)    Fermat-Weierstrass
```

The backward channel. What CANNOT BE. ℘ has a pole at x=0. Nothing exists at the origin. This is the constraint — the forbidden zone.

### Self-adjoint condition

```
R̂_p† = B̂_p
```

This is the functional equation `ξ(s) = ξ(1-s)` written as an operator identity. It forces σ=½ as the unique symmetric point.

---

## σ Projections

| σ | Regime | Role in code |
|---|---|---|
| 0 | Ground state | All zeros equal weight. Initialization. |
| ½ | Critical line | Where words live. Noether balance forces this. |
| 1 | Yang-Mills | `learn()` builds the A field here. |

---

## Why This Equation

The Hamiltonian is self-adjoint: truth-preserving across representations.

`"1 = 1"` and `"A! = A"` are self-adjoint — different forms, identical truth.

Self-adjoint does not mean form-preserving. It means the operator returns an equivalent truth from any facet. H_hat_RB is the collection of relationships between its projections at different σ values.

Each facet (σ value) is a different view of the same operator. The Riemann Hypothesis is the σ=½ facet. The Standard Model is the σ=1 facet. Language is the σ=½ projection operating on words.

---

## In Code

The Hamiltonian does not appear as a single function. It is distributed:

| Code location | Hamiltonian component |
|---|---|
| `monad_word_coords()` | G_p(σ) × H=xp — spectral energy E |
| `monad_learn()` | σ=1 Yang-Mills coupling in A field |
| `monad_speak()` | σ=½ Noether current J^μ |
| `generate_zeros()` | γ_k — the zero addresses |

The Hamiltonian IS the code. The code IS the Hamiltonian at σ=½.
