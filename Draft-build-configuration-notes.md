# Build Stuff #

DRAFT Notes on how we should(?) do configuring of compatible Spack builds for CSAID.

## From-scratch Builds ##

### Types of environments Used ###

We will use Spack [environments](https://spack.readthedocs.io/en/latest/replace_conda_homebrew.html#spack-environments) for three different purposes: 
* build, 
* distribution, and 
* usage.

Build environments will be used to actually compile the software and will be configured with directory paddning to facilitate redistribution, etc.  Distribution environments will collect subsets of that builds for distribution and provide a spack.lock file which can be uploaded to a distribution node and used to distribute that subset together. Usage environments will be created in places like /cvmfs with mixtures of different distribution environments for end users to `spack activate` to access their software. This document will discuss each of these environments, and especially focus on the large build environments needed for getting consistent sets of packages for the process. 

The initial build environments will be large, and contain as many CSAID supported packages used by experiments as are feasible, so as to let the Spack concretizer find consistent solutions. This document will also describe how to partition the parts of this large environment configuration  into sections that can be cooperatively maintained by the appropriate development groups, combined via include: directives. 

### Breaking up the Build Environment Configuration ###

Currently the spack.yaml files for building our packages are largely a few sections:
1. a `specs:` list listing root packages for the environment
1. a `concretizer:` section listing concretization settings, and the first part of `packages:all:` specfying generally preferred compilers, variants, etc.
1. a remaining `packages:` section listing versions and variant specifics for particular packages

This looks something like:
```
spack:
  specs:
  - art
  - art-root-io
  - canvas
  [...]
  view: false
  concretizer:
    # timeout: 300
    unify: true
    reuse:
      roots: true
      from:
      - type: local
      - type: external
  packages:
    all:
      providers:
        libc:
        - glibc
        'zlib-api:':
        - zlib
      variants:
      - generator=ninja
      prefer:
      - '%gcc@=12.5.0'
      target:
      - 'x86_64_v3'
    abseil-cpp:
      prefer:
      - build_type=Release
      - cxxstd=20
    art:
      prefer:
      - '@=3.14.04'
      - build_type=RelWithDebInfo
      - cxxstd=20
    [...]
```

The recommendation here is to split the first and last section into separate sections, one each for groups like Artists, LArSoft developers, Data Management folks, and experiment software developers.  So for example the Artists would maintain the Critic/Art lists `art_specs.yaml` and `art_packages.yaml`

art_specs.yaml:
```
definitions:
- art_specs:
  - art
  - art-root-io
  - canvas
  [...]
```

art_packages.yaml:
```
packages:
  art:
    require:
    - '@=3.14.04'
  boost:
    require:
    - '+atomic+chrono+exception+filesystem+iostreams+json+math+python+serialization+stacktrace+test+thread'
    - '@=1.82.0'
    - cxxstd=17
    prefer:
    - '%system_compiler'
   [...]
```

and the overall spack.yaml file would look like (for a "prof" build)

```
spack:
  toolchains:
    build_compiler:
    - spec: '%c=gcc@=12.5.0'
      when: '%c'
    - spec: '%cxx=gcc@=12.5.0'
      when: '%cxx'
    - spec: '%fortran=gcc@=12.5.0'
      when: '%fortran'
    system_compiler:
    - spec: '%c=gcc@:12'
      when: '%c'
    - spec: '%cxx=gcc@:12'
      when: '%cxx'
    - spec: '%fortran=gcc@:12'
      when: '%fortran'
  include:
  - path: https://spack-cache-1.fnal.gov/binaries/test_configs/art_specs.yaml
    sha256: 747483ad0891a131ec1556652dcfc45aeaa216bcf418be5ef44a5c8c38cd28a0
  - path: https://spack-cache-1.fnal.gov/binaries/test_configs/art_packages.yaml
    sha256: 8859e9975e2d5664d3746f3daa9c1a2d00b2543bdcd20228bbb05cda142f77c0
  - path: https://spack-cache-1.fnal.gov/binaries/test_configs/larsoft_specs.yaml
    sha256: f95acbb477f080f47dd5cbcd322f67f23f9ee26fe2d337892a4fe6f4c4cb3bb0
  - path: https://spack-cache-1.fnal.gov/binaries/test_configs/larsoft_packages.yaml
    sha256: 342549645ef2e9b4067996a2fab1fa697d7b9f2c2af670c6f02cf3709edca9fc
  - path: https://spack-cache-1.fnal.gov/binaries/test_configs/fife_specs.yaml
    sha256: 98eca35ee2c73f430eba2504b5b3dffac307fdde5a65fa6796b52b78530ac035
  - path: https://spack-cache-1.fnal.gov/binaries/test_configs/fife_packages.yaml
    sha256: a57ef0f821b909ea20c554288561437cc495cb04da1e07537994cb848fa0ab34
  specs:
    - $art_specs
    - $fife_specs
    - $larsoft_specs
  view: false
  concretizer:
    # timeout: 300
    unify: true
    reuse:
      roots: true
      from:
      - type: local
      - type: external
  packages:
    all:
      providers:
        libc:
        - glibc
        'zlib-api:':
        - zlib
      variants:
      - generator=ninja
      - build_type=RelWithDebInfo
      - cxxstd=20
      prefer:
      - '%system_compiler'
      target:
      - x86_64_v3
    # override system external in packages.yaml for hwloc
    hwloc:
      externals:: []
```

The idea being that the various organizations xxx_specs.yaml and xxx_packages.yaml would be available as URLs (preferably github URLs under version control somewhere) and the actual spack.yaml file in a build environment would be basically just this long, and could be modified for custom compiler or target choices for custom builds of the same releases, etc.

Initial tests of this approach indicate that we can and do get the same concretizations from environments constructed with this include approach as we do with one monolithic file; as long as we actually get all the `package:` section bits included.

### Monolithic Union Builds ###

Getting an initial set of consistent packages is best accomplished by concretizing and building one monolithic environment with as many of the various organizations spec.yaml and packages.yaml files combined as possible.   Getting this to concretize checks for conflicting package requirements, and finds combinations of variants for lower level packages (i.e. boost) that meet everyone's needs. Once it is built, it can be split into individual organization environments which have the roots from their respective _organization_`_specs.yaml` files. 

### Splitting out packages for distribution ###

For distribution, we recommend splitting up the monolithic union build into smaller environments based on the _organization_`_specs.yaml` files.  You basically find the list of packages you want in the particular specs.yamls file, get the hashes for those specs from the monolithic union build environment, and `spack add package/hash` those into a distribution environment followed by a "spack install".  This task can be automated with a simple script.   The packages can be `spack buildcache push`-ed into a binary cache, and the `spack.lock` files and related information can be uploaded to a distribution server.

The script in Appendix A is one way that the split could be accomplished.
It is also possible that the Spack `reuse` of environments might yield the same result.
Appendix B shows how this can be done with `reuse`.

## Experiment software builds With CVMFS ##

Experiments who want to build their experiment code against LarSoft or Art, etc. should 
* setup a Spack build instance 
  * `spack subspack --with-padding /my/build/area`
  * `source /my/build/area/setup-env.sh`
* create and activate build environment with --include-concrete of a /cvmfs larsoft environment
  * `spack env create --include-concrete installed_larsoft build_dune `
  * `spack env activate build_dune`
  * `spack cd --env`
* now edit the spack.yaml to look like the following:

```
spack:
  include:
  - dune_specs.yaml
  - dune_packages_10_09_00d00.yaml
  specs: 
  - $dune_specs
  view: true
  concretizer:
    unify: true
  include_concrete:
  - /scratch/mengel/exp_demo_1.0/var/spack/environments/larsoft_install
  packages:
    all:
      providers:
        libc:
        - glibc
        'zlib-api:':
        - zlib
      variants:
      - generator=ninja
      prefer:
      - '%build_compiler'
      target:
      - 'x86_64_v3'
```
* You should now be able to `spack concretize `and `spack install` your dune environment.

where the dune_packages....yaml file is the set split out 

## Experiment software builds  Without CVMFS ##

Experiments who want to build their experiment code against LarSoft or Art, etc. should 
* setup a Spack build instance (i.e. one made with `bootstrap --with-padding`)
* install and configure (with `spack compiler find`) needed compilers and
* install the needed larsoft environment  via spack.lock file:
  * download the larsoft_spack.lock file from [TBD currently file://scratch/mengel/bc_1.0/spack_locks]
  * spack env create install_larsoft larsoft_spack.lock
  * spack -e install_larsoft install 
* similarly install the `environment_spack.lock` into an `install_environment` environment. 
* create and activate build environment with --include-concrete of that environment
  * `spack env create --include-concrete install_larsoft build_dune `
  * `spack env activate build_dune`
  * `spack cd --env`
* now edit the spack.yaml to look like the following:

```
spack:
  include:
  - dune_specs.yaml
  - dune_packages_10_09_00d00.yaml
  specs: 
  - $dune_specs
  view: true
  concretizer:
    unify: true
  include_concrete:
  - /scratch/mengel/exp_demo_1.0/var/spack/environments/larsoft_install
  packages:
    all:
      providers:
        libc:
        - glibc
        'zlib-api:':
        - zlib
      variants:
      - generator=ninja
      prefer:
      - '%gcc@=12.5.0'
      target:
      - 'x86_64_v3'
```
* You should now be able to `spack concretize `and `spack install` your dune environment.

where the dune_packages....yaml file is the set split out 

## Appendix A -- sample split script ##

Although the split operation here should probably be built into a Spack extension; the following script will auto-split
the current environment, assuming the various xyz_specs.yaml files are present in the current directory and the union
environment is active.  This can of course be done by hand, i.e copying and pasting the `spack spec -Il` output  to get `spack add package/hash` commands.

```
spack spec -Il > ssil.out

prefix=$(date -I)

for f in *_specs.yaml
do
    # get split name from specs.yaml filename
    split=$(echo $f | sed -e 's/_specs.yaml//')

    # turn the specs.yaml file into file of 'packagename@' lines to use with fgrep
    sed -e '1,2d' -e 's/^....//' \
	-e 's/$/@/' \
	< ${split}_specs.yaml > ${split}pats

    # pick environment name
    ename="${split}_split_${prefix}"

    spack env create $ename
    spack env activate $ename

    # use the package name patterns to get the matching lines from spack spec, 
    # and turn them into 'spack add package/hash' commands
    fgrep -f ${split}pats ssil.out |
        sed -e 's/^.....//' \
	    -e 's/@.*//' \
	    -e 's/\(.*\)  \(.*\)/\2 \/\1/' \
	    -e 's/^/spack add /'  > ${split}_add.sh

    # run the spack add commands
    . ./${split}_add.sh

    spack install
    spack env deactivate

done
```

### Appendix B -- splitting with `reuse`

This solution requires a script that creates the several smaller environments we want from the grand unified build.