# SMMIP Repository

## Contents

```
SMMIP/
├── PtolC/                 C implementation
│   ├── ptolemy.h          constants
│   ├── monad.h            API
│   ├── monad.c            learn(), speak(), field engine
│   ├── checkpoint.h/.c    binary checkpoint load/save
│   ├── tokenizer.h/.c     text → token array
│   ├── main.c             CLI (all flags)
│   └── Makefile
├── lshs.py                Python reference implementation (single file)
├── demo.py                demonstration script
└── notebooks/             Jupyter curriculum (6 notebooks)
```

## Releases

**v1.0** — [Download](https://github.com/michaelrendier/SMMIP/releases/tag/v1.0)

| Asset | Size | Contents |
|---|---|---|
| `ptolemy-1.0-linux-x86_64.tar.gz` | 8.2MB | Binary + checkpoint + QUICKSTART |
| `ptolemy-1.0-src.tar.gz` | 15KB | C source + Makefile |

The binary package is self-contained. Extract and run on any Linux x86_64. No installation.

## Build from Source

```bash
cd PtolC
make
# gcc -O2 -Wall -Wextra -std=c11 -D_POSIX_C_SOURCE=200809L -lm
# output: ./ptolemy
```

## Checkpoint

`monad_wordnet.bin` — binary format, little-endian:

```
"PTOL" magic  +  header  +  dense β[N]  +  dense age[N]  +  sparse vocab  +  sparse A
```

Bundled checkpoint: WordNet 3.1, 14,165 vocab, 766,119 A-edges, 13MB.

To rebuild from scratch:

```bash
pip install nltk
python3 -m nltk.downloader wordnet
python3 Callimachus/wordnet_init.py
python3 Callimachus/checkpoint_export.py
```

Or build directly in C from any text corpus:

```bash
./ptolemy -l corpus.txt
```

## Related Repositories

| Repo | Contents |
|---|---|
| **SMMIP** (this) | H_hat_RB field engine — C source + Python reference |
| **Ptolemy** | Full desktop, all Faces, PtolBus inter-face bus |
| **Ainulindale** | H_RB Hamiltonian derivation engine, ValaQuenta |
