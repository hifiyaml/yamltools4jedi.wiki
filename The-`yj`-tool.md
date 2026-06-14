`yj` stands for `y`amltools for `j`edi.    

This tool is ready to use as long as the [`yamltools4jedi`](https://pypi.org/project/yamltools4jedi/) package is installed in the current Python environment.     
- **Note1**: `yamltools4jedi` has been pre-installed in the `pyDAmonitor` Python environment on all supported RDHPCS and hence no extra installation is needed.    
- **Note2**: All the following processes are WYSIWYG, preserving the exact formatting of the original YAML files._

## 1. `yj <file> split1`
Split a super YAML files into small files per observers.    
The split results are under `split1.<file>`

## 2. `yj <file> split2`
Split a super YAML files into small files per observers/filters.    
The split results are under `split2.<file>`
This is good to read/edit/update YAML configurations filter by filter and observer by observer

## 3. `yj <dir> pack [file]`
Pack the split files generated in step1 or step2 into a super YAML file.    
If a file name is provided, use it. Otherwise, the packed YAML file name defaults to `pack.<dir>` (if `split1` or `split2` are in the `<dir>` name, they will be removed)

## 4. `yj <file1> compare1 <file2>`
Compare two super YAML files by common observers and also show the observers in one file but NOT in another file.

## 5. `yj <file1> compare2 <file2>`
Compare two super YAML files by common observers/filters and also show the observers/filters in one file but NOT in another file.