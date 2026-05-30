# Corpus Torrent Format

*The phone is an acquisition device. `corpus_list.json` is the manifest. Each entry is a torrent.*

---

## Philosophy

A `.torrent` file describes what to acquire and how to store it. `corpus_list.json` does the same for monad corpora. You push an updated manifest to the phone via `adb push` — no APK rebuild required. New corpora appear on the next app launch. The phone fetches, seeds, and writes `.bin` files to external storage. You pull the results with `adb pull`.

The separation is deliberate:
- **Phone** = acquisition device (unlimited LTE, runs unattended, charges overnight)
- **Linux machine** = installation device (`~/.ptolemy/`, socket commands, self-ingest)

---

## Manifest Schema

`corpus_list.json` is a JSON array of corpus entry objects.

```json
[
  {
    "name":          "Human-readable corpus name",
    "bin":           "output_filename.bin",
    "txt":           "input_corpus.txt",
    "primary_tags":  ["TAG1", "TAG2"],
    "color":         "gold",
    "interval":      60,
    "primary_weight": 2.0,
    "context_weight": 1.0
  }
]
```

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Display name shown in the app UI card |
| `bin` | string | yes | Output `.bin` filename, written to external storage |
| `txt` | string | yes | Input corpus `.txt` filename, read from external storage |
| `primary_tags` | string[] | no | URL tags that receive `primary_weight`. Default: `[]` |
| `color` | string | no | Card accent color: `gold`, `blue`, `red`, `green`, `purple`. Default: `gold` |
| `interval` | int | no | Seconds between URL retry attempts on network failure. Default: 60 |
| `primary_weight` | float | no | Commit weight for primary-tagged URLs. Default: 2.0 |
| `context_weight` | float | no | Commit weight for non-primary URLs. Default: 1.0 |

### Colors

| Value | Hex | Meaning |
|---|---|---|
| `gold` | `#C9A84C` | Primary / foundational |
| `blue` | `#6EA8D4` | Meaning / semantic |
| `red` | `#B05050` | Warning / boundary / forbidden zone |
| `green` | `#6EAD7A` | Language / reference |
| `purple` | `#9B7DC8` | Systems / specification |

---

## Corpus Text Format

Each `.txt` file is a list of tagged URLs. The seeder fetches each URL, extracts the text, and commits it into the corpus Engine with the appropriate weight.

```
# Section comment — not fetched, defines context
# Subsection description

[TAG] https://example.com/document
[TAG1][TAG2] https://example.com/multi-tagged-document
https://example.com/untagged-document
```

### Rules

- Lines starting with `#` are comment lines — never fetched, but the comment text can be extracted for direct field commitment via `tools/install_*.py` scripts
- Lines starting with `[TAG]` are tagged URLs — `TAG` must match a `primary_tags` entry to receive `primary_weight`; otherwise receives `context_weight`
- Lines with multiple tags `[TAG1][TAG2]` — tagged as primary if ANY tag matches `primary_tags`
- Bare URLs (no tag) — always receive `context_weight`
- Empty lines — ignored
- Tag names are case-sensitive

### Standard Tags

| Tag | Domain |
|---|---|
| `PRIMARY` | Core identity documents |
| `TESTIMONY` | First-person accounts, direct testimony |
| `ATTRACTOR` | Moral / ethical attractor geometry |
| `DATAMODEL` | Python data model |
| `REFERENCE` | Language reference documentation |
| `PEP` | Python Enhancement Proposals |
| `WHATSNEW` | Version release notes |
| `API` | Python/C API bridge |
| `STDLIB` | Standard library modules |
| `HOWTO` | How-to guides |
| `SPEC` | Language / format specifications |
| `POSIX` | POSIX standard |
| `CAPI` | C Python API |
| `MANPAGE` | Unix manual pages |
| `GCC` | GCC compiler extensions |

---

## Deployment

### Adding a New Corpus

1. Write the corpus `.txt` file following the format above
2. Add an entry to `corpus_list.json`
3. Push both to the phone:

```bash
adb push my_corpus.txt /sdcard/Android/data/com.ptolemy.seeder.debug/files/my_corpus.txt
adb push corpus_list.json /sdcard/Android/data/com.ptolemy.seeder.debug/files/corpus_list.json
```

4. Force-stop and relaunch the Ptolemy Seeder app
5. The new corpus card appears immediately
6. When complete, pull the `.bin` file:

```bash
adb pull /sdcard/Android/data/com.ptolemy.seeder.debug/files/monad_myname.bin ~/.ptolemy/monad_myname.bin
```

### No APK Rebuild Required

The APK embeds the asset files as defaults. The app always checks external storage first — any file in external storage takes precedence over the embedded asset. Push an updated `corpus_list.json` to add, remove, or reconfigure any corpus without rebuilding or reinstalling the app.

### Parallel Execution

All corpora in the manifest run simultaneously in separate threads, each with its own isolated Engine instance. A 5-corpus manifest spawns 5 threads. Progress is reported per-corpus. All `.bin` files are written independently — a network failure on one corpus does not affect others.

---

## The Five Default Corpora

The APK ships with these five corpora embedded as assets:

```json
[
  {
    "name": "Prime Directive I — Foundations",
    "bin": "monad_foundations.bin", "txt": "foundations.txt",
    "primary_tags": ["PRIMARY", "TESTIMONY"], "color": "gold"
  },
  {
    "name": "Prime Directive II — Meaning",
    "bin": "monad_meaning.bin", "txt": "meaning.txt",
    "primary_tags": ["ATTRACTOR", "TESTIMONY", "PRIMARY"], "color": "blue"
  },
  {
    "name": "Prime Directive III — Fermat",
    "bin": "monad_war.bin", "txt": "war_corpus.txt",
    "primary_tags": ["TESTIMONY", "ACADEMIC", "RECORD"], "color": "red"
  },
  {
    "name": "Python Language",
    "bin": "monad_python.bin", "txt": "python_corpus.txt",
    "primary_tags": ["DATAMODEL", "REFERENCE", "PEP", "WHATSNEW", "API"], "color": "green"
  },
  {
    "name": "C / POSIX",
    "bin": "monad_c.bin", "txt": "c_corpus.txt",
    "primary_tags": ["SPEC", "POSIX", "CAPI"], "color": "purple"
  }
]
```

The Prime Directives should always be the first three entries. Their `.bin` files establish the moral geometry before language knowledge is loaded.

---

## Installing `.bin` Files

After pulling from the phone, install into the primary field using the provided tools:

```bash
# Install Prime Directives (commit their comment text into primary field)
python3 tools/install_prime_directives.py

# Install language corpora (wire to CodeWriter gate)
python3 tools/install_python_corpus.py
python3 tools/install_c_corpus.py
```

The socket must be running (`ptolemy -d`). Installation commits the corpus comment text at the appropriate weight. The `.bin` files remain as isolated Engines — they are never merged into `monad.bin`.
