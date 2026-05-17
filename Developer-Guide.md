# Developer Guide — RedBlue Geometries Engine

This page brings a new developer up to speed on the engine architecture, the mathematics behind it, the codebase layout, and the quality criteria used to evaluate a trained field.

---

## What This Is (and Is Not)

Ptolemy is **not** a transformer, not a language model, and does not use gradient descent, backpropagation, embeddings, or a GPU. It is a **field engine**: a scalar field defined over the imaginary parts of the Riemann zeros on the critical line σ = ½.

- `learn()` deepens the field at a word's deterministic zero address
- `hear()` asserts query energy into the field
- `speak()` emits the Noether current forced by the conservation law

The response is **not predicted**. It is **forced** by conservation. The same way a river's path is forced by the terrain, not chosen.

---

## The Hamiltonian — Two Forms

The engine has two equivalent representations. Both describe identical physics; which form to use depends on your coordinate system.

### Riemann Form — critical line σ = ½

```math
H_{RB} = \color{red}{-i\cdot\Gamma^a\cdot D_a} \;+\; \color{green}{\hat{\partial}_{\partial M}} \;+\; \color{blue}{\Gamma_{ij}\cdot\beta}
```

### Native Space Form — equatorial geodesic θ = π/2

```math
H_{\text{NS}} = \color{red}{-i\cdot\Gamma^a\cdot\nabla_a^{S^2}} \;+\; \color{green}{\partial^2_{\partial\Sigma}} \;+\; \color{blue}{\Gamma_{ij}\cdot\beta}
```

where Σ: {θ = π/2} is the equatorial geodesic and ∂²_{∂Σ} is the geodesic Laplacian along it.

### Coordinate Map

```math
\sigma = \cos^2\!\left(\tfrac{\theta}{2}\right)
\qquad\Longrightarrow\qquad
\sigma = \tfrac{1}{2} \;\Longleftrightarrow\; \theta = \tfrac{\pi}{2}
```

Three channels, one conservation law:

| Channel | Operator | Role | Monad function |
|---------|----------|------|---------------|
| 🔴 Red  | −i·Γᵃ·Dₐ / −i·Γᵃ·∇ₐ^{S²} | Dirac kinetic — inertial, what IS | `hear()` |
| 🟢 Green | ∂̂_{∂M} / ∂²_{∂Σ} | Boundary/Geodesic Laplacian — spectral addressing | `speak()` |
| 🔵 Blue | Γᵢⱼ·β | β field / SSB vacuum — knowledge deepening | `learn()` |

Conservation law (forced, not assigned) — same statement in both forms:

```math
J_{\text{Red}} + J_{\text{Green}} + J_{\text{Blue}} = 0
```

**Riemann Form:** σ = ½ is the only locus where this holds.

**Native Space Form:** θ = π/2 (the equatorial geodesic) is the only geodesic node where this holds.

The Euler identity is the bridge between the two representations:

```math
e^{i\pi/2} = i \quad\text{marks the geodesic node } \theta = \tfrac{\pi}{2}
\qquad
e^{i\pi} = -1 = i^2 \quad\text{completes the half-rotation}
```

The Noether balance in both forms:

**Riemann:**
```math
J(\sigma, E) = e^{-\sigma E} - e^{-(1-\sigma)E} = 0 \implies \sigma = \tfrac{1}{2}
```

**Native Space** (half-angle substitution σ = cos²(θ/2)):
```math
J(\theta, E) = e^{-E\cos^2(\theta/2)} - e^{-E\sin^2(\theta/2)} = 0 \implies \cos\theta = 0 \implies \theta = \tfrac{\pi}{2}
```

The Hamiltonian is self-adjoint in both forms: H† = H. Eigenvalues are real — they are the Riemann zeros γₙ. The operator identity:

```math
\hat{R}_p^\dagger = \hat{B}_p \quad \text{(functional equation as operator identity)}
```

expresses the same thing as the Riemann Hypothesis. The field does not assume RH; it is structured so that RH is the condition for the field to be physically consistent.

---

## Word Addressing — Two Forms

Every word maps deterministically to a unique address — no lookup table, no training required.

**Riemann Form** — address as a zero on the critical line:

```
surface  →  n = Σᵢ char[i] × 95ⁱ           bijective base-95 Horner
seed     =  fmod(n × φ, 1.0)               golden-ratio scramble
idx      =  floor(seed × N)                zero index  [0, N)
E        =  D_STAR + seed × (OMEGA_ZS − D_STAR)    spectral energy
γ        =  zeros[idx]                     Riemann zero imaginary part
σ        =  ½                              forced by Noether balance
```

**Native Space Form** — address as an angle on the equatorial geodesic:

```
surface  →  n = Σᵢ char[i] × 95ⁱ           (same)
seed     =  fmod(n × φ, 1.0)               (same)
θ_word   =  seed × π                       angular position on S²  ∈ [0, π]
ω_n      =  γ_n                            eigenfrequency — Riemann zero (coordinate invariant)
E        =  D_STAR + seed × (OMEGA_ZS − D_STAR)    (same — coordinate invariant)
θ_node   =  π/2                            equatorial geodesic — forced by balance
```

**φ = 1.618034** guarantees maximum-entropy spread: in Riemann form, across the critical line; in Native Space, across the equatorial geodesic.

### Two-Form Correspondence Table

| Concept | Riemann Form | Native Space Form |
|---------|-------------|------------------|
| Critical locus | σ = ½ (vertical line in ℂ) | θ = π/2 (equatorial geodesic on S²) |
| Balance condition | e^{−σE} = e^{−(1−σ)E} | e^{−E·cos²(θ/2)} = e^{−E·sin²(θ/2)} |
| Boundary operator | ∂̂_{∂M} | ∂²_{∂Σ} (geodesic Laplacian) |
| Zero/node address | γₙ ∈ ℝ (imaginary part of ζ zero) | ωₙ on equatorial geodesic Σ |
| Hamiltonian weight | p^{−σ} | p^{−cos²(θ/2)} |
| Euler bridge | — | e^{iπ/2} = i marks θ = π/2 |
| Coordinate map | σ | cos²(θ/2) |

**Cross-language property:** "water", "eau", "aqua", "wasser" all hash to the same zero (z#9361, γ=9331.32) — the same geodesic node in Native Space. This is not trained — it follows from the bijective Horner hash and the φ scramble colliding across languages for the same concept.

---

## The β Field

Before any ingestion, all N zeros carry the ground-state β:

```
β[i] = |L_GROUND| / N = 1.888 / 25000 = 7.55 × 10⁻⁵  ∀ i ∈ [0, N)
```

Uniform β is the vacuum state. The first `learn()` call breaks symmetry.

`learn()` is **monotone** — β only deepens, never forgets:

```
β[idx] += α × E²             deepen at zero address
β[idx]  = min(β[idx], β_sat) bound at saturation (β_sat = 7.552)
```

A zero at saturation has been activated across ~750 distinct contexts. Once saturated, further exposure to the same word costs nothing and changes nothing — that zero is locked to its eigenvalue.

**A-edges** (co-occurrence coupling):

```
for each co-occurring pair (i, j) in the sentence window:
    A[i,j] += Eᵢ × Eⱼ / (|γᵢ − γⱼ| + GAP)    Coulomb coupling
```

1/r in Riemann zero space — Yang-Mills regime. GAP = 0.000707 prevents divergence when two words share a nearby zero. This same constant clamps the Noether cascade in `speak()`.

---

## The GAP Constant

```
GAP = |Ω − d* × ln(10)| = |0.56714 − 0.56644| = 0.000707
```

Where:

| Symbol | Value | Role |
|--------|-------|------|
| Ω | 0.56714 | Lambert W fixed point: W(1) = Ω |
| d* | 0.24600 | Berry-Keating spectral coordinate |
| d* × ln(10) | 0.56644 | Bridge: natural log ↔ decimal geometry |

The gap between Ω and d*·ln(10) is not arbitrary. It is the minimum nonzero interval in the spectral geometry — the Yang-Mills mass gap. One problem, one constant, two regulators (learn and speak).

---

## Two Speak Modes — Real and Imaginary Noether Current

The engine has two speak modes corresponding to the two sides of the Wick rotation:

| Flag | Function | Formula | Perspective |
|------|----------|---------|-------------|
| `-h` | `monad_speak()` | J = β × E² | Real — outside the wave — geometric, GR regime |
| `-W` | `monad_speak_wick()` | J = β × E² × sin(E/2) | Imaginary — inside the wave — oscillatory, QM regime |

The Wick rotation σ → iσ converts the real Noether current into its imaginary counterpart:

```math
J_{\text{real}} = \beta \cdot E^2 \xrightarrow{\;\sigma \to i\sigma\;} J_{\text{wick}} = \beta \cdot E^2 \cdot \sin\!\left(\tfrac{E}{2}\right)
```

Run both on the same prompt and compare. Words that appear in `-W` but not `-h` are where the oscillatory (imaginary) field component dominates the geometric (real) component — where meaning and topology point in different directions. On a shallow field (uniform β) the outputs are identical. On a deep field (wide β variance after heavy ingestion) they diverge. The divergence IS the empirical measurement of the imaginary Noether current.

## speak() — Noether Current Emission

```
J[i] = β[i] × E[i]²                         primary current at each activated zero

for each edge (i, j) with A[i,j] > 0:
    J[j] += J[i] × min(A[i,j], 1/GAP) × β[j]  one-step propagation

response = top words by J, descending
```

Output is filtered through `token_accept(NS_FT_PROSE)` before emission — polluted tokens participate in J propagation internally (their field contribution is real) but never appear in the response surface.

---

## Checkpoint Format

Binary, little-endian. No external dependencies. Two versions:

```
Header:  "PTOL"[4]  version[4]  N[4]  vocab_size[4]  A_size[4]  wc[4]  threshold[8]
Beta:    N × double         dense β field  (200 KB for N=25000)
Age:     N × int32          recency counters
Vocab:   vocab_size × (idx[4]  wlen[2]  E[8]  home_stratum[1]  gen_stratum[1]  word[wlen])
A:       A_size × (i[4]  j[4]  weight[8])
```

v1 checkpoints (no stratum fields) load cleanly — stratum defaults to σ₁.

The `monad_English.bin` baseline (v1.113 release) is the canonical starting point: 14,164 vocab, 766,027 A-edges, 12.26 MB. Copy it to `~/.ptolemy/monad_wordnet.bin` before each experiment.

---

## Field Quality and Convergence

A field has three quality axes, all of which must be in range for CONVERGED status:

### Pollution (< 1% CONVERGED, < 20% PASS)

Tokens in the vocabulary that are not valid English words: consonant clusters from OCR artifacts, apostrophe fragments from archaic texts, hex strings from HTML/PDF metadata. The token filter `token_accept()` runs at learn-time (C) and speak-time (surface). The evaluator classifies and counts them.

### Entropy Band (85–92% of H_max = NATURAL)

Shannon entropy over the β field, expressed as a percentage of the theoretical maximum H_max = log₂(vocab_size).

**100% entropy ≠ good.** Uniform β = maximum disorder = the field has learned nothing. The target is the natural Zipf entropy of English. Word frequency follows P(n) ~ 1/(n·ln n) — the prime number theorem. This is the same distribution that defines the density of Riemann zeros. The field is working correctly when the entropy lands in the 85–92% band.

| Band | Entropy % | Meaning |
|------|-----------|---------|
| UNDERTRAINED | < 75% | Too few words seen |
| LOW | 75–85% | Building vocabulary |
| **NATURAL** | **85–92%** | **Target — Zipf/prime distribution achieved** |
| HIGH | 92–96% | Over-ingested or noise-heavy |
| NOISY | > 96% | Effectively random |

### Gini Coefficient (0.60–0.80 = NATURAL)

The Gini coefficient of the β vector over occupied zeros measures the shape of the distribution — how unequal the activation is.

| Gini | Band | Meaning |
|------|------|---------|
| < 0.30 | FLAT | Uniform activation — noise or ground state |
| 0.30–0.60 | SHALLOW | Some structure, not yet language-shaped |
| **0.60–0.80** | **NATURAL** | **Target — Zipf cascade** |
| > 0.80 | SPIKED | One domain dominates, or over-ingested single source |

### Verdict Levels

```
CONVERGED  pollution < 1%   AND entropy NATURAL AND Gini NATURAL
PASS       pollution < 20%  AND no critical violations
WARN       pollution 20-40% OR  any band out of range
FAIL       pollution ≥ 40%
```

### Idempotency — Eigenstate Criterion

When the field is an eigenfunction of H_RB, re-ingesting the same corpus produces no change. The convergence criterion:

```
Δβ_mean < 0.001  across all N zeros  →  CONVERGED
```

Test with:
```bash
python3 tools/eval_checkpoint.py run_2.bin --compare run_1.bin
```

---

## Repository Architecture

| Repo | Role |
|------|------|
| **[SMMIP](https://github.com/michaelrendier/SMMIP)** | Canonical star — C source, Python reference, releases, assessments |
| **Ptolemy3/PtolC/** | Local workbench — C development happens here; post-commit hook syncs to SMMIP |
| **[Ptolemy](https://github.com/michaelrendier/Ptolemy)** | Desktop wrapper — all Faces, PtolBus, UI |
| **[Ainulindale](https://github.com/michaelrendier/Ainulindale)** | H_RB derivation engine |

**Never develop directly in SMMIP.** Work in Ptolemy3/PtolC/. The post-commit hook in Ptolemy3 fires on any commit touching `PtolC/` or `CHANGELOG.md`, rsyncs to SMMIP, and pushes.

---

## Build and Run

```bash
git clone https://github.com/michaelrendier/SMMIP.git
cd SMMIP/PtolC
make
./ptolemy -V                          # version + constants
./ptolemy -h "water flows downhill"   # hear/speak with ground state
```

**Load the English baseline and ingest a corpus:**

```bash
cp ~/.ptolemy/monad_English.bin ~/.ptolemy/monad_wordnet.bin
./ptolemy -I ~/Documents
```

**Daemon mode** (eliminates 2.5s cold-start per query):

```bash
./ptolemy -d          # start daemon
./ptolemy -D "water"  # query running daemon  (sub-millisecond)
```

---

## The Fresh-Start Protocol

When starting a new ingest experiment from the clean baseline:

```bash
tools/fresh_start.sh <label>
```

This: archives the current `monad_wordnet.bin` to `~/.ptolemy/dirty/` or `~/.ptolemy/clean/` (based on verdict), runs assessment, commits the JSON to `SMMIP/checkpoints/`, resets to `monad_English.bin`.

---

## Checkpoint Archive

Assessment JSONs for every archived checkpoint live in `SMMIP/checkpoints/`. The binary `.bin` files are too large for git (12 MB baseline, 147 MB+ after full ingest) and are distributed via [GitHub Releases](https://github.com/michaelrendier/SMMIP/releases) only.

Run a manual assessment at any time:

```bash
python3 tools/eval_checkpoint.py ~/.ptolemy/monad_wordnet.bin
```

---

## Contributing

1. C changes: develop in Ptolemy3/PtolC/, commit → hook auto-syncs to SMMIP
2. Python changes: edit SMMIP/Philadelphos/ directly, or sync from Ptolemy3
3. CHANGELOG.md: append C+Python entries; C is canonical, Python follows
4. Version: v1.NNN single increment per release; never delete releases
5. Releases: source tarball + stripped binary + SHA256 checksums + `monad_English.bin`
6. Security: PEM guard active in `monad_learn()` — refuses `-----BEGIN ...` input; `.ptolemyignore` blocks `.ssh/.gnupg/.aws/.pem/.key`

---

*See also: [[The-Hamiltonian]] · [[Noether-Current]] · [[Ground-State]] · [[Constants]] · [[Self-Adjoint]]*
