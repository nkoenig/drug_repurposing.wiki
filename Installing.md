# Installing

## Download a release

Go to the [Releases page](https://github.com/nkoenig/drug_repurposing/releases) and download the archive for your system. Each archive holds both programs, an install script and a short readme.

### Linux

Needs a 64-bit Intel/AMD system with glibc 2.39 or newer (Ubuntu 24.04 or later, for example).

```
tar -xzf drug-repurposing-X.Y.Z-linux-x86_64.tar.gz
cd drug-repurposing-X.Y.Z-linux-x86_64
./install-dr-console.sh
```

This copies `dr` and `dr-console` to `~/.local/bin` and adds **Evidence Console** to your applications menu. It needs no administrator rights. If the script says `~/.local/bin` is not on your `PATH`, add it, or start the programs by their full path.

### Windows

1. Unzip `drug-repurposing-X.Y.Z-windows-x86_64.zip`.
2. Open PowerShell in the unzipped folder and run:

   ```
   powershell -ExecutionPolicy Bypass -File .\install-dr-console.ps1
   ```

This copies both programs to `%LOCALAPPDATA%\Programs\Evidence Console` and adds desktop and Start-menu shortcuts. It needs no administrator rights.

**The first launch shows "Windows protected your PC".** The programs are not code-signed. Choose **More info**, then **Run anyway**.

The script prints where `dr.exe` went. That folder is not put on your `PATH`.

### Without installing

Both programs run straight from the unpacked folder.

### Checking a download

Each release lists a `SHA256SUMS` file.

- Linux: `sha256sum -c --ignore-missing SHA256SUMS`
- Windows: `Get-FileHash <file> -Algorithm SHA256`, and compare with the line in `SHA256SUMS`.

## Which version do I have?

- `dr --version` in a terminal.
- The Evidence Console shows it in its window title.

Every recorded run also stores the version that made it.

## Optional extras

The tool runs without any of these. Each switches on one feature, and a run always says when a feature was unavailable.

| Extra | What it switches on | How to get it |
|---|---|---|
| **Claude Code**, signed in | A model reading papers: the literature survey, and the **Papers** and **Models** screens | Install Claude Code, then sign in from the console's **Models** screen. The Codex CLI also works |
| **poppler-utils** (`pdftotext`, `pdftoppm`) | Reading PDF copies of papers and their figures | `sudo apt install poppler-utils` on Debian or Ubuntu |
| **Foldseek** | Comparing protein structures, one of the seven ways related genes are scored | <https://github.com/steineggerlab/foldseek> |
| **Data files** | Several scoring inputs and the approval check outside the US | See [[Data files]] |

## Building from source

For developers. See the repository's `README.md`.
