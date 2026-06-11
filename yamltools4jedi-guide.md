<img width="150" height="80" alt="yamltools4jedi2" src="https://github.com/user-attachments/assets/d7d950db-6c2a-4ca7-8961-9678dc1125b5" />

# yamltools4jedi Guide

## Installation

```bash
pip install yamltools4jedi
```

This installs both `yamltools4jedi` and its dependency [`hifiyaml`](https://pypi.org/project/hifiyaml/).

---

## What It Does

JEDI super YAML files can be massive (tens of thousands of lines) with dozens of observers and hundreds of filters. `yamltools4jedi` lets you work with them by focusing on small, targeted blocks one at a time — reducing errors and making diffs human readable.

**Supported operations:**
- `dump` — Extract and display a specific block
- `drop` — Remove a block
- `modify` — Replace a block with new content
- `split` — Split into individual observer/filter files
- `pack` — Pack split files into a single YAML

---

## CLI Tool: `yj`

The `yj` script is the primary command-line interface. Usage:

```bash
yj <file> <operation> [querystr] [newblock_file]
```

### Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `YJ_DEDENT` | `False` | Remove parent indentation from output |
| `YJ_SPLIT_LEVEL` | `1` | Split level: `1` = per-observer, `2` = per-observer + per-filter |
| `YJ_LIST_INDENT` | `False` | Indent list items when packing |
| `YJ_PLAIN_PACK` | `True` | Pack as-is (byte-for-byte round-trip) |

---

## Examples

### 1. Dump a Block

Extract a specific section to view or save:

```bash
# View an observer's obs space (with dedented output)
export YJ_DEDENT=true
yj jedivar.yaml dump "cost function/observations/observers/0/obs space"
```

Output:
```yaml
obs space:
  name: adpsfc_t187
  obsdatain:
    engine:
      type: H5File
      obsfile: data/obs/adpsfc_t187.nc
```

Without dedent (preserves original indentation):
```bash
export YJ_DEDENT=false
yj jedivar.yaml dump "cost function/observations/observers/0/obs space"
```

Output:
```yaml
      obs space:
        name: adpsfc_t187
        obsdatain:
          engine:
            type: H5File
            obsfile: data/obs/adpsfc_t187.nc
```

### 2. Drop a Block

Remove a section entirely:

```bash
# Remove all observers
yj jedivar.yaml drop "cost function/observations/observers" > no_obs.yaml

# Remove the static BEC component (for pure 3DEnVAR)
yj jedivar.yaml drop "cost function/background error/components/0" > envar_only.yaml
```

### 3. Modify a Block

Replace a block with new content:

```bash
# Change a single value
yj jedivar.yaml modify "output/filename" "filename: ana.nc" > ana.yaml

# Replace a block with content from a file
yj jedivar.yaml modify "cost function/background error/components/0/covariance" bec_bump.yaml > new_bec.yaml
```

### 4. Split a Super YAML

Split a massive file into manageable pieces:

**Level 1** — One file per observer:
```bash
yj jedivar.yaml split
```

Creates:
```
split.jedivar.yaml/
├── main.yaml              # Everything except observers
├── obslist.txt            # Observer names, one per line
├── adpsfc_t181.yaml       # First observer (complete)
├── adpsfc_t183.yaml       # Second observer
└── adpsfc_t187.yaml       # Third observer
```

**Level 2** — One file per observer AND per filter:
```bash
yj jedivar.yaml split2
```

Creates:
```
split.jedivar.yaml/
├── main.yaml
├── obslist.txt
├── adpsfc_t187/
│   ├── obsmain.yaml                    # Observer without filter contents
│   ├── filterlist.txt                  # Filter filenames in order
│   ├── filter_00_RejectList.yaml
│   ├── filter_01_Domain_Check.yaml
│   ├── filter_02_Bounds_Check.yaml
│   └── ...
└── ...
```

### 5. Pack Split Files Back Together

Reassemble into a single YAML:

```bash
yj split.jedivar.yaml/ pack
```

**Round-trip guarantee:** When you split with default `YJ_DEDENT=false` and pack with default `YJ_PLAIN_PACK=true` (default), the result is byte-for-byte identical to the original.

```bash
# Verify round-trip
yj original.yaml split
yj split.original.yaml pack result.yaml
diff result.yaml original.yaml  # Should show no differences
```

---

## Extended CLI: `yjx`

The `yjx` script handles JEDI-specific workflow operations.

```bash
yjx <file>
```

### Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `YJ_YTYPE` | `"jedivar"` | YAML type: `"jedivar"` or `"getkf"` |
| `YJ_GETKF_TYPE` | `"observer"` | GETKF mode: `"observer"`, `"solver"`, `"post"` |
| `YJ_USE_CONV_SAT_INFO` | `"True"` | Filter observers using convinfo/satinfo files |

### Example: Convert GETKF Modes

A single GETKF YAML can be transformed for different execution phases:

```bash
# Generate solver YAML (changes RoundRobin→Halo, redirects obs input)
export YJ_USE_CONV_SAT_INFO=false
export YJ_YTYPE=getkf
export YJ_GETKF_TYPE=solver
yjx getkf.yaml > solver.yaml

# Generate post-observer YAML (removes thinning/reduce-obs-space)
export YJ_GETKF_TYPE=post
yjx getkf.yaml > post.yaml
```

**What `solver` mode does:**
1. Replaces `RoundRobin` distribution with `Halo`
2. Copies `obsdataout` obsfile path to `obsdatain` (read diagnostics from disk)

**What `post` mode does:**
1. Copies `obsdataout` obsfile path to `obsdatain`
2. Removes all `action: reduce obs space` lines
3. Removes the `Temporal Thinning` filter block

### Example: Use convinfo/satinfo to Manage Observers

GSI-style `convinfo` and `satinfo` files control which observations to assimilate, monitor, or reject:

```bash
# Place convinfo and satinfo in the current directory, then:
export YJ_USE_CONV_SAT_INFO=true
export YJ_YTYPE=jedivar
yjx jedivar.yaml > filtered.yaml
```

**What this does:**
- **Conventional obs** (`convinfo`): Keeps observers where `iuse ≠ 0`. For monitored obs (`iuse = -1`), inserts a `Perform Action / passivate` filter.
- **Satellite radiance obs** (`satinfo`): Keeps matching satellite observers and updates their anchor blocks (channels, use_flag, error, etc.) with values from satinfo.
- **Unmatched observers**: Dropped from output.

---

## Python API

You can also use `yamltools4jedi` directly in Python scripts:

```python
import hifiyaml as hy
import yamltools4jedi.backend_hifiyaml as yj

# Split a YAML file
yj.split("jedivar.yaml", level=2, do_dedent=True)

# Pack it back
yj.pack("split.jedivar.yaml", "packed.yaml", plain_pack=True)

# Parse all observers
data = hy.load("jedivar.yaml")
dcObs = yj.get_all_obs(data)
for name, obs in dcObs.items():
    print(f"{name}: lines {obs['pos1']}-{obs['pos2']}, satellite={obs['is_sat_radiance']}")

# GETKF observer tweak
data = hy.load("getkf.yaml")
dcObs = yj.get_all_obs(data, shallow=True)
for name, obs in dcObs.items():
    block = data[obs["pos1"]:obs["pos2"]]
    yj.getkf_observer_tweak(block, "solver")

# Load and apply satinfo
dcSatInfo = yj.load_satinfo()
yj.update_sat_anchors(data, dcSatInfo)
```

---

## Testing

Run the pytest-based test suite from the `tests/` directory:

```bash
cd tests
PYTHONPATH="/path/to/hifiyaml:$(dirname $PWD)" python3 -m pytest test_yamltools4jedi.py -v
```

This covers dump, drop, modify, split/pack round-trips, `get_all_obs`, `get_all_filters`, `update_sat_anchors`, GETKF tweaks, and convinfo/satinfo loading.

There is also a legacy shell-based test runner:

```bash
bash test_hifiyaml.sh
```

This runs CLI operations and diffs results against `ref_hifiyaml/`.

---

## Tips

1. **Split level 2 is best for reviewing filters** — each filter becomes its own file, making diffs and reviews much easier.

2. **`convinfo`/`satinfo` must be in the current directory** when using `yjx` with `YJ_USE_CONV_SAT_INFO=true`.

3. **Observer names come from the `name:` key** immediately following `- obs space:`. Ensure this line exists for every observer.