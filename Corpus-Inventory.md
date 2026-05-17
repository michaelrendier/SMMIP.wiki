# Corpus Inventory

Baseline ingest corpus for PtolC benchmark reproducibility.

Full file-level inventory: [PtolC/docs/corpus-inventory.md](https://github.com/michaelrendier/Ptolemy/blob/main/PtolC/docs/corpus-inventory.md)

---

## Field state after full ingest (v1.115+)

| Metric | Value |
|--------|-------|
| Hardware | Intel Core i7-6600U · 4 cores · 8 GB RAM |
| N (Riemann zeros) | 25,000 |
| Vocab (occupied zeros) | 24,485 |
| A-edges | 6,825,748 |
| Words processed | 121,914,388 |
| Checkpoint format | v3 (prose_seen field) |

---

## Corpora (ingest order)

### 1. WordNet 3.1
- **Source:** NLTK `wordnet`
- **Files:** 1 corpus stream via `tools/dump_wordnet.py`
- **Flag:** `make corpus` → `-L` (NS_FT_WORDNET, prose_seen=2)
- **Scope:** 117,798 lemmas · 82,115 synsets · ~46M tokens from definitions

### 2. English Grammar Lexicon
- **Source:** `corpora/english_grammar.txt`
- **Flag:** `make grammar`
- **Scope:** ~1,800 function words — the prime basis of English

### 3. ~/Documents (21,476 files)
- **Dominant content:** Online book archive in `.htm` (20,866 files)
- **Other:** PDF papers and books, plain-text manuscripts, ODT, DOC
- **Notable:** Paradise Lost, AI books, survival manuals, astrological charts

### 4. ~/Desktop/Desktop Archive/thesearecool (1,429 files)
- **Dominant content:** Security/OSINT tools in C, Python, Java; technical whitepapers in PDF
- **Projects:** cyberweapons-master (653), Blockchain-master (357), technical-whitepapers-master (154), venom-master (92)

---

## prose_seen field (v3)

Words are tagged by epistemic origin:

| Value | Meaning | Translation priority |
|-------|---------|---------------------|
| 0 | Not yet seen in prose | Fallback only |
| 1 | Seen in real documents | Pass 2 |
| 2 | WordNet only (may be obscure) | Pass 3 |
| 3 | WordNet + real prose (verified common English) | **Pass 1 (preferred)** |

The surface translation layer (`near_canonical()`) uses this to prefer recognisable
common words over obscure dictionary entries when mapping output zeros to English.

---

## Reproduce

```bash
git clone https://github.com/michaelrendier/Ptolemy ~/Ptolemy
cd ~/Ptolemy/PtolC
make
make corpus   # WordNet 3.1
make grammar  # function-word lexicon
./ptolemy -I ~/Documents
./ptolemy -I /path/to/thesearecool
```

Word addressing is deterministic — same surface form always maps to same zero.
Re-ingesting the same corpus on any machine produces identical zero assignments.
