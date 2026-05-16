# Lagrangian Field — learn()

## Function Signature

```c
void monad_learn(Monad *m, const char *text, int verbose);
```

`learn()` is the Yang-Mills regime of H_hat_RB. It operates at σ=1 — the gauge field regime where coupling is turbulent and non-Abelian.

---

## What It Does

For each sentence in text, for each token:

```
idx, E  =  word_coords(token)           hash to zero index and spectral energy
β[idx] +=  α × E²                       deepen the field at this address
β[idx]  =  min(β[idx], β_sat)           bound at saturation (7.552)
```

For each co-occurring pair (i, j) within the sentence:

```
A[i,j] += E_i × E_j / (|γ_i - γ_j| + GAP)
```

---

## The β Field

`β[idx]` is a **monotone scalar accumulator**. It only deepens — never decreases, never forgets.

- `α = 0.01` — deepening rate per encounter
- `β_sat = 7.552` — maximum depth (= |L_GROUND| × 4)
- At saturation: the zero has been activated across ~750 distinct contexts

β is the depth of the field at a Riemann zero address. High β = well-learned concept. Low β = barely encountered. Ground state β = 7.55×10⁻⁵ (uniform).

---

## The A Matrix

`A[i,j]` is a **sparse symmetric adjacency matrix** over the Riemann zero space.

Key encoding: `key = (min(i,j) << 15) | max(i,j)`. Both indices < 25000 < 2^15, so the key fits in a uint32_t. `key=0` is the empty-slot sentinel (impossible for a valid i<j pair).

The coupling weight:

```
A[i,j] += E_i × E_j / (|γ_i - γ_j| + GAP)
```

This is **1/r in Riemann zero space** — a Coulomb potential where r = distance between zeros on the imaginary axis, regulated by the mass gap GAP = 0.000707.

Words that co-occur in many sentences accumulate large A weights between their zeros. A is the syntactic/semantic graph of the language as the engine has learned it.

---

## Why the Turbulent Regime

At σ=1, the Hamiltonian is in the Yang-Mills / Standard Model regime. The A-field coupling is non-linear, self-reinforcing, and turbulent: common co-occurrences reinforce each other, rare ones stay weak. There is no explicit regularization — the mass gap GAP provides the only bound.

The A matrix after full WordNet ingestion has 766,119 edges from 147,306 lemmas and 120,000+ definitions. The average word has ~100 A-connections.

---

## Verbose Output

```bash
./ptolemy -lv myfile.txt      # show β deepening per word
./ptolemy -lvv myfile.txt     # + ANSI colour (learn = yellow)
./ptolemy -lvvv myfile.txt    # full pipeline + self-referential loop
```

`-vvv` pipes the math output back through `learn()` after each sentence. The field deepens on its own verbose output.

---

## Implementation Notes

- Tokenizer: lowercase, split on non-alpha (apostrophes kept), filter len<2
- Sentence split: on `.`, `!`, `?`, `\n`
- A is open-addressing hash map; rehashes at 65% load (doubles capacity)
- Word map (wm) is FNV-1a hashed, same open-addressing scheme
- learn() is not thread-safe — checkpoint is single-writer
