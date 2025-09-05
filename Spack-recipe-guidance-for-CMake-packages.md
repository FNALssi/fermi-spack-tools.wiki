_[DRAFT]_

This page provides guidelines for creating (and maintaining) Spack recipes that correspond to experiment-owned, CMake-based packages. 

## `CMakeLists.txt` files

1. CMakeList.txt files should contain the `find_package` calls for any libraries directly used by the package.

2. Transitive dependencies should not be specified except in the case of CMake targets that do not adequately impute transitive dependencies.

## Specify only direct dependencies

1. Spack recipes should specify `depends_on(...)` for only the direct dependencies as specified in the package's `CMakeLists.txt` file(s).

2. Spack recipes should not express transitive dependencies.

3. Specify version information for a direct dependency only as demanded by API compliance. 

    - For example, if a package directly uses Root, and requires Root 6.28 or newer (picking an arbitrary version number), then the recipe should contain that restriction (e.g., `depends_on("root@6.28:")`, where the trailing colon `:` indicates no upper limit on the version number).
    - Package recipes should rarely specify a complete version number for a dependency (e.g. `depends_on("root@6.28.04")` is discouraged)


