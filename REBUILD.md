# Rebuilding this fork

This repo builds a patched `ty` type checker. `ruff/` is a vendored copy of
upstream Ruff plus this fork's change, so a rebuild is always *the vendored
tree as committed* — there is nothing to fetch first.

- [Quick start](#quick-start)
- [What produces what](#what-produces-what)
- [Windows](#windows)
- [Verifying a rebuild](#verifying-a-rebuild)
- [Changing the fork's code](#changing-the-forks-code)
- [Troubleshooting](#troubleshooting)

## Quick start

A plain `git clone` is enough. `ruff/` is committed into the repository, not a
submodule, so there is no `git submodule update --init` step (and running one is
a no-op — there is no `.gitmodules`).

```shell
git clone https://github.com/molo-molo/ty-ooo.git
cd ty-ooo/ruff
cargo build --bin ty          # -> ruff/target/debug/ty
```

`rust-toolchain.toml` pins Rust 1.98.0; rustup honours it automatically inside
`ruff/`, so no manual toolchain install is needed.

All Cargo commands must run from `ruff/`. There is no `Cargo.toml` at the
repository root, so `cargo` there fails with `could not find Cargo.toml`.

## What produces what

| You want                       | Command                                                  | Output                                                        |
| ------------------------------ | -------------------------------------------------------- | ------------------------------------------------------------- |
| The `ty` binary, fast to build | `cargo build --bin ty` (in `ruff/`)                      | `ruff/target/debug/ty`                                        |
| The `ty` binary, as released   | `cargo build --release --bin ty`                         | `ruff/target/release/ty`                                      |
| The Python wheel               | `uv build --build` (**repo root**)                       | `dist/ty-<version>-*.whl`                                     |
| Regenerated docs + schema      | `cargo dev generate-all` (in `ruff/`)                    | `ruff/crates/ty/docs/configuration.md`, `ruff/ty.schema.json` |
| Docs reference copies          | `./scripts/autogenerate_files.sh`                        | `docs/reference/{cli,configuration,rules,environment}.md`     |
| The fork's patch record        | see [Changing the fork's code](#changing-the-forks-code) | `patches/ooo.patch`                                           |

Two things about this table are easy to get wrong:

- **The wheel comes from the repo root, not from `ruff/`.** `maturin build`
    inside `ruff/` succeeds but builds *Ruff's* wheel (`ruff-0.16.8-*.whl`),
    because `ruff/pyproject.toml` is Ruff's. Run `uv build --build` at the root,
    where `[tool.maturin] manifest-path = "ruff/crates/ty/Cargo.toml"` points
    maturin at `ty`.

- **The version string comes from the root `dist-workspace.toml`.** `crates/ty/build.rs`
    reads `version` from its *parent* directory's `dist-workspace.toml`, so the
    binary built inside `ruff/` still reports the fork's version:

    ```console
    $ ruff/target/debug/ty --version
    ty 0.0.84-beta.feox (c60b725fb 2026-11-27)
    ```

    If it prints `unknown` or an upstream `ruff/v*` tag instead, the build ran
    from a checkout that is not inside this repository, so `build.rs` fell back
    to the nearest Git tag.

`cargo dev generate-all` and `./scripts/autogenerate_files.sh` are the two
generation steps. The first writes the generated files *inside* `ruff/`; the
second copies them out to `docs/reference/`. Editing `docs/reference/configuration.md`
by hand is always wrong — edit `ruff/crates/ty_project/src/metadata/options.rs`
and regenerate.

## Windows

The same commands work in PowerShell, with three differences worth knowing
before they cost you an hour.

### 1. Install the prerequisites

```powershell
winget install --id Rustlang.Rustup
winget install --id astral-sh.uv
winget install --id Git.Git
```

**You also need a C compiler.** The dependency graph pulls in `zstd-sys`, which
compiles C via the `cc` crate. `rustup`'s MSVC toolchain does not ship a C
compiler, so without this the build fails partway through with an error naming
`zstd-sys` or `cc`:

```powershell
winget install --id Microsoft.VisualStudio.2022.BuildTools --override "--quiet --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
```

If Visual Studio is already installed, make sure the *Desktop development with
C++* workload is selected.

### 2. Clone to a short path, and enable long paths

The longest tracked path here is 217 characters, and `target/` adds build
artifacts on top of that, so a long clone path can cross Windows' default
260-character limit. If you see missing-file or `Filename too long` errors
during a build, that is the first suspect.

```powershell
# Clone somewhere short: C:\src\ty-ooo, not C:\Users\you\Documents\repos\forks\ty-ooo
git clone https://github.com/molo-molo/ty-ooo.git C:\src\ty-ooo
cd C:\src\ty-ooo
git config core.longpaths true
```

Enabling long paths in the registry (`HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem` →
`LongPathsEnabled = 1`) helps too, but the clone-side setting is the one you control.

### 3. Line endings are already handled

`.gitattributes` sets `* text=auto eol=lf`, so files are stored with LF in the
working tree regardless of `core.autocrlf`. Do not "fix" this by converting the
tree; `patches/ooo.patch` is a text diff that must keep LF endings to apply.

The one Windows-specific wrinkle in the tree is
`ruff/crates/ty_python_semantic/resources/corpus/83_jupyter_notebook_ipython_magic.ipynb`,
the only symlink. Without `core.symlinks=true` (which needs Developer Mode or
admin rights) it is checked out as a small text file containing its target path.
That is harmless: the corpus test globs `**/*.py`, so the `.ipynb` is never
read. Do not replace it or convert it.

### Building on Windows

```powershell
cd C:\src\ty-ooo\ruff
cargo build --release --bin ty     # -> target\release\ty.exe
```

The MSVC build statically links the C runtime via `ruff/.cargo/config.toml`
(`-C target-feature=+crt-static`), so `ty.exe` needs no Visual C++ redistributable.
The release workflow verifies this with `llvm-readobj --coff-imports`; if you
change linker flags, keep it that way.

The shell scripts are POSIX `sh` and will not run in PowerShell. Use Git Bash
(installed with Git) for:

```bash
./scripts/autogenerate_files.sh
```

`scripts/build_ty_pgo.py` is pure Python and does work in PowerShell — it
selects `Scripts/python.exe` over `bin/python` on Windows.

### Installing a built wheel

```powershell
cd C:\src\ty-ooo
uv build --build
pip install --force-reinstall dist\ty-*.whl --pre
ty --help
python -m ty --help
```

## Verifying a rebuild

Before calling a build good, run these checks. They are the same ones CI runs,
so a green local run means CI will be green.

```shell
cd ruff
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test                                          # unit + mdtest + snapshot tests
cargo dev generate-all --mode check                 # generated files are in sync
```

```shell
# from the repository root
./scripts/autogenerate_files.sh
git status --porcelain      # must be empty
```

The mdtest suite is the one that actually tests the fork's behaviour. To run a
single file:

```shell
cd ruff
cargo test -p ty_python_semantic --test mdtest -- allowed_assignments
```

To regenerate inline snapshots when you have deliberately changed behaviour:

```shell
MDTEST_UPDATE_SNAPSHOTS=1 cargo test -p ty_python_semantic --test mdtest -- allowed_assignments
```

To check that the vendored tree is still exactly *upstream + patch*, see
[`VENDORED.md`](./VENDORED.md). The quick form needs no upstream objects:

```shell
git apply -p1 --reverse --directory=ruff --check patches/ooo.patch && echo OK
```

## Changing the fork's code

`patches/ooo.patch` is the reviewable record of everything this fork adds to
the vendored tree. It must stay accurate, or the next sync silently drops your
change. Regenerate it after **any** edit under `ruff/`, including edits to
generated files:

```shell
# 1. Recover the unpatched base tree, recording it in a throwaway index.
git apply -p1 --reverse --directory=ruff patches/ooo.patch
GIT_INDEX_FILE=.base-index git add -A ruff

# 2. Put the fork's change back, then apply your own edits to ruff/ ...
git apply -p1 --directory=ruff patches/ooo.patch
#    (edit, add, or delete files under ruff/ here)
GIT_INDEX_FILE=.base-index git add -N ruff   # -N makes new files visible to the diff

# 3. Write the new record: base -> current worktree.
GIT_INDEX_FILE=.base-index git diff --text --relative=ruff > patches/ooo.patch
rm -f .base-index
```

`--text` is required, not cosmetic: `ruff/.gitattributes` marks `ty.schema.json`
as `-diff`, and without `--text` git emits a binary hunk that a fresh clone
cannot apply.

Then regenerate the artifacts your change affects, and commit `ruff/` and
`patches/ooo.patch` together:

```shell
cd ruff && cargo dev generate-all && cd ..
./scripts/autogenerate_files.sh
```

If step 1 of the recipe fails, the worktree no longer matches
*upstream + recorded patch* — someone edited `ruff/` without refreshing the
patch. Recover with `git checkout main -- ruff` and redo the change.

## Troubleshooting

**`could not find Cargo.toml`** — you ran cargo at the repo root. `cd ruff`.

**Build fails naming `zstd-sys`, `cc`, or `linker not found`** — no C compiler.
On Windows, install the Visual Studio Build Tools (see above); on Linux/macOS,
`build-essential` / Xcode command line tools.

**`Filename too long` or missing-file errors on Windows** — clone to a shorter
path and `git config core.longpaths true`.

**`maturin build` produced `ruff-*.whl`, not `ty-*.whl`** — you ran it in `ruff/`.
Use `uv build --build` at the repository root.

**`ty --version` prints `unknown` or `ruff/v...`** — the build ran outside this
checkout, so `build.rs` could not find the root `dist-workspace.toml` and fell
back to the nearest Git tag.

**A generated file is out of date** (`ty.schema.json changed, please run cargo dev generate-all`) — run `cargo dev generate-all` in `ruff/`, then
`./scripts/autogenerate_files.sh` at the root.

**`git apply` says `patch does not apply`** — the worktree diverged from the
recorded patch. Confirm with
`git apply -p1 --reverse --directory=ruff --check patches/ooo.patch`; if it
fails, `git checkout main -- ruff` and re-apply your change.

**`cargo build --release` takes a very long time** — the release profile uses
fat LTO with 16 codegen units, which is tuned for shipping rather than
iterating. Use the default debug profile while working, or `--profile profiling`
when benchmarking, since that keeps debug info and skips fat LTO.

## Building a release-quality binary with PGO

The release builds use profile-guided optimisation trained on pinned ecosystem
projects. Run the training pass from the repository root (the script locates
`ruff/` itself), then build with the merged profile:

```shell
(cd ruff && rustup component add llvm-tools-preview)

python scripts/build_ty_pgo.py --train-only

cd ruff
RUSTFLAGS="-Cprofile-use=$PWD/target/ty-pgo/ty.profdata \
-Cllvm-args=--profile-summary-hot-count=$(cat target/ty-pgo/ty.profile-hot-count)" \
  cargo build --release --bin ty
```

Training needs network access (it clones the pinned ecosystem projects) and
takes a while. It writes `ruff/target/ty-pgo/ty.profdata` and
`ty.profile-hot-count`, both of which the release workflow feeds back through
`RUSTFLAGS`. Drop `--train-only` for a one-shot debug validation of the whole
pipeline (`python scripts/build_ty_pgo.py --debug`).
