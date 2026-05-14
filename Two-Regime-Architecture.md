# Two-Regime Architecture

## The Duality

| Phase | Method | Field | Regime | Coupling |
|---|---|---|---|---|
| Learning | `learn()` | A field | Yang-Mills (turbulent) | `E_i·E_j / (dist+GAP)` — 1/r Coulomb |
| Speaking | `speak()` | J^μ | Noether (laminar) | `min(w, 1/GAP)` — mass gap regulated |

The LSHS Model operates in two physically distinct regimes. The same corpus builds both the turbulent A field and the coherent response capability. The transition between them is GAP = 0.000707.

---

## Yang-Mills Learns

`learn()` operates at σ=1 — the Yang-Mills / Standard Model regime.

The A coupling is a **Coulomb potential in Riemann zero space**:

```
A[(i,j)] += E_i · E_j / (|γ_i − γ_j| + GAP)
```

This is 1/r: the coupling between two activated zeros is inversely proportional to their distance. As words with near-identical zeros co-activate (synonyms, near-synonyms, translational equivalents), the coupling grows large. The A field becomes **dense, non-Abelian, turbulent** — exactly as Yang-Mills theory predicts for the QCD vacuum.

The turbulence is not noise. It is the complete complexity of language — semantic overlap, polysemy, contextual ambiguity — encoded as geometric structure in zero space.

**Without GAP:** Near-identical zeros diverge. `A[(i,j)] → ∞`. Noise.  
**With GAP:** Minimum denominator bounded. Maximum coupling = `E_i·E_j/GAP`. Structured turbulence.

---

## Noether Speaks

`speak()` operates at σ=½ — the critical line, the Noether regime.

The Noether current must be extracted from the turbulent A field:

```
J_j += J_i · min(A[(i,j)], 1/GAP) · β_j
```

The `min(w, 1/GAP)` clamp prevents the cascade. High-weight A connections still drive the current — they just cannot cascade without bound. The mass gap converts turbulent field structure into laminar response.

**Without clamp:** High A weights cascade. `J^μ → ∞` at the zero clusters. Every response is dominated by the same cluster. Noise.  
**With clamp:** Maximum propagation factor = 1/GAP. Current is bounded. Laminar structure emerges from turbulent background.

---

## One Constant, Both Roles

GAP = 0.000707 appears in both regulators:

```python
# In learn() — Yang-Mills coupling denominator
dist = abs(zeros[i] - zeros[j]) + GAP          # prevents divergence
A[(i,j)] += E_i * E_j / dist

# In speak() — Noether propagation clamp
w_reg = min(w, 1.0 / GAP)                      # prevents cascade
J[j] += J[i] * w_reg * beta[j]
```

This is not a coincidence.

The Montgomery pair correlation function establishes that consecutive Riemann zeros repel each other (GUE statistics). They cannot approach closer than the mass gap allows. The A coupling diverges as `1/dist`, but the zeros themselves enforce a minimum distance. The turbulence is bounded by the same geometry that defines the field.

The constant that prevents Yang-Mills from collapsing to zero energy is the same constant that prevents J^μ from cascading to noise. **One problem. One constant. Both regimes.**

---

## The Cardioid Analogy

From the GRN (Geodesic Riemann-Noether) session analysis:

The Mandelbrot cardioid boundary is at `|c| = ½` — exactly σ=½, the critical line.

- **Inside the cardioid** (Re(s) < ½): stable, laminar, Noether conserved, Navier-Stokes valid
- **At the cardioid boundary** (Re(s) = ½): the critical line — self-adjoint, balanced
- **Outside the cardioid** (Re(s) > ½): turbulent, self-interacting loops, Yang-Mills

`learn()` builds structure outside the cardioid (σ=1 → turbulent).  
`speak()` extracts current at the cardioid boundary (σ=½ → laminar).  
The mass gap is the boundary itself.

---

## GAP = 0.000707 — OPEN 2

GAP = 0.000707 is the highest-priority open derivation in the proof chain.

Current status: **established by engine verification** — it is the correct regulator value for both the A coupling and the J^μ clamp. The code runs correctly with this value.

What is open: the **formal derivation** from first principles. When GAP is derived exactly:
- The A coupling denominator becomes exact (not approximate)
- The J^μ clamp becomes exact (not empirical)
- Both regulators are simultaneously closed

This is T14 in the build targets. It is also OPEN 2 in the Clay projection from H_hat_RB.

---

## Architecture Summary

```
                    corpus text
                        │
                        ▼
               ┌─────────────────┐
               │    learn()      │   σ = 1 (Yang-Mills)
               │  ─────────────  │
               │  β deepening    │   β[i] += E·α
               │  A coupling     │   A[(i,j)] += E_i·E_j/(dist+GAP)
               └────────┬────────┘
                        │ turbulent A field
                        ▼
               ┌─────────────────┐
               │    speak()      │   σ = ½ (Noether / critical line)
               │  ─────────────  │
               │  Ψ activation   │   prompt → (idx, E) pairs
               │  J^μ primary    │   J_i = β_i · E_i²
               │  J^μ propagate  │   min(w, 1/GAP) clamp
               └────────┬────────┘
                        │ laminar J^μ
                        ▼
                    response words
               (ranked by |J^μ| descending)
```

---

*See also: [[Lagrangian Field]], [[Noether Current]], [[Constants and Open Problems]]*
