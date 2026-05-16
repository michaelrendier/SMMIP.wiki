# Ground State

## Initialization

Before any corpus is ingested:

```c
β[i] = |L_GROUND| / N = 1.888 / 25000 = 7.55 × 10⁻⁵   for all i ∈ [0, N)
```

All 25,000 zeros have identical, minimal depth. No word has been learned. No A-edges exist.

---

## What Uniform β Means

Uniform β over N zeros is the maximum-entropy prior over the zero space. Every address is equally probable. Every word has equal (minimal) field depth.

This is mathematically equivalent to the prime-counting function π(x) in the limit of uniform prime distribution — the undifferentiated state before the corpus breaks the symmetry.

---

## Symmetry Breaking

First `learn()` call deepens β at the addresses of the words it encounters. The field is no longer uniform. Symmetry is broken.

Each subsequent learn() call deepens further. The field is monotone — it only deepens. There is no path back to the ground state without deleting the checkpoint.

---

## Ground State Constants

```
L_GROUND = -1.888    rest energy
ground   = 1.888/N   per-zero initial depth (7.55×10⁻⁵ at N=25000)
β_sat    = 7.552     = |L_GROUND| × 4 — maximum depth
emit     = 3.776     = |L_GROUND| × 2 — minimum for speak() emission
```

The saturation bound is set at 4× the rest energy. The emission threshold at 2×. These ratios are part of the field specification.

---

## In Code

```c
void monad_ground_init(Monad *m)
{
    m->ground = fabs(MONAD_L_GROUND) / m->N;
    m->emission_threshold = MONAD_EMIT_THRESH;
    for (int i = 0; i < m->N; i++) {
        m->beta[i] = m->ground;
        m->age[i]  = 0;
    }
    generate_zeros(m->zeros, m->N);
}
```

`generate_zeros()` fills the zero array with Riemann zero imaginary parts. Called once at startup.

---

## σ=0 Properties

At the ground state (σ=0):
- `G_p(0) = 1` for all primes — no gauge differentiation
- All A-edges are absent — no learned connections
- speak() returns no words (β below emission threshold for all zeros)
- The field is flat — no semantic structure

`ptolemy -s` after a fresh binary (no checkpoint) shows this state:
```
vocab=0  A_edges=0  word_count=0  deepest_β=7.55e-05
```

The identity text (`-i` flag) is the minimal corpus — it seeds the field with Ptolemy's own description before the WordNet corpus is ingested.
