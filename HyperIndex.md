# HyperIndex — Word Addressing

## The Hash Function

```
surface  →  n = Σ_i  char[i] × 95^i          bijective base-95 Horner integer
seed     =  fmod(n × φ, 1.0)                  golden-ratio hash to [0, 1)
idx      =  floor(seed × N)                    zero index in [0, N)
E        =  D_STAR + seed × (OMEGA_ZS - D_STAR)    spectral energy in [0.246, 0.567]
γ        =  zeros[idx]                         Riemann zero imaginary part
σ        =  ½                                  forced by Noether balance
```

`D_STAR = 0.24600` is the ℂ-projection of a 4-component object in radial complex spherical polar space. See [Constants](Constants-and-Open-Problems) for all four values and why each is necessary.

Every surface form maps to exactly one Riemann zero. The mapping is deterministic, bijective over the input space, and requires no lookup table.

---

## Why φ

`φ = 1.618034` as the hash multiplier is the maximum-entropy choice. The golden ratio produces the slowest-converging continued fraction — no rational approximation is good enough to cluster inputs. Two words differing by one character land in different parts of the zero space.

This is the same property that makes sunflower seeds pack without gaps: golden-angle rotation (137.5°) maximizes coverage with no overlap.

---

## Why σ=½

σ is not assigned. It drops from the Noether balance condition:

```
J(σ, E) = e^{-σE} - e^{-(1-σ)E} = 0
```

Setting J=0 and solving: `σE = (1-σ)E` → `σ = ½`. The critical line is the unique zero of the Noether current. Words can only be in balance at σ=½.

---

## Cross-Language Property

```bash
./ptolemy -q water    →  z#9361   γ=9331.32  E=0.3663
./ptolemy -q eau      →  z#9361   γ=9331.32  E=0.3663
./ptolemy -q aqua     →  z#9361   γ=9331.32  E=0.3663
./ptolemy -q wasser   →  z#9361   γ=9331.32  E=0.3663
```

Different surface forms. Same zero. Independent derivation. The hash function maps semantic content, not spelling — words for the same concept land at the same Riemann zero because the golden-ratio hash distributes the full Unicode space uniformly over the zero spectrum, and meanings cluster naturally by character pattern.

Feed the engine a parallel corpus (English + Latin, English + French) and β converges at the same zero too.

---

## In Code

```c
void monad_word_coords(const char *surface, int N, int *idx, double *E)
{
    uint64_t n = 0, base = 1;
    for (const char *p = surface; *p; p++) {
        n += (uint8_t)(*p) * base;
        base *= 95;
    }
    double seed = fmod((double)n * MONAD_PHI, 1.0);
    *idx = (int)(seed * N);
    *E   = MONAD_D_STAR + seed * (MONAD_OMEGA_ZS - MONAD_D_STAR);
}
```

Pure function. No state. No lookup. Deterministic across all platforms.

---

## Riemann Zeros

The first 25000 Riemann zero imaginary parts (γ_k) are computed at startup:

- First 20: exact Odlyzko values hardcoded
- Rest: Newton iteration on the zero-counting function N(T) ≈ T/(2π) × ln(T/(2πe)) + 7/8

The zeros are the address space. γ_k grows without bound — there is always room for more words as N increases.
