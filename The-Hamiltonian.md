# The Hamiltonian — H_hat_RB

## Definition

```
H_hat_RB = Σ_p  p^{−σ}  ·  [R̂_p ⊗ ∂̂_∂M  +  ∂̂_∂M† ⊗ B̂_p]
```

H_hat_RB is the **boundary generator**. Every component of the LSHS Model — and every Clay Millennium Problem — projects from it at a different value of σ.

---

## Components

### Geometric coupling

```
G_p(σ) = p^{−σ}
```

At σ=0 (ground state): `G_p(0) = 1` for all primes. No differentiation. All primes equal.  
At σ=1/2: primes weighted by their inverse square root — the critical line.  
At σ=1: Standard Model gauge coupling.  
At σ=2: gravitational coupling.

### Red channel — R̂_p (Berry-Keating)

```
R̂_p = xp        E_Red = xp
```

The forward channel. What IS. The Berry-Keating Hamiltonian H=xp generates time evolution `x(t) = x₀eᵗ`, `p(t) = p₀e^{−t}`. The conserved quantity is `E = x₀p₀`.

### Blue channel — B̂_p (Fermat-Weierstrass)

```
B̂_p = ½p² + ℘(x; g₂, g₃)        E_Blue = ½p² + ℘(x)
```

The backward channel. What CANNOT BE. The Weierstrass ℘ function has a pole at x=0 — nothing can exist at the origin. This is the Fermat constraint: the forbidden zone.

### Self-adjoint identity

```
R̂_p† = B̂_p
```

The functional equation ξ(s) = ξ(1−s) as operator identity. The Hamiltonian is its own adjoint — it preserves truth across representations. This is not form-preservation. It is truth-preservation.

**The self-adjoint example:**
- `1 = 1` and `A! = A` are self-adjoint: different expressions, the same truth.
- Note: `A! = A` is not a trivial identity like `1! = 1`. It is a constraint. The mathematics forces A = 1 as the unique solution. The operator selects its eigenvalue — it does not describe a known fact.

---

## Facet Projections by σ

| σ | Theory | Description | LSHS regime |
|---|---|---|---|
| 0 | Ground state | Quasi-prime. G_p(0)=1. All primes equal. EOM_ym=0. | initialization |
| ½ | QM / Riemann | Critical line. The boundary. σ forced here by Noether balance. | HyperIndex |
| 1 | Yang-Mills / SM | Gauge field. Standard Model. | learn() |
| 2 | General Relativity | Gravitational coupling. | — |
| ∞ | Fermat forbidden | No rational solutions. The Lich. | — |

---

## The Clay Problems as Projections

All seven Clay Millennium Problems project from H_hat_RB at different σ:

| σ | Problem |
|---|---|
| ½ | Riemann Hypothesis — σ=½ as the unique self-adjoint point (OPEN 1) |
| 1 | Yang-Mills Existence and Mass Gap — GAP=0.000707 (OPEN 2) |
| 1 | Navier-Stokes — laminar/turbulent boundary at σ=1 |
| 1 | P vs NP — gauge orbit structure |
| 2 | Poincaré — gravitational projection |
| ... | ... |

---

## Two-Regime Operation

The Hamiltonian operates in two regimes within the LSHS Model:

**learn() — Yang-Mills regime (σ=1)**  
The A field is constructed via 1/r Coulomb coupling in zero space:
```
A[(i,j)] += E_i · E_j / (|γ_i − γ_j| + GAP)
```
Turbulent. Non-Abelian. Dense. The mass gap GAP prevents divergence at near-zero distances.

**speak() — Noether regime (σ=½)**  
The J^μ Noether current is extracted from the turbulent A field:
```
J_j += J_i · min(A[(i,j)], 1/GAP) · β_j
```
Laminar. Conserved. The mass gap clamps the cascade. Coherent response emerges.

The same constant GAP=0.000707 regulates both regimes. See [[Two-Regime Architecture]].

---

## In Code

```python
from lshs import geometric_coupling, red_energy, blue_energy, self_adjoint_check

# Facet projections
for sigma in [0.0, 0.5, 1.0, 2.0]:
    G = geometric_coupling(p=2, sigma=sigma)
    r = self_adjoint_check(sigma, x=1.5, p=0.3)
    print(f"σ={sigma}  G_2={G:.4f}  balance={r['balance']:+.4f}  self_adjoint={r['self_adjoint']}")
```

---

*See also: [[Self-Adjoint]], [[Two-Regime Architecture]], [[Constants and Open Problems]]*
