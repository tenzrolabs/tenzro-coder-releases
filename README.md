# Tenzro Coder releases

Downloads of Tenzro Coder, the coding agent from Tenzro Labs that runs in your terminal. Website and docs: https://coder.tenzro.xyz

## Install

The installers pick the right download, check its checksum and put `tenzro-coder` on your PATH:

| | |
|---|---|
| macOS and Linux | `curl -fsSL https://coder.tenzro.xyz/install.sh \| sh` |
| Windows (PowerShell) | `irm https://coder.tenzro.xyz/install.ps1 \| iex` |
| npm | `npm i -g @tenzrolabs/coder` |
| Homebrew | `brew install tenzro/tap/tenzro-coder` |

Then run `tenzro-coder` in your project folder. The first run signs you in with your tenzro.xyz account in the browser.

## Downloads

Each release has one archive per computer, each with a `.sha256` file:

| File | Computer |
|---|---|
| `tenzro-coder-<version>-aarch64-apple-darwin.tar.gz` | macOS, Apple silicon |
| `tenzro-coder-<version>-x86_64-apple-darwin.tar.gz` | macOS, Intel |
| `tenzro-coder-<version>-aarch64-unknown-linux-musl.tar.gz` | Linux, arm64 |
| `tenzro-coder-<version>-x86_64-unknown-linux-musl.tar.gz` | Linux, x64 |
| `tenzro-coder-<version>-x86_64-pc-windows-msvc.zip` | Windows, x64 |

Each archive holds the `tenzro-coder` program, `README.md` and `LICENSE`. The Linux programs are static and run on any distribution. The macOS programs are signed by Praecise LTD and notarized by Apple.

## Check a download

```
shasum -a 256 -c tenzro-coder-<version>-<target>.tar.gz.sha256
```

On Windows: `Get-FileHash tenzro-coder-<version>-x86_64-pc-windows-msvc.zip` and compare with the `.sha256` file.

## Installing by hand

Unpack the archive and put `tenzro-coder` in a folder on your PATH, such as `~/.local/bin`. `tenzro-coder doctor` checks the install and warns if another copy is earlier on your PATH.

## Issues

Report problems in the issues of this repository. Changelog: https://coder.tenzro.xyz/changelog

## Licence

Apache-2.0
