# Tenzro Coder releases

Download [Tenzro Coder](https://coder.tenzro.xyz), the terminal coding agent from Tenzro Labs. See the [installation guide and checksums](https://coder.tenzro.xyz/install) and [release notes](https://github.com/tenzrolabs/tenzro-coder-releases/releases).

## Install

| System | Command |
| --- | --- |
| macOS and Linux | `curl -fsSL https://coder.tenzro.xyz/install.sh \| sh` |
| Windows PowerShell | `irm https://coder.tenzro.xyz/install.ps1 \| iex` |
| Homebrew | `brew install tenzro/tap/tenzro-coder` |

Open a project folder and run `tenzro-coder`. Sign in with your Tenzro account. Use `/rungs` to see your available models or start with `tenzro-coder --keep-inside` to exclude external frontier calls. Run `tenzro-coder doctor` to check the installation.

## Manual downloads

Each [release](https://github.com/tenzrolabs/tenzro-coder-releases/releases/latest) includes SHA-256 files for the downloads. Choose the suffix that matches your computer.

| File suffix | System |
| --- | --- |
| `universal-apple-darwin.dmg` | Mac disk image for Apple silicon and Intel |
| `aarch64-apple-darwin.tar.gz` | Mac with Apple silicon |
| `x86_64-apple-darwin.tar.gz` | Mac with Intel |
| `aarch64-unknown-linux-musl.tar.gz` | Linux ARM64 |
| `x86_64-unknown-linux-musl.tar.gz` | Linux x64 |
| `x86_64-pc-windows-msvc.zip` | Windows x64 |

Compare the download with the digest on the installation page. Use `shasum -a 256 -c <filename>.sha256` on macOS, `sha256sum -c <filename>.sha256` on Linux or `Get-FileHash <filename> -Algorithm SHA256` in PowerShell.

For a manual install, keep `route-verify.mjs` beside the program and add the folder to your PATH. Offline receipt verification requires Node.js 20 or newer. Keep the `tenzro-coder-resources` folder alongside the Windows executable. The Windows build is unsigned. The macOS executables are signed by Praecise LTD and notarized by Apple.

## Support

See the [documentation](https://coder.tenzro.xyz/docs) or open an issue here. Remove credentials, private prompts and workspace data before posting.

## Licence

Apache-2.0
