`yamltools4jedi` supports two different backends:
1. [`PyYAML`](https://pyyaml.org/wiki/PyYAMLDocumentation)    

`PyYAML` parses a JEDI YAML file into standard Python objects (dictionaries and lists), effectively representing the data as a tree structure. Once loaded, users can leverage powerful and intuitive Python language to perform a wide range of operations with ease.    

The main drawback is that `PyYAML` does not preserve original YAML file formatting—comments are lost, anchors and aliases may be expanded, and list styles may change. This is often acceptable if `PyYAML` is the final stage of processing, but it may cause issues to users if further modifications are needed before the YAML file is finalized.    

`yamltools4jedi` includes [a demo script](https://github.com/hifiyaml/yamltools4jedi/blob/main/tests/test_pyyaml.sh) showing how to use the `PyYAML` backend.

# Under the hood
`yamltools4jedi` supports two different backends:
1. [`PyYAML`](https://pyyaml.org/wiki/PyYAMLDocumentation)    

`PyYAML` parses a JEDI YAML file into standard Python objects (dictionaries and lists), effectively representing the data as a tree structure. Once loaded, users can leverage powerful and intuitive Python language to perform a wide range of operations with ease.    

The main drawback is that `PyYAML` does not preserve original YAML file formatting—comments are lost, anchors and aliases may be expanded, and list styles may change. This is often acceptable if `PyYAML` is the final stage of processing, but it may cause issues to users if further modifications are needed before the YAML file is finalized.    

`yamltools4jedi` includes [a demo script](https://github.com/hifiyaml/yamltools4jedi/blob/main/tests/test_pyyaml.sh) showing how to use the `PyYAML` backend.

2. [`hifiyaml`](https://github.com/hifiyaml/hifiyaml/wiki)    

`hifiyaml` is a high-fidelity YAML parser and editor that preserves the original formatting—including comments, anchors, and aliases, etc. It processes a JEDI YAML file as a list of lines, performing operations based on line content and indentation, while also understanding the relationships among lines, dictionaries, and lists.
     
Most `yamltools4jedi` commands work similarly between the two backends, though a few differences exist in specific cases due to their underlying design.