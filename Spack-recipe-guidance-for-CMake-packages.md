> [!NOTE]
> Detailed information on creating Spack recipes is provide by Spack's [packaging guide]( https://spack.readthedocs.io/en/latest/packaging_guide_creation.html).
> This page provides guidelines for creating (and maintaining) Spack recipes that correspond to CMake-based packages owned by Fermilab experiments that are moving from UPS to Spack.

## `CMakeLists.txt` files

1. CMakeList.txt files should contain the `find_package` calls for any libraries directly used by the package.

2. Transitive dependencies should not be specified except in the case of CMake targets that do not adequately impute transitive dependencies.

## Creating the package recipe

The package recipe is a Python class that should inherit from Spack's `CMakePackage` base class.  You can create the recipe by typing

```console
$ spack create --template cmake --name <pkg_name>
```

## Specify only direct dependencies

1. Spack recipes should specify `depends_on(...)` for only the direct dependencies as specified in the package's `CMakeLists.txt` file(s).

2. Spack recipes should not express transitive dependencies.

3. Specify version information for a direct dependency only as demanded by API compliance. 

    - For example, if a package directly uses Root, and requires Root 6.28 or newer (picking an arbitrary version number), then the recipe should contain that restriction (e.g., `depends_on("root@6.28:")`, where the trailing colon `:` indicates no upper limit on the version number).

4. Package recipes should rarely specify a complete version number for a dependency (e.g. `depends_on("root@6.28.04")` is discouraged).  Instead, specific versions should be included in Spack environment configurations.

## Variants

Package variants are discussed fully in Spack's [packaging guide](https://spack.readthedocs.io/en/latest/packaging_guide_creation.html#variants).  Reasonable variants to include for experiment packages include:

- `cxxstd`, which is often used to denote which C++ standard CMake should use to build the package
- a variant corresponding to each CMake option supported by the package

The `CMakePackage` base class also automatically provides variants (e.g.):

```console
$ spack info larana
⋮
Variants:                        
    build_system [cmake]        cmake
        Build systems supported by the package
    ⋮
                                                                  
    when build_system=cmake                                       
      build_type [Release]      Debug, MinSizeRel, RelWithDebInfo, Release                                                          
          CMake build type                                        
      generator [make]          none
          the build system generator to use
                                 
    when build_system=cmake ^cmake@3.9:                           
      ipo [false]               false, true
          CMake interprocedural optimization 
```

## Example

## Upgrading to a newer compiler
