### Run build-spack-env Jenkins job and sync buildcaches to SciSoft mirror with directions [here](https://github.com/FNALssi/fermi-spack-tools/wiki/Building-Jenkins-build%E2%80%90spack%E2%80%90env-job-and-syncing-the-output-with-SciSoft-spack%E2%80%90mirror)
* As part of the sync process a tarball with the spack environment spack.lock files is downloaded and unpacked into a directory with the system compiler and build number, eq. `gcc-4.8.5-669`
*  For plain layout the environment directories can be found in `spack_env/var/spack/environments`
```
 ls gcc-4.8.5-669/spack_env/var/spack/environments/
critic-2-12-04-gcc-12-2-0-cxx17-prof-gcc-4-8-5  gcc-12-2-0-gcc-4-8-5
```
* For unified layout the environment directories can be found in `spack_env/spack/spack_version/NULL/var/spack/environments`
```
ls gcc-4.8.5-668/spack_env/spack/v0.21.0-fermi/NULL/var/spack/environments/
critic-2-13-03-gcc-13-1-0-cxx20-prof-gcc-4-8-5  mu-3-14-03-gcc-13-1-0-cxx20-prof-gcc-4-8-5
gcc-13-1-0-gcc-4-8-5                            muse-ext-p052-gcc-13-1-0-cxx20-prof-gcc-4-8-5
```
* The environment subdirectories can be copied to a temporary path on the cvmfs server.

* Log into the cvmfs server, start a transaction and run the Spack setup_env.sh script.
  `source /cvmfs/mu2e.opensciencegrid.org/packages/setup-env.sh`

* Add the SciSoft buildcache mirror with the correct name for your Spack layout type (unified or plain) if needed 
```
  binary_cache: https://scisoft.fnal.gov/scisoft/spack-mirror/spack-binary-cache-unified
  compiler_cache: https://scisoft.fnal.gov/scisoft/spack-mirror/spack-compiler-cache-unified
```

* Create an environment from the spack.lock file for the built environment. Note the name of the environment subdirectory reflects the restriction on environmnent directory names.

  `spack env create muse-ext-p052-slf7-e28-prof tmpddir/mu-3-14-03-gcc-13-1-0-cxx20-prof-gcc-4-8-5/spack.lock`

  `cp tmpddir/mu-3-14-03-gcc-13-1-0-cxx20-prof-gcc-4-8-5/spack.yaml spack/spack_version/NULL/var/spack/environments/muse-ext-p052-slf7-e28-prof`
  
* Install the environment from buildcache

  `spack env activate muse-ext-p052-slf7-e28-prof`

  `spack install --cache-only`

* Note this only works if the OS on the cvmfs server and the build server are the same. Installing AL9 buildcaches on an SL7 cvmfs server is the topic on another wiki page.

* The environment subdirectories can alternatively be copied to the the corresponding location for the Spack installation on cvmfs assuming the cvmfs server is in a transaction. In this case it possible to activate the environment directly and install it from buildcache.

