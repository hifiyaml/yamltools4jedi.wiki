<img width="150" height="80" alt="yamltools4jedi2" src="https://github.com/user-attachments/assets/d7d950db-6c2a-4ca7-8961-9678dc1125b5" />

# Installation
```
pip install yamltools4jedi
```
# Guide
Based on [`hifiyaml`](https://pypi.org/project/hifiyaml/), which is a High Fidelity WYSIWYG YAML parser and emitter than exactly preserve exact formatting, `yamltools4jedi` helps users easily read and edit super YAML files (which may contain tens of thousands of lines) by focusing on small, targeted blocks one at a time—making the process less error-prone.     

A YAML file typically contains many blocks and `yamltools4jedi` supports the following operations on blocks:
- dump a YAML block to stdout or a file
- drop a YAML block  _(eg., we can drop an observer/filter; or we can drop the static BEC component to run pure 3DEnVAR)_
- modify a block to another block _(eg., we can modify the BUMPBEC to GSIBEC, etc)_
- split a massive YAML file into individual observers/filters for easier viewing, editing and comparison. Check [example 1](https://github.com/hifiyaml/yamltools4jedi/tree/main/tests/ref_hifiyaml/split.default_2/adpsfc_t187)&emsp;[example 2](https://github.com/guoqing-noaa/myrrfsyamls/tree/main/ncar_global_hybrid3denvar/obs/amsua_metop-a)
- re-pack multiple individual observers/filters into one JEDI-DA-ready super YAML file

Quick demos are available in:
- [`tests/yth`](https://github.com/hifiyaml/yamltools4jedi/blob/main/tests/yth) -- shows the basic `dump`, `drop`, `modify`, `split`, `pack` operations.    
- [`tests/ythx`](https://github.com/hifiyaml/yamltools4jedi/blob/main/tests/ythx) -- demonstrates how to quickly convert a getkf.yaml from the `observer` model to the `solver` or `post observer` modes and how to utilize the GSI `convinfo` and `satinfo` files to manage observers in a JEDI YAML file for assimilation.

For quick start testing, see: [`tests/test_hifiyaml.sh`](https://github.com/hifiyaml/yamltools4jedi/blob/main/tests/test_hifiyaml.sh) (run it under the `tests` directory):
```
#!/bin/bash
# use the "yt" and "ytx" scripts to test the yamltools4jedi based on the hifiyaml backend
# yt = YamlTools (on hifiyaml)
# ytx = yt_eXtended

rm -rf tmp
mkdir -p tmp

export YT_DEDENT=true
yt demo.yaml dump "cost function/observations/observers/0/obs space" > tmp/ctest1.yaml
export YT_DEDENT=fase
yt demo.yaml dump "cost function/observations/observers/0/obs space" > tmp/ctest2.yaml

yt demo.yaml drop "cost function/observations/observers" > tmp/no_obs.yaml

yt demo.yaml modify "output/filename" "filename: ana.nc"  > tmp/ana.yaml
yt demo.yaml modify "cost function/background error/components/0/covariance" bec_bump.yaml > tmp/becbump.yaml

export YT_DEDENT=true
export YT_SPLIT_LEVEL=1
yt demo.yaml split
mv split.demo.yaml tmp/split.default_1.0

export YT_DEDENT=fase
export YT_SPLIT_LEVEL=1
yt demo.yaml split
mv split.demo.yaml tmp/split.default_1.1

export YT_DEDENT=fase
export YT_SPLIT_LEVEL=2
yt demo.yaml split
mv split.demo.yaml tmp/split.default_2

export YT_LIST_INDENT=false
export YT_PLAIN_PACK=true
yt tmp/split.default_1.1 pack tmp/pack1.1.yaml
diff tmp/pack1.1.yaml demo.yaml
if (( $? == 0 )); then
  echo "GOOD: split and re-pack generate the identical YAML file"
else
  echo "FATAL: pack1.1.yaml is different from demo.yaml"
fi

export YT_DEDENT=fase
export YT_PLAIN_PACK=true
yt tmp/split.default_2 pack  tmp/pack2.yaml
diff tmp/pack2.yaml demo.yaml
if (( $? == 0 )); then
  echo "GOOD: split and re-pack generate the identical YAML file"
else
  echo "FATAL: pack2.yaml is different from demo.yaml"
fi

export YT_USE_CONV_SAT_INFO=false
export YT_YTYPE="getkf"
export YT_GETKF_TYPE="solver"
ytx getkf.yaml > tmp/solver.yaml

export YT_USE_CONV_SAT_INFO=false
export YT_YTYPE="getkf"
export YT_GETKF_TYPE="post"
ytx getkf.yaml > tmp/post.yaml

export YT_USE_CONV_SAT_INFO=true
export YT_YTYPE="jedivar"
ytx demo.yaml > tmp/conv_sat_info.yaml

diff -rf tmp ref_hifiyaml 1>/dev/null 2>/dev/null
if (( $? == 0 )); then
  echo "test passed, identical results."
else
  echo "test failed, different results from 'diff -r tmp ref_hifiyaml'!"
fi
```