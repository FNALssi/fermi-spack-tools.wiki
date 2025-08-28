To build our software tools in the most reusable fashion, we will need information from the folks responsible
for experiment software bundles, data management tools, etc. of what packages they will need to build against it. 
This would most usefully be provided in the form in which it would be used, two yaml files:
* _exp_`_specs.yaml`
* _exp_`_packages.yaml`

(where _exp_ is the experiment or group name) to be described below.  We would request that updated versions of these be made available
for new releases that are coming out.  They would be best provided in a GitHub repository or similar, where
current and past tagged versions could be fetched via URL. 

[ need something here about updating recipes for new dependencies ]

### _exp_`_specs.yaml`

This file provides a spack.yaml `definition:` block that gives a definition for _exp_`_specs` which is a list of the top-level packages that need to be included.  This should be the list of root packages whose dependencies include all the software the experiment maintains that would need to be compatible with builds of Art, Larsoft, etc.  So for example, the `dune_specs.yaml` file might look like:

```
definitions:
- dune_specs:
  - dunesw
  - protoduneana
```

### _exp_`_packages.yaml`

This file will be a Spack packages.yaml file that lists required flags and versions of packages.  It will probably list all of the experiment or group maintained packages, their currently preferred versions, as well as any variants that should be enabled or disabled,
etc. as well as needed compiler if the package only builds with a particular compiler.   So for example the `dune_packages.yaml` might look like:

```
packages:
  duneana: 
    require: 
    - '@=10_09_00d00' 
  duneanaobj: 
    require: 
    - '@=03_10_00' 
  dunecalib: 
    require: 
    - '@=10_08_02d00' 
  dunecore: 
    require: 
    - '@develop' 
  dunedaqdataformats: 
    require: 
    - '@=4_4_5' 
  dunedataprep: 
    require: 
    - '@=10_09_00d00' 
  dunedetdataformats: 
    require: 
    - '@=4_4_5' 
  duneexamples: 
    require: 
    - '@=10_08_02d00' 
  duneopdet: 
    require: 
    - '@=10_08_02d00' 
  dunepdlegacy: 
    require: 
    - '@=1_01_05' 
  duneprototypes: 
    require: 
    - '@=10_08_02d00' 
  dunereco: 
    require: 
    - '@=10_08_02d00' 
  dunesim: 
    require: 
    - '@=10_08_02d00' 
  dunesw: 
    require: 
    - '@=10_08_02d00' 
  duneutil: 
    require: 
    - '@=10_08_02d00' 
  edep_sim: 
    require: 
    - '@=3.2.0' 
  protoduneana: 
    require: 
    - '@=10_08_02d00' 
  artdaq-core:
    require:
    - '@v3_10_03'
    - build_type=RelWithDebInfo
    - cxxstd=20
```