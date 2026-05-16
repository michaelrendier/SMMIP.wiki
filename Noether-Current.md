# Noether Current — speak()

## Function Signature

```c
char *monad_speak(Monad *m, const char *query, int max_tokens, int verbose);
```

Caller owns the returned string. Returns `""` (not NULL) if the field is empty.

`speak()` is the Noether regime of H_hat_RB. It operates at σ=½ — extracting laminar current from the turbulent Yang-Mills background built by `learn()`.

---

## What It Does

**Step 1: activate from query**

```
for each token in query:
    idx, E = word_coords(token)
    mark idx as activated
```

**Step 2: primary Noether current**

```
J[i] = β[i] × E[i]²    for each activated zero i
```

**Step 3: one-step propagation through A**

```
for each edge (i, j) where A[i,j] > 0:
    J[j] += J[i] × min(A[i,j], 1/GAP) × β[j]
```

**Step 4: response**

```
sort all zeros by J[i] descending
return top max_tokens words (those with vocab entries and β > threshold)
```

---

## The Noether Current

J[i] = β[i] × E[i]² is the current at zero i.

- `β[i]` — how deeply this zero has been learned (field depth)
- `E[i]²` — spectral energy squared (position in zero space)
- Together: the force that must flow from this address given the field state

This is conservation: the response is not chosen from a probability distribution. It is the quantity that must flow given the current field configuration and the activated zeros.

---

## The Mass Gap Clamp

```
min(A[i,j], 1/GAP)   where GAP = 0.000707
```

Without the clamp, the Yang-Mills A-field would cascade J^μ to noise — every activated zero would flood all its neighbors at full weight. The mass gap sets the maximum propagation weight at 1/0.000707 ≈ 1414. This is the same constant that prevents the A coupling from diverging in `learn()`. One constant. Both regulators.

The mass gap extracts **laminar flow** from the turbulent background. learn() is turbulent. speak() is laminar. Same field, different regime, same GAP.

---

## Recency Weighting

Age counters track how many learn() calls have occurred since each zero was last activated. The recency weight:

```
w(n) = exp(-λ × age[n])    λ = 0.05
```

Zeros that haven't been recently activated contribute less to J^μ. This prevents the deepest zeros (common words like "the", "is") from dominating every response regardless of query.

---

## Verbose Output

```bash
./ptolemy -hv "what is mind"      # show activated zeros, J^μ values, A-edge propagation
./ptolemy -hvv "what is mind"     # + ANSI colour (hear=cyan, speak=green)
./ptolemy -hvvv "what is mind"    # full pipeline + self-referential loop
```

---

## hear() is speak() with activation

`-h <prompt>` is the CLI entry point. It tokenizes the prompt, activates the field, and calls `speak()`. There is no separate hear() function in the C API — the prompt activation is handled by `monad_speak()` directly when a non-empty query is passed.

---

## Implementation Notes

- J[] is a dense double array of size N (25000 doubles = 200KB on stack — allocated on heap)
- A-propagation is a single pass over all non-zero A slots
- VProp[] tracks top 8 A-edge contributions per word for verbose output
- max_tokens=50 by default from CLI
- Emission threshold: β > MONAD_EMIT_THRESH (3.776) — only learned words emit
