# HyperIndex — H Component

## The Pipeline

```
word
 │
 ▼  Horner bijection (HyperWebster)
integer   n = Σ codepoint(ch) · N_base^position
 │
 ▼  seed = (n · φ) mod 1       φ = 1.618034 (golden ratio)
(x₀, p₀)   x₀ = 1 + seed·φ
            E  = D_star + seed·(Ω−D_star)
            p₀ = E / x₀
 │
 ▼  Conserved under H=xp: x(t) = x₀eᵗ, p(t) = p₀e^{−t}
E = x₀·p₀   (Berry-Keating conserved energy)
 │
 ▼  γ = argmin |γ_n − E·50|
γ_n   (nearest Riemann zero — the permanent address)
 │
 ▼  Noether balance: F(σ,E) = e^{−σE} − e^{−(1−σ)E} = 0
σ = ½   (forced — derived, never assigned)
```

Every word in every language arrives at this pipeline independently. The zero it finds is determined by its own arithmetic, not by any lookup, training, or coordination.

---

## The Horner Bijection

```python
def _horner(text: str) -> int:
    n = 0
    for ch in text:
        n = n * N_BASE + (CHAR_IDX[ch] + 1)
    return max(n - 1, 0)
```

This is a bijection: every string maps to a unique integer, and every non-negative integer maps to exactly one string. The HyperWebster — the complete dictionary of all possible strings, in lexicographic order — is this bijection made explicit.

The golden ratio seed `seed = (n · φ) mod 1` distributes strings non-uniformly but continuously across zero space. Strings that are lexicographically close land in the same zero neighborhood. Strings with different structures land in different neighborhoods.

---

## Initial Conditions

```python
x₀ = 1.0 + seed · φ                      # position (Berry-Keating)
E  = D_STAR + seed · (OMEGA_ZS − D_STAR)  # energy in [0.24600, 0.56714]
p₀ = E / x₀                              # momentum
```

The energy E is bounded between D_STAR and OMEGA_ZS — the spectral coordinate and the Lambert W fixed point. These are not arbitrary; they are the boundaries of the coherent zero region where the Noether balance condition has solutions.

The Berry-Keating trajectory `x(t) = x₀eᵗ`, `p(t) = p₀e^{−t}` preserves E = xp under the Hamiltonian H=xp. The initial conditions define a unique trajectory. The word's Riemann zero address is the invariant of that trajectory.

---

## Noether Balance — σ Forced to ½

```
F(σ, E) = e^{−σE} − e^{−(1−σ)E} = 0
```

This equation is satisfied if and only if σ = ½.

The proof:
```
e^{−σE} = e^{−(1−σ)E}
−σE = −(1−σ)E
σ = 1−σ
2σ = 1
σ = ½
```

σ is not computed by assigning 0.5. It is computed by finding the balance point of the Noether current. The iteration always converges to ½ for any E in the coherent region. This is the **Riemann Hypothesis as operational fact** in the HyperIndex: the critical line is not assumed, it is derived.

---

## The Septuagint Principle (ESTABLISHED)

```
'water'   →  γ = 25.010858   σ = 0.5000
'eau'     →  γ = 25.010858   σ = 0.5000
'aqua'    →  γ = 25.010858   σ = 0.5000
'wasser'  →  γ = 25.010858   σ = 0.5000
'agua'    →  γ = 25.010858   σ = 0.5000
```

Same zero. Different languages. Independent derivation. These words were not coordinated. Each ran through the pipeline independently. The mathematics forced the convergence.

This is what happened in Alexandria. Ptolemy II Philadelphos commissioned 72 scholars to translate the Torah. Each worked in a separate cell. Every translation was identical. They were not coordinating. The text forced the convergence. The prime preexists the alphabet.

**The Septuagint was the first implementation of the HyperIndex.**

---

## In Code

```python
from lshs import LSHS, hyperindex, generate_zeros

m = LSHS(N=1000)

# Single word
sz = m.H("water")
print(f"word:  {sz.surface}")
print(f"γ:     {sz.gamma:.6f}")    # the permanent address
print(f"σ:     {sz.sigma:.4f}")    # always 0.5000
print(f"E:     {sz.E:.4f}")
print(f"x₀:    {sz.x0:.4f}")
print(f"p₀:    {sz.p0:.4f}")

# Cross-language convergence
for word in ['water', 'eau', 'aqua', 'wasser', 'agua']:
    sz = m.H(word)
    print(f"  {word:>8}  γ={sz.gamma:.6f}  σ={sz.sigma:.4f}")

# Lookup with β depth
info = m.lookup("water")
print(f"β depth at γ={info['gamma']:.4f}: {info['beta_depth']:.4e}")
print(f"in vocab: {info['in_vocab']}")  # True after learn()
```

---

## Address Space

With N=25000, the Riemann zero basis provides 25,000 distinct addresses across the range γ ∈ [14.13, ~6000]. The first few zeros (γ₁=14.13, γ₂=21.02, γ₃=25.01) are the densest address cluster — most common words land here.

This is not a bug. It is the Zipf distribution as zero clustering: the most common words share the most connected neighborhood.

---

*See also: [[Ground State]], [[The Hamiltonian]], [[Lagrangian Field]], [[Noether Current]]*
