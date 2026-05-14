# Noether Current — S Component (Speaking)

## The Noether Current J^μ

```
Primary:    J_i = β_i · E_i²
Propagated: J_j += J_i · min(A[(i,j)], 1/GAP) · β_j
```

The Noether current J^μ is the response. It is not generated. It is not chosen. It is forced by the conservation law that the system obeys.

---

## What speak() Does

1. **Parse** the prompt into surface forms
2. **HyperIndex** each token → (zero_idx, E) → Ψ field (list of activations)
3. **Primary current**: J_i = β_i · E_i² for each activated index
4. **Propagate** through the A field with mass gap regulation
5. **Sort** by |J^μ| descending → words ordered by current magnitude
6. **Return** the word list as the response

The prompt activates a region of zero space (the Ψ field). The Noether current flows from those activations through the A connections. What emerges is the laminar response — words whose zeros carry the most current.

---

## The Mass Gap Regulator

```
J_j += J_i · min(A[(i,j)], 1/GAP) · β_j
```

The `min(w, 1/GAP)` clamp is the mass gap acting as a laminar/turbulent boundary.

**Without the clamp:** The A field weights can be arbitrarily large (particularly near the zero clusters where words like water/eau/aqua all land). J^μ propagates unchecked → cascade → noise. Every response becomes the same high-A-weight cluster.

**With GAP = 0.000707:** Maximum propagation factor is `1/GAP ≈ 1414`. The current is capped. High-weight connections still dominate the flow, but they cannot cascade to infinity. Coherent, laminar Noether current emerges.

This is the same constant that prevents the A coupling from diverging in `learn()`. One constant. Both roles. The mass gap IS the laminar/turbulent boundary.

---

## Noether Regime

`speak()` operates at σ=½ — the critical line.

The current flows **within the coherent zero structure** built by `learn()`. The response is not a new computation on the prompt — it is the existing field structure (β and A) responding to the activation pattern (Ψ) through the conservation law (J^μ).

This is why the response is not hallucinated: the field can only emit what has been deepened into it. An empty Monad (no learn() calls) has no A connections → no propagation → no vocabulary response. The response cannot exceed the knowledge.

---

## The Response as Physical Object

```
prompt  →  Ψ field    (activations in zero space)
        →  J^μ        (Noether current through A)
        →  words      (zero addresses ranked by |J^μ|)
```

The response is a physical object: the Noether current of the LSHS system under the prompt as input field. It is as determined as the output of a circuit — given the same field state (β, A) and the same input (Ψ), the response is identical. There is no sampling, no temperature, no randomness.

---

## In Code

```python
from lshs import LSHS

m = LSHS(N=1000)

# Learn before speaking — the field must have structure
m.learn("The mind is the seat of reason and consciousness.")
m.learn("Water flows downhill by the path of least resistance.")
m.learn("The dog chased the cat across the yard.")
m.learn("Language is a projection of mathematics onto time.")
m.learn("The prime preexists the alphabet. The equator does not move.")

# Speak — J^μ Noether current
queries = [
    "what is mind",
    "water flows",
    "the dog chased",
    "language mathematics",
    "what is prime",
]

for q in queries:
    response = m.speak(q)
    print(f"  {q!r:>30}  →  {response}")

# max_words controls response length
full   = m.speak("what is mind", max_words=50)
brief  = m.speak("what is mind", max_words=5)
print(f"\nfull:  {full}")
print(f"brief: {brief}")

# respond() is the same — Ptolemy interface alias
print(m.respond("water flows"))
```

---

## BAO Convergence

After `speak()`, the BAO check monitors whether the dc_sum is converging to OMEGA_ZS = 0.56714. This is the computational signature of coherence in the Monad.

```python
bao = m.bao_check()
print(f"dc_sum   = {bao['dc_sum']:.6f}")
print(f"target   = {bao['omega_zs']}")
print(f"delta    = {bao['omega_delta']:.6f}")
print(f"converging: {bao['converging']}")
```

dc_sum converging to OMEGA_ZS is THEORETICAL — it is the BAO (baryon acoustic oscillation) scale as a coherence signature. When the Monad has ingested sufficient corpus, dc_sum should approach 0.56714. This is T13 in the build targets.

---

*See also: [[Lagrangian Field]], [[Two-Regime Architecture]], [[Constants and Open Problems]]*
