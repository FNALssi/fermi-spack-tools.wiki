# Build Stuff #

DRAFT Notes on how we should(?) do configuring of compatible Spack builds for CSAID.

## From-scratch Builds ##

### Types of environments Used ###

We will have Spack build, distribution, and usage environments, 

The build environments will be large, and contain as many CSAID supported
packages used by experiments as are feasible, so as to let the Spack
concretizer find consistent solution.   This document will also
describe how to partition the parts of this large environment configuration 
into sections that can be cooperatviely maintaine with the appropriate
development groups, combind via include: directives. 

The distribution environments will be created by adding subsets of the
already built build environment by package/hash, and generating a 
spack.lock file which can be uploaded to a distribution node and used to 
distribute that subset together. 

Experiment runtime usage environments will install one or more of these distribution environment packages to provide a runtime environment that experimenters cna setup that contains software that they will need.

### Breaking up the Build Environment Configuration ###

Currently the spack.yaml files for building our packages are largely a few sections:
1. a `specs:` list listing root packages for the environment
1. a `concretizer:` section listing concretization settings, and the first part of `packages:all:` specfying generally preferred compilers, variants, etc.
1. a remaining `packages:` section listing versions and variant specifics for particular packages

This looks something like:
```
spack:
  definitions:
  - compiler: [gcc@=12.5.0]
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

The proposal here is to split the first and last section into separate sections, one each for groups like Artists, Larsoft developers, Data Management folks, and experiment software developers.  So for example the Artists would maintain the Critic/Art lists art_specs.yaml and art_prefs.yaml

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
    prefer:
    - '@=3.14.04'
    - build_type=RelWithDebInfo
    - cxxstd=20
  boost:
    require:
    - '+atomic+chrono+exception+filesystem+iostreams+json+math+python+serializ
ation+stacktrace+test+thread'
    - '@=1.82.0'
    - 'cxxstd=17'
   [...]
```

and the overall spack.yaml file would look like

```
spack:
  definitions:
  - compiler: [gcc@=12.5.0]
  include:
  - https://.../art_specs.yaml
  - https://.../art_packages.yaml
  - https://.../larsoft_specs.yaml
  - https://.../larsoft_packages.yaml
 specs:
 - $art_specs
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
      prefer:
      - '%gcc@=12.5.0'
      target:
      - 'x86_64_v3'
```

The idea being that the various organizations xxx_specs.yaml and xxx_packages.yaml would be available as URLs (preferably github URLs under version control somewhere) and the actual spack.yaml file would be basically just this long, and could be modified for custom compiler or target choices for custom builds of the same releases, etc.