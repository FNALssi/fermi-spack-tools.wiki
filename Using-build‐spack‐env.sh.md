# Building larsoft environment:

## Checkout build-framework

```
git clone -b larsoft-v09_81_00-spack-reqs https://cdcvs.fnal.gov/projects/build-framework
mkdir bundle
cd bundle
cmake ../build-framework
```
### Update versions as needed, check concretization of generated environment yaml files, commit changes to branch and push to repo

## Checkout fermi-spack-tools
```
git clone https://github.com/FNALssi/fermi-spack-tools
```

## Run build-spack-env.sh script with generated environment yaml files.
```
./fermi-spack-tools/bin/build-spack-env.sh \
--ups=plain --clear-mirrors --cache-write-binaries=all \
'--spack-config-cmd=--scope=site add config:install_tree:padded_length:255' \
--cache-write-sources '--with-cache=scisoft_mirror_sources|https://scisoft.fnal.gov/scisoft/spack-mirror/spack-packages/sources' \ 
--clear-mirrors --with-padding --query-packages --verbosity=DEBUG_4 --spack-version=v0.21.0-fermi \
--fermi-spack-tools-version=main '--spack-repo=https://github.com/FNALssi/fnal_art|larsoft-build' \
'--spack-repo=https://github.com/art-daq/artdaq-spack|develop' '--spack-repo=https://github.com/Mu2e/mu2e-spack|main' \
--cache-write-binaries=roots --no-view /scratch/workspace/SE-667/label1/gcc-11.4.1/bundle/gcc@12.2.0-gcc@11.4.1.yaml \
/scratch/workspace/SE-667/label1/gcc-11.4.1/bundle/critic@2.12.04-gcc@12.2.0-cxx17-prof-gcc@11.4.1.yaml \
/scratch/workspace/SE-667/label1/gcc-11.4.1/bundle/nulite@3.15.04-gcc@12.2.0-cxx17-prof-gcc@11.4.1.yaml \
/scratch/workspace/SE-667/label1/gcc-11.4.1/bundle/larsoft@09.81.00-gcc@12.2.0-cxx17-prof-gcc@11.4.1.yaml
```