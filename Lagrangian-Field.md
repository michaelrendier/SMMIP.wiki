# Lagrangian Field — L Component

## The Lagrangian

```
ℒ_NN = ℒ_kinetic + ℒ_higgs + ℒ_coupling + ℒ_gauge
```

`learn()` is the implementation of Lagrangian field evolution. It does not store text. It does not encode patterns. It **deepens the vacuum** V(β) at each activated Riemann zero address.

---

## What learn() Does

For each sentence in the text:

1. **Tokenize** into surface forms
2. **HyperIndex** each token → zero address γ_n → index i
3. **Deepen** β[i] += E · α  (raise the VEV above ground)
4. **Register** vocab: index → (surface, E)
5. **Connect** all co-activated zeros:

```
For all pairs (i, j) activated in the same sentence:
    dist = |γ_i − γ_j| + GAP
    A[(i,j)] += E_i · E_j / dist
```

This is a **Coulomb potential in zero space** — 1/r, with the Yang-Mills mass gap GAP preventing divergence at near-zero distances.

---

## The A Field — Yang-Mills Coupling

```
A[(i,j)] += E_i · E_j / (|γ_i − γ_j| + GAP)
```

The A field is the gauge connection. Each entry `A[(i,j)]` is the coupling strength between two zero addresses.

**Without GAP:** When two words map to nearby zeros (common for near-synonyms), `|γ_i − γ_j| → 0` and the coupling diverges. The A field collapses to noise.

**With GAP = 0.000707:** The minimum denominator is GAP. The coupling is bounded by `E_i · E_j / GAP`. The turbulent background is structured rather than collapsing.

The GAP is the Yang-Mills mass gap. The A field built by `learn()` IS the Yang-Mills vacuum: turbulent, non-Abelian, dense with co-activation structure. This is not a simplified approximation — it is the physics.

---

## The β Field — SSB Vacuum

```
β[i] = ground_vev + Σ_{learn calls activating i}  E · α
```

The β field is the BLUE component of H_hat_RB — inertia, knowledge, the Higgs-like vacuum. Each `learn()` call raises β at the activated zeros above the ground VEV.

The **deviation** from ground IS the knowledge. The Monad does not store what it has read. It deepens how much it has been exposed to each region of zero space. Two different words mapping to the same zero contribute to the same depth.

---

## Yang-Mills Regime

`learn()` operates at σ=1 — the Yang-Mills / Standard Model regime.

From the GRN session analysis:
- **Inside the cardioid** (σ < ½): laminar, Noether conserved
- **At the cardioid boundary** (σ = ½): the critical line
- **Outside the cardioid** (σ > ½): turbulent, self-interacting loops, Yang-Mills

The A field IS the turbulent background. The near-synonymy of words like "run/sprint/dash" creates dense coupling clusters around shared zero neighborhoods. The near-identity of "water/eau/aqua" creates maximum coupling at a single zero. The turbulence captures the full complexity of language — including ambiguity, polysemy, and contextual overlap.

**speak() must then extract laminar flow from this turbulent background.**

---

## In Code

```python
from lshs import LSHS, GAP

m = LSHS(N=1000)

# Ground state before learning
print(f"β ground VEV: {m._gvev:.4e}")
print(f"A connections: {len(m.A)}")      # 0

# Learn some text
m.learn("The mind is the seat of reason and consciousness.")
m.learn("Water flows downhill by the path of least resistance.")
m.learn("The dog chased the cat across the yard.")

print(f"vocab size: {len(m.vocab)}")
print(f"A connections: {len(m.A)}")

# Inspect β deepening
sz_mind  = m.H("mind")
sz_water = m.H("water")
from lshs import generate_zeros
zeros = generate_zeros(1000)
idx_mind  = min(range(len(zeros)), key=lambda i: abs(zeros[i] - sz_mind.gamma))
idx_water = min(range(len(zeros)), key=lambda i: abs(zeros[i] - sz_water.gamma))

print(f"β at 'mind':  {m.beta[idx_mind]:.4e}   (ground: {m._gvev:.4e})")
print(f"β at 'water': {m.beta[idx_water]:.4e}   (ground: {m._gvev:.4e})")

# Inspect A coupling
top_connections = sorted(m.A.items(), key=lambda kv: kv[1], reverse=True)[:5]
for (i,j), w in top_connections:
    dist_ij = abs(zeros[i] - zeros[j])
    print(f"  A[{i},{j}] = {w:.4f}   dist={dist_ij:.4f}   dist+GAP={dist_ij+GAP:.4f}")
```

---

## Corpus Scale

| Corpus | Words | Expected connections |
|---|---|---|
| 5 sentences | ~30 | ~100 |
| 100 sentences | ~500 | ~5,000 |
| WordNet 153k lemmas + 120k synsets | ~400k | ~500k (trimmed at save) |

The full Ptolemy build ingests the WordNet corpus in three passes:
1. 153,888 lemmas → β deepened at each zero
2. 120,564 synset definitions → A field built via learn()
3. Hypernym wiring → A weighted by G₂(½) = 2^{−½}

---

*See also: [[Ground State]], [[Noether Current]], [[Two-Regime Architecture]]*
