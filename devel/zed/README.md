# Zed for AROS

[Zed](https://zed.dev) is a code editor written in Rust. This directory builds
version 1.34.0 for AROS/aarch64 with the Rust crosstool (`configure
--enable-rust`) and installs it as `Developer/Zed/Zed` in the contrib
directory. Nothing outside this directory, the core tree and contrib is needed.

`make ports-devel-zed` builds everything; `ports-devel-zed-quick` leaves out
the parts of AROS it depends on. The first build needs network access and
about 8 GB of disk.

## How it is built

* Zed and the four repositories its `Cargo.lock` takes from git and that need
  changes (GPUI, notify, alacritty, async-process) are fetched at fixed commits
  and patched with the diffs here. The GPUI diff adds the AROS backend,
  `crates/gpui_aros`: Intuition windows, OpenGL through EGL, fonts, clipboard.
* The crates.io crates come from the stores in `tools/crosstools/rust/crates`
  and `contrib/development/rust/crates`. The ones only Zed uses, or uses in
  another version, are in `crates/`.
* `cargo fetch` is the one step that needs the network, builds use `--offline`.
* `rustc-wrapper` (generated) turns on two library features for Zed's and
  GPUI's crates: they are stable in Rust 1.100, the crosstool has 1.98.
* `include/endian.h` is for tree-sitter.
* `zed-aros-cc` (generated) links Zed without unused code and symbols. Zed has
  more than 128 MB of code, which is as far as an AArch64 branch reaches:
  `collect-aros` leads the longer ones through jumps. It must be one that does
  (`tools/collect-aros/aarch64.c`), older ones make a file AROS cannot load.

## Running

`Zed [file or directory]`. Settings and caches go to `.config` and `.cache` in
`$HOME`, or beside the program when `HOME` is not set. With software OpenGL Zed
shows a warning at every start; `SetEnv ZED_ALLOW_EMULATED_GPU 1` turns it off.

## Changing the diffs

An edited diff is applied to a fresh source tree by the next build. Diffs are
`git diff --no-renames` or `diff -ruN` against the untouched source, `-p1`.
`Cargo.lock` is part of `zed-94963a084a8d-aros.diff`; it names the versions the
crate stores have, so it must follow when a store moves to another version.

## Known gaps

* Zed starts other programs through Rust's `std::process` (see
  `tools/crosstools/rust/README.md`). It can only stop them with Ctrl-C.
* There are no language servers for AROS to start.
* Git comes from `development/scm/git` in contrib and must be in the command
  path. On a volume without file owners (FAT) git refuses a repository until
  `safe.directory` names it.
* The shell gives no return code for a command it cannot find; the terminal
  reports 10 then. An interactive shell has no exit code.
* SQLite locks the whole database file: nobody else reads it during a write.
* Only tried in QEMU with software OpenGL, not on real hardware.
* Zed's own default settings apply, including telemetry. To turn it off, put
  `"telemetry": { "diagnostics": false, "metrics": false }` in `settings.json`.

## Credits and licences

The AROS port of Zed and GPUI is by John Knipper (jonx). Zed is under the GPL
version 3 or later, GPUI and `gpui_aros` under the Apache License 2.0; the stack
switching code in the `stacker` and `wasmtime-internal-fiber` diffs is under the
MIT licence.
