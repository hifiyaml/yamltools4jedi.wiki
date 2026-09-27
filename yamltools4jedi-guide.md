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
- `listobs`, `removeobs`, `keepobs` — Inspect or select observers
- `listfilter`, `removefilter`, `keepfilter` — Inspect or select filters
- `sat_anchors` — Generate satellite and optional cloudy-radiance anchors

---

## CLI Tool: `yj`

The `yj` script is the primary command-line interface. Usage:

```bash
yj <operator> <file|directory> [operator arguments]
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
yj dump jedivar.yaml "cost function/observations/observers/0/obs space"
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
yj dump jedivar.yaml "cost function/observations/observers/0/obs space"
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
yj drop jedivar.yaml "cost function/observations/observers" > no_obs.yaml

# Remove the static BEC component (for pure 3DEnVAR)
yj drop jedivar.yaml "cost function/background error/components/0" > envar_only.yaml
```

### 3. Modify a Block

Replace a block with new content:

```bash
# Change a single value
yj modify jedivar.yaml "output/filename" "filename: ana.nc" > ana.yaml

# Replace a block with content from a file
yj modify jedivar.yaml "cost function/background error/components/0/covariance" bec_bump.yaml > new_bec.yaml
```

### 4. Split a Super YAML

Split a massive file into manageable pieces:

**Level 1** — One file per observer:
```bash
yj split jedivar.yaml
```

Creates:
```
split1.jedivar.yaml/
├── main.yaml              # Everything except observers
├── obslist.txt            # Observer names, one per line
├── adpsfc_t181.yaml       # First observer (complete)
├── adpsfc_t183.yaml       # Second observer
└── adpsfc_t187.yaml       # Third observer
```

**Level 2** — One file per observer AND per filter:
```bash
yj split2 jedivar.yaml
```

Creates:
```
split2.jedivar.yaml/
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

Both split levels also accept a standalone observer/obsSpace YAML beginning with `- obs space:`; leading blank lines are accepted. In level-2 output, filter filenames use `identifier.name` where present, otherwise the filter type. `filterlist.txt` retains the filenames (including `.yaml`) in order.

### 5. Pack Split Files Back Together

Reassemble into a single YAML:

```bash
yj pack split1.jedivar.yaml/
```

**Round-trip guarantee:** When you split with default `YJ_DEDENT=false` and pack with default `YJ_PLAIN_PACK=true` (default), the result is byte-for-byte identical to the original.

```bash
# Verify round-trip
yj split original.yaml
yj pack split1.original.yaml result.yaml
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
yj.pack("split1.jedivar.yaml", "packed.yaml", plain_pack=True)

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

# List filter filenames; identifier.name is used, falling back to filter type
yj.listfilter(data, obs_str="t133")

# Remove matching filters in place; observer selection accepts full or short names
yj.removefilter(data, "PolygonCheck, ObsErrorInit", obs_str="t133")

# Keep only these matching filters inside the selected observers
yj.keepfilter(data, "PolygonCheck", obs_str="t133")

# Convert JEDI shorthand to a generic hifiyaml query path
query = yj.jedi_query_to_generic(data, "#aircar_t133:PolygonCheck#/action")

# Generate satellite anchors (satinfo is read from the current directory)
satinfo = yj.load_satinfo()
anchors = yj.generate_sat_anchors(satinfo, "atms_npp")

# Load cloudy-radiance parameters and generate cloud-amount anchors
cloud_info = yj.load_cloudy_radiance_info()
cloud_anchors = yj.generate_cldamt_anchors(satinfo, cloud_info, "atms_npp", "atms")
```

`removeobs`, `keepobs`, `removefilter`, and `keepfilter` mutate the supplied list of YAML lines in place. `removefilter`/`keepfilter` match each filter's `identifier.name`; when it is absent, they match the filter category. `obs_str=None` applies filter selection across all observers. For `removefilter` and `keepfilter`, an optional `obs_str` accepts full observer names or short names. `listfilter` prints observer sections and split-compatible filter labels without the `.yaml` extension; its optional `obs_str` also accepts either form.

`jedi_query_to_generic(data, querystr)` returns an unchanged generic query when no `#` shorthand is present. For JEDI shorthand, observer selection accepts either full or short observer names, and filter selection uses `identifier.name`. If the observer or filter cannot be resolved, the function writes an error to stderr and returns `None`.

### Satellite Anchor CLI

From a directory containing `satinfo`, generate the standard satellite anchors with:

```bash
yj sat_anchors atms_npp "  "
```

If `cloudy_radiance_info` is also in the current directory and its observation type matches the SIS name, the CLI appends `cldamt_x0`/`cldamt_x1` anchors. An optional second argument supplies indentation spaces for generated lines.

---

## Testing

Run the pytest-based test suite from the `tests/` directory:

```bash
cd tests
PYTHONPATH="/path/to/hifiyaml:$(dirname $PWD)" python3 -m pytest test_yamltools4jedi.py -v
```

This covers dump, drop, modify, split/pack round-trips, observer/filter listing and selection, JEDI query conversion, satellite/cloudy-radiance anchors, GETKF tweaks, and convinfo/satinfo loading.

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
