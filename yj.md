`yj` stands for `y`amltools for `j`edi. This command line tool can:
- Split, pack, and compare super YAML files or standalone observer (`obsSpace`) YAML files.
- List, remove, or keep observers and filters.
- Dump, drop, and modify YAML blocks.
- Generate satellite anchors from GSI `satinfo` and optional `cloudy_radiance_info` files.

It is ready to use as long as the [`yamltools4jedi`](https://pypi.org/project/yamltools4jedi/) package is installed in the current Python environment.      
- **Note1**: On all supported NOAA RDHPCS, `yamltools4jedi` has been pre-installed in the `pyDAmonitor` Python environment and hence no extra installation work is needed. Just load the `pyDAmonitor` module using `source ush/load_pyDAmonitor.sh`.   
- **Note2**: In platforms other than NOAA RDHPCS, if it has not been installed yet, run `pip install yamltools4jedi` to install it.
- **Note3**: All the following processes are **WYSIWYG**, preserving the exact formatting of the original YAML files.

## 1. `yj split1 <file>` [dirname]
Split a super YAML files into small pieces per observers.    
If optional [dirname] is not provided, the split results are under `split1.<file>`

## 2. `yj split2 <file>` [dirname]
Split a super YAML files into small pieces per observers/filters.    
If optional [dirname] is not provided, the split results are under `split2.<file>`.    
This helps read/edit/update YAML configurations filter by filter and observer by observer.
Standalone observer files beginning with `- obs space:` are also supported. Leading blank lines are allowed.

For level-2 split, filter files are named from `identifier.name` when present, otherwise from the filter type. For example, an `identifier.name: PolygonCheck` filter is written as `filter_00_PolygonCheck.yaml`.

## 3. `yj pack <dir> [file]`
Pack the split small pieces generated in step1 or step2 into a super YAML file.    
If a file name is provided, use it.   
Otherwise, the packed YAML file name defaults to `pack.<dir>` (if `split1` or `split2` appear in `<dir>`, they will be removed)

## 4. `yj compare1 <file1> <file2>`
Compare two super YAML files based on common observers and also show the observers in one file but NOT in another file.

## 5. `yj compare2 <file1> <file2>`
Compare two super YAML files based on common observers/filters and also show the observers/filters in one file but NOT in another file.

## 6. `yj listobs <file>`
List what observers are available in a super YAML file.    
Output to stdout.    

## 7. `yj removeobs <file> <obs_str> [file2]`
Remove specified observers from a super YAML file.     
Output to either stdout or a file if `file2` is provided.    
Eg., `yj removeobs jedivar.yaml "t120,q120"`

## 8. `yj keepobs <file> <obs_str> [file2]`
Only keep specified observers and remove all other observers from a super YAML file.     
Output to either stdout or a file if `file2` is provided.    
Eg., `yj keepobs jedivar.yaml "t133,q133,uv233"`

## 9. `yj listfilter <file> [obs_str]`
List filters, grouped by observer. If `obs_str` is omitted, list filters for all observers; otherwise, select observers by full YAML name or short name (for example, `aircar_t133` or `t133`). The output uses the same filter labels as level-2 split filenames, without the `.yaml` extension:
```
aircar_t133:
filter_00_NewLoopReset
filter_01_PolygonCheck

aircar_t183:
filter_00_TimeWindowCheck
```

Labels use `identifier.name` when present and the filter type otherwise.

## 10. `yj removefilter <file> <filter_str> [obs_str]`
Remove filters whose `identifier.name` or, if no identifier is present, filter type matches one of the comma-separated names in `filter_str`. Optionally limit the operation to comma- or whitespace-separated observer full names or short names in `obs_str`. The modified YAML is written to stdout.

```bash
yj removefilter jedivar.yaml "PolygonCheck, ObsErrorInit" "t133, t183"
```

## 11. `yj keepfilter <file> <filter_str> [obs_str]`
Within the selected observers (all observers by default), keep only filters matching `filter_str`; other observers remain unchanged. Filter selection and output behavior are the same as `removefilter`.

```bash
yj keepfilter jedivar.yaml "PolygonCheck, ObsErrorInit" t133
```

## 12. `yj dump <file> <querystr>`
Dump a yaml block of a super YAML file referred to by `querystr`.   
Output to stdout.    
Check [this wiki](https://github.com/hifiyaml/hifiyaml/wiki/%60hifiyaml%60-guide#2-query-string-querystr) to learn more about what is a `querystr`.    
Example:
```
yj dump jedivar.yaml "cost function/background"
```

### JEDI-specific querystr: `#observer[:filter_identifier]#[/path/to/a/block]`

For JEDI YAML files, `yj` supports a shorthand syntax that resolves an observer (and optionally a filter) by **name** instead of requiring the numeric index in the `observations/observers/N/...` path.

**Format:**
```
#observer_name#/path/to/block
#observer_name:filter_identifier#/path/to/block
```

- `observer_name` — matches either the full observer name (such as `aircar_t133`) or its short name (such as `t133`).
- `filter_identifier` — optional; matches the filter's `identifier.name` value.
- `/path/to/block` — (optional) a standard querystr path relative to the resolved observer or filter

**Examples:**
```bash
# Dump the action block of the "ObsErrorInit" filter in aircar_t133
yj dump getkf.yaml "#aircar_t133:ObsErrorInit#/action"

# Dump the observer's obs operator (do not specify a filter selector)
yj dump getkf.yaml "#aircar_t133#/obs operator"

# Dump the entire observer block
yj dump getkf.yaml "#aircar_t133#"
```

**Notes:**
- Filter lookup searches `obs filters`, `obs prior filters`, `obs pre filters`, and `obs post filters`; identifiers should be unique within an observer.
- If the observer or filter is not found, an error is printed to stderr and the command exits unsuccessfully.

## 13. `yj drop <file> <querystr>`
Drop (i.e. remove) a yaml block of a super YAML file referred to by `querystr`.    
Output to stdout.    
Example:
```
yj drop jedivar.yaml "observations/observers"
```

## 14. `yj modify <file> <querystr> <new_block(string or file)>`
Modify a yaml block of a super YAML file referred to by `querystr` to a new_block from either a string or a file.   
Output to stdout.    
Example:
```
# change filename from mpasout.nc to init.nc at cold start cycles

yj modify jedivar.yaml "output/filename"  "filename: init.nc"
```
```
# change the static BEC component from GSIBEC to BUMP BEC

yj modify jedivar.yaml "cost function/background error/components/0/covariance" bec_bump.yaml
```

## 15. `yj sat_anchors <mysis> [spaces]`
Generate YAML anchor blocks for a satellite SIS such as `atms_npp`. The command reads `satinfo` from the current working directory. If `cloudy_radiance_info` is also present and an observation type matches the SIS name, it appends cloud-amount anchors (`cldamt_x0` and `cldamt_x1`). Optional `spaces` prefixes each generated line with the requested indentation.

```bash
yj sat_anchors atms_npp
yj sat_anchors atms_npp "        "
```



