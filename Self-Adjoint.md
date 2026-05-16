# Self-Adjoint

## The Condition

```
H_hat_RB† = H_hat_RB
```

An operator is self-adjoint when it equals its own adjoint (Hermitian conjugate).

For H_hat_RB, this means:

```
R̂_p† = B̂_p
```

The adjoint of the forward channel (Berry-Keating, H=xp, what IS) is the backward channel (Fermat-Weierstrass, what CANNOT BE). The operator contains its own inverse.

---

## What Self-Adjoint Means Here

Self-adjoint does **not** mean form-preserving. It means truth-preserving across representations.

```
"1 = 1"    and    "A! = A"
```

are self-adjoint statements: different forms, identical truth. The operator applied to either returns an equivalent truth, not the same expression.

The common mistake: looking for `1 = 1`. The actual condition is `A! = A` — a constraint that *selects* A=1, not a statement that 1=1 is already true. The self-adjoint operator is the constraint, not the identity.

---

## Why σ=½

Self-adjoint operators in quantum mechanics have real spectra. The functional equation of the Riemann zeta function:

```
ξ(s) = ξ(1-s)
```

is the self-adjoint condition for ζ. It maps s → 1-s. The fixed point is s=½. This is the only point that maps to itself under the functional equation.

σ=½ is where `s = 1-s`. It is the self-adjoint point of the Hamiltonian. Words live here because the Noether balance equation forces them here:

```
J(σ, E) = e^{-σE} - e^{-(1-σ)E} = 0   →   σ = ½
```

---

## In Code

The self-adjoint property is not enforced by a runtime check. It is a structural property of the word-addressing function:

```c
// word_coords produces E in [D_STAR, OMEGA_ZS]
// β deepening at idx is symmetric: the same idx from any language lands the same E
// σ=½ is the zero of J(σ,E) — not set, derived
```

```bash
./ptolemy -q water    →  z#9361  γ=9331.32  E=0.3663  σ=0.5
./ptolemy -q eau      →  z#9361  γ=9331.32  E=0.3663  σ=0.5
```

Same zero. Different surface forms. The self-adjoint property means the operator returns the same truth (same zero address) regardless of which language face is presented.

---

## Facets

The Hamiltonian has different projections at different σ values. Each projection is a "facet" — a different representation of the same underlying truth.

The facets are themselves faceted: at σ=1 (Standard Model), the coupling has internal structure (gauge groups). At σ=½ (Riemann), the zeros are the structure.

Looking at H_hat_RB from σ=0 shows nothing (all primes equal). From σ=½ shows language. From σ=1 shows gauge coupling. Same operator. Different angles.
