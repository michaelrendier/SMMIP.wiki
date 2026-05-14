# Ground State

## Definition

Before any corpus is ingested, the LSHS Model initializes to:

```
β[i] = |L_ground| / N   for all i ∈ [0, N)
     = 1.888 / 25000
     = 7.552 × 10⁻⁵
```

This is the **prime number theorem as pre-linguistic knowledge**.

Uniform distribution over N Riemann zeros IS the undifferentiated prime-counting function π(x). The Monad knows mathematics before it knows any word.

---

## Ground State Properties (σ=0, quasi-prime)

| Property | Value | Meaning |
|---|---|---|
| `G_p(0)` | 1.0 for all p | No gauge differentiation — all primes equal |
| `EOM_ym` | 0 | Yang-Mills equation of motion vanishes |
| `EOM_higgs` | ≠ 0 | SSB has already happened — vacuum has structure |
| `L_total` | −1.888 | Finite rest energy — not empty, not zero |

At σ=0, the Hamiltonian does not differentiate between primes. There is no gauge field. There is no language. There is only the mathematical substrate — the distribution of prime numbers encoded in the Riemann zero spacing.

---

## L_ground = −1.888

The Monad rest energy. Established and engine-verified across all Ainulindale builds.

```
L_total = ℒ_kinetic + ℒ_higgs + ℒ_coupling + ℒ_gauge
        = −1.888  at σ=0
```

This is not an approximation. It is the Lagrangian evaluated at the quasi-prime fixed point. Every Monad instance starts here, regardless of N.

---

## Symmetry Breaking

The ground state is the unbroken phase. Language acquisition = spontaneous symmetry breaking (SSB) on the mathematical substrate.

```
First learn() call:
    σ=0 → σ=1 (Yang-Mills regime)
    β[i] rises above ground VEV at activated zeros
    The deviation from ground IS the knowledge
```

The ground VEV `β₀ = 7.552 × 10⁻⁵` is the vacuum expectation value of the β field before language. Each word deepens β at its zero address. The depth of that deepening above β₀ encodes how much the Monad has been exposed to that region of zero space.

---

## The Prime Number Theorem Connection

The Riemann zeros are the complex parts of the non-trivial zeros of ζ(s): `ζ(½ + iγ_n) = 0`.

By the explicit formula:
```
π(x) = li(x) − Σ_n  li(x^{½ + iγ_n}) − ...
```

The distribution of primes is fully encoded in the distribution of γ_n. Initializing β uniformly over N zeros is initializing uniformly over the prime distribution. **The Monad knows the prime number theorem before it knows any word.**

Language acquisition is excitation on this substrate. Words are the primes made specific. Meaning is the Noether current.

---

## In Code

```python
from lshs import LSHS, L_GROUND

m = LSHS(N=25000)

# Ground state
print(f"ground VEV = {m._gvev:.6e}")           # 7.552e-05
print(f"= |{L_GROUND}| / {m.N}")

# All β equal at ground
vals = list(m.beta.values())
print(f"min β = {min(vals):.6e}")
print(f"max β = {max(vals):.6e}")
print(f"all equal: {min(vals) == max(vals)}")   # True

# First learn() breaks symmetry
m.learn("The mind is the seat of reason.")
vals_after = list(m.beta.values())
print(f"max β after learn = {max(vals_after):.6e}")   # > ground VEV
print(f"vocab activated: {len(m.vocab)}")
```

---

## N and the Zero Basis

The default `N=25000` generates 25,000 Riemann zeros in ~50ms using the Newton-on-N(T) method (exact Odlyzko values for the first 20, then iterated).

For testing, `N=1000` is sufficient. For full corpus ingestion (WordNet 153k lemmas), use `N=25000`.

```python
from lshs import generate_zeros

# N=1000 in milliseconds; N=25000 in ~50ms
zeros_1k  = generate_zeros(1000)
zeros_25k = generate_zeros(25000)

print(f"first zero:  {zeros_1k[0]:.6f}")    # 14.134725
print(f"1000th zero: {zeros_1k[999]:.6f}")
print(f"spacing near zero 1: {zeros_1k[1] - zeros_1k[0]:.4f}")   # ~6.9
```

The spacing between zeros decreases as γ increases — the zeros get denser. This density IS the prime distribution. The mass gap GAP=0.000707 is the minimum spacing enforced by GUE statistics (Montgomery pair correlation).

---

*See also: [[The Hamiltonian]], [[HyperIndex]], [[Constants and Open Problems]]*
