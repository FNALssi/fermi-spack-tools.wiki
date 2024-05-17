
I think it makes sense to replace this current body of shell scripts with:
* spack extensions so that they become spack commands
* config files for:
  * our preferred packages.yaml and 
  * mirrors/buildcaches
* and finally, roll all these into the fermi spack branches, pref. as submodules

Thus a git clone --recursive of our fermi spack repository would implicitly 
include all of our extensions and config files from the repositories. 