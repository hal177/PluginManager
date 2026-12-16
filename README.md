# PluginManager

## Description
PluginManager, a C++ library for applications built from plugins loaded at run time

## Source
`src/` is version 2.0 of PluginManager: the tree of `master` at
`99213c8d15e202f34d982fc3b35111ff44944f0d`, the commit the applications build. PluginManager
has no releases. `UPSTREAM` records the commit and its tree: `git rev-parse 2.0:src` is that
tree. `src/` is never edited. Its CMake project has no install rules; the recipe adds them.

## Build and release
Built and released from hal177/thirdparty (`packages/pluginmanager`) as
`pulmera-pluginmanager-2.0` (the shared library) and `pulmera-pluginmanager-2.0-dev` (SDK:
headers, library, CMake package for `find_package(PluginManager)`). Its release is `v2.0` of
this repository.

## License
Free Public License 1.0.0 (0BSD), in `src/README.md`.
