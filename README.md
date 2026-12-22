# LuaSocket Windows x64 build kit (Lua 5.5 / MSVCRT)

This repository is a small GitHub Actions build project. It produces a public ZIP containing LuaSocket's native Windows modules and Lua files for:

- LuaBinaries **5.5.0, Win64, DLLw6**
- MinGW-w64 / **MSVCRT** runtime
- 64-bit Windows
- LuaSocket upstream snapshot pinned to commit `9e5a5efe14b8b79c5f16cdf0fd902cacee50e2a3` (LuaSocket 3.1.0 code line)

It does **not** require MinGW, GCC, MSYS2, or a Lua compiler on your own PC. GitHub Actions downloads a pinned Linux-hosted LLVM-MinGW cross-toolchain, verifies its SHA-256, and performs the build on a GitHub-hosted Ubuntu runner.

## Publish it from your own public GitHub repository

1. Create a new **public** GitHub repository, for example `luasocket-win64-lua55`.
2. Upload the files from this kit, preserving the path `.github/workflows/build.yml`.
3. Commit the files to `main` (or `master`). GitHub Actions will build the package on a GitHub-hosted runner and produce a downloadable artifact under **Actions → Build LuaSocket for LuaBinaries 5.5 x64 (MSVCRT) → Artifacts**. No compiler or build tools are installed on your own PC.
4. To publish a permanent public Release without using Git locally, open **Releases → Draft a new release**, create a new tag such as `v1.0.0` from the default branch, and publish it. The published-release event starts the workflow; it builds the ZIP and uploads it to that Release. Pushing a version tag from Git also works.

The repository itself only needs this README and the workflow. The LuaSocket source and LuaBinaries SDK are fetched by the workflow.

## Important compatibility note

The resulting ZIP is intended for LuaBinaries' `lua-5.5.0_Win64_dllw6_lib.zip` runtime, which is the MinGW-w64 / MSVCRT variant. It is **not** a universal DLL for every Lua 5.5 distribution. MSVC- and UCRT-built Lua runtimes need separately built modules.

After the Release is created, users can download the ZIP from the repository's Releases page. The archive contains `lib/lua/5.5` and `share/lua/5.5`, laid out for merging into the default per-user LuaRocks tree at `%APPDATA%\luarocks`.

## Build provenance

- LuaSocket source: `lunarmodules/luasocket`, pinned commit above.
- Lua SDK/runtime: LuaBinaries 5.5.0 Win64 DLLw6 package.
- Cross-toolchain: `llvm-mingw-20261215-msvcrt-ubuntu-22.04-x86_64.tar.xz`.
- Toolchain SHA-256: `3977993456c53a4347f444c103d84db2dc05a83e358c3a30816601ed1ad6a9a7`.

The workflow produces a ZIP and a `SHA256SUMS.txt` file. This kit is a build recipe; the binary itself is produced only when the workflow runs successfully on GitHub Actions.
