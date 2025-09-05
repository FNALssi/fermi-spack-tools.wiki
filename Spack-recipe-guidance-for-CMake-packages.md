_[DRAFT]_

## `CMakeLists.txt` files

1. CMakeList.txt files should contain the `find_package` calls for any libraries directly used by the package.

## Specify only direct dependencies

1. Spack recipes should specify `depends_on(...)` for only direct dependencies, and version information only as demanded by API compliance. For example, if a package directly uses Root, and requires Root 6.28 or newer (picking an arbitrary version number), then the recipe should contain that restriction (e.g., `depends_on("root@6.28:")`, where the trailing colon `:` indicates no upper limit on the version number).
    - Package recipes should rarely specify a complete version number for a dependency (e.g. `depends_on("root@6.28.04")` is discouraged)

2. Spack recipes should not express transitive dependencies; Spack itself will determine what the transitive dependencies are.
