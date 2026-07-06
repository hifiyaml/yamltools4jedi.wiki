`yj` stands for `y`amltools for `j`edi.   
This command line tool can:
 - Split, pack, compare super YAML files
 - listobs, removeobs, keepobs to list/remove/only_keep specified observers of a super YAML file.
 - Dump, drop, modify any parts of a super YAML file.    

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

## 9. `yj dump <file> <querystr>`
Dump a yaml block of a super YAML file referred to by `querystr`.   
Output to stdout.    
Check [this wiki](https://github.com/hifiyaml/hifiyaml/wiki/%60hifiyaml%60-guide#2-query-string-querystr) to learn more about what is a `querystr`.    
Example:
```
yj dump jedivar.yaml "cost function/background"
```

### JEDI-specific querystr: `#obs[:filter]#[/path/to/a/block]`

For JEDI YAML files, `yj` supports a shorthand syntax that resolves an observer (and optionally a filter) by **name** instead of requiring the numeric index in the `observations/observers/N/...` path.

**Format:**
```
#observer_name#/path/to/block
#observer_name:filter_id#/path/to/block
```

- `observer_name` — matches against the observer's name in the yaml file, such as aircar_t133, etc 
- `filter_id` — (optional) matches against the `filter id:` field within the observer's filters
- `/path/to/block` — (optional) a standard querystr path relative to the resolved observer or filter

**Examples:**
```bash
# Dump the action block of the "obsErrorInit" filter in the aircar_t133 observer
yj dump getkf.yaml "#aircar_t133:obsErrorInit#/action"

# This is equivalent to manually finding the observer index and filter index:
# yj dump getkf.yaml "observations/observers/19/obs filters/3/action"

# Dump the entire observer block
yj dump getkf.yaml "#aircar_t133#"
```

**Notes:**
- The search for `filter_id` checks `obs filters`, `obs prior filters`, `obs pre filters`, and `obs post filters` and `filter id` should be unique in an observer.
- If the observer or filter is not found, an error is printed to stderr.

## 10. `yj drop <file> <querystr>`
Drop (i.e. remove) a yaml block of a super YAML file referred to by `querystr`.    
Output to stdout.    
Example:
```
yj drop jedivar.yaml "observations/observers"
```

## 11. `yj modify <file> <querystr> <new_block(string or file)>`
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





