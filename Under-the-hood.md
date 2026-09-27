# Under the Hood

## Backends

`yamltools4jedi` supports two backends:

### 1. `hifiyaml` (recommended)

[`hifiyaml`](https://github.com/hifiyaml/hifiyaml/wiki) is a high-fidelity WYSIWYG YAML parser and emitter that preserve original formatting — comments, anchors, aliases, blank lines, and indentation are all kept byte-for-byte.

It processes a YAML file as a `list[str]` (one line per element), performing operations based on line content and indentation while understanding the hierarchical relationships among lines, dictionaries, and lists.

**Advantages:**
- Exact formatting preservation
- Comments and anchors survive round-trips
- Minimal diffs in version control
- Split → pack reproduces the original file identically

**Usage:**
```python
import yamltools4jedi.backend_hifiyaml as yj
```

CLI scripts: `yj` (basic ops), `yjx` (extended JEDI ops)

### 2. `PyYAML`

[`PyYAML`](https://pyyaml.org/wiki/PyYAMLDocumentation) parses YAML into standard Python objects (dicts and lists). Users can leverage Python's full power for complex transformations.

**Drawbacks:**
- Comments are lost
- Anchors and aliases may be expanded
- List/dict styles may change
- Indentation is normalized

This is acceptable when `PyYAML` is only used for reading,  but problematic in writing out YAML files.

**Usage:**
```python
import yamltools4jedi.backend_pyyaml as yj
```

---

## How the hifiyaml Backend Works

### Observer Discovery

`get_all_obs(data)` scans the entire file for lines containing `"- obs space:"`. For each match:
1. Finds the `name:` line by skipping comments and blank lines, using `startswith('name:')` to avoid false matches (e.g., "stream name:")
2. `next_pos()` finds the block boundary
3. Leading comment lines are included
4. If `shallow=False`, the block content and filter structure are parsed

### Filter Extraction

`get_all_filters(data, pos1, pos2)` scans a range for `"- filter:"` lines. Each filter block is stored with:
- `category` — the filter type (RejectList, Bounds Check, etc.)
- `identifier` — the `identifier.name` value, or an empty string if absent
- `pos1`, `pos2` — line range
- `block` — the actual lines

Split filenames and `listfilter()` labels use `identifier.name` when present, falling back to `category`. The filename is sanitized and numbered within its filter section (for example, `filter_00_PolygonCheck.yaml`); `listfilter()` omits the `.yaml` suffix.

### Split Algorithm

1. Load the file into `list[str]`
2. Parse all observers via `get_all_obs()`
3. Write `obslist.txt` (observer names in order)
4. **Level 1:** Write each observer as `<name>.yaml`
5. **Level 2:** For each observer, write `obsmain.yaml` (observer without filter contents) + individual filter files. Track order in `filterlist.txt`
6. Write `main.yaml` (everything except observer contents)

`split()` also accepts a standalone obsSpace file beginning with `- obs space:` (possibly after blank lines). Its `main.yaml` contains only any leading blank lines; `pack()` recognizes this as a standalone-observer split and writes the observer without an enclosing `observations/observers` header.

### Pack Algorithm

1. Load `main.yaml` and find the `"observations/observers"` insertion point
2. Read `obslist.txt` for ordering
3. **Level 1:** Load each `<name>.yaml` and append
4. **Level 2:** Load `obsmain.yaml`, then insert filters from `filterlist.txt` in reverse order at their parent key position
5. Write the assembled result

### GETKF Tweaks

Operates on individual observer blocks (passed as mutable `list[str]`):
- **Solver:** Simple string replacement (`RoundRobin` → `Halo`) + path copy
- **Post:** Line-by-line scan for `action: reduce obs space` (delete pairs) + block-level removal of Temporal Thinning filter

### Satellite Anchor Updates

`update_sat_anchors()` finds `_anchor_<category>:` lines, extracts the SIS identifier using a regex pattern:

```python
re.search(r'&(.+)_' + re.escape(anchor_cat) + r'\b', line)
```

This reliably extracts the sensor/instrument/satellite (SIS) name from anchor formats like `&amsua_n15_channels`. The `re.escape(anchor_cat)` ensures category names containing regex-special characters (e.g., future categories with dots or brackets) are matched literally.

Once the SIS is identified, the anchor block is replaced with reformatted data from `satinfo` (comma-delimited, wrapped at N elements per line).

`load_cloudy_radiance_info()` parses `obs_<type>::` blocks into per-channel `cldamt_x0`, `cldamt_x1`, and optional `cldval1` values. `generate_cldamt_anchors(dcSatInfo, dcCldRadInfo, mysis, obstype, spaces="")` aligns clear/cloudy amount arrays with `dcSatInfo[mysis]["channels"]`; channels without a matching entry are filled with `0.000`. The `yj sat_anchors <mysis> [spaces]` CLI operation generates the standard satellite anchors and appends cloud-amount anchors when a matching type is found in `cloudy_radiance_info`.

## Filter and Query APIs

- `listfilter(data, obs_str=None)` prints observer-grouped, split-compatible filter labels. An optional comma- or whitespace-separated `obs_str` selects observers by full YAML name or short name.
- `removefilter(data, filter_str, obs_str=None)` removes filters matching comma-separated labels from all observers, or only observers selected by full name or short name.
- `keepfilter(data, filter_str, obs_str=None)` keeps matching filters within selected observers (selected by full name or short name); observers outside `obs_str` are unchanged.

Filter operations use `identifier.name`, falling back to filter category when no identifier is defined. The mutation functions edit the supplied `list[str]` in place and delete matching line spans from greatest to least index so earlier offsets remain valid.

`jedi_query_to_generic(data, querystr)` converts `#observer[:filter_identifier]#[/path]` shorthand to `observations/observers/N/...`. Observer selectors may be the full YAML name or the short name. Filter selectors match `identifier.name`. Generic queries without `#` pass through unchanged; unresolved selectors are reported to stderr and return `None`.