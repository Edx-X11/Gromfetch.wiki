# Releases and CI

## Workflows

| Workflow | Runs on | What it does |
|---|---|---|
| **Build (Linux + Windows)** (`build.yml`) | every push to `main`, every pull request, every published release | Builds the static Linux binary and the Windows `.exe`; on Windows it runs gromfetch, checks the output, then runs the **installer and uninstaller** and checks both worked |
| **CMake on a single platform** | push / pull request | CMake build + `ctest` on Ubuntu |
| **C/C++ CI** (`c-cpp.yml`) | push / pull request (when enabled) | Strict-warnings build, AddressSanitizer + UBSan run, output checks |

## Making a release

1. Go to [Releases → Draft a new release](https://github.com/Edx-X11/Gromfetch/releases/new)
2. Create a tag, e.g. `gromfetchv1.2`, on `main`
3. Write the notes and click **Publish release**

The **Build (Linux + Windows)** workflow then attaches these automatically, in about 3 minutes:

| File | For |
|---|---|
| `gromfetch-windows-x86_64.zip` | the one-click installer (exe + `install.cmd` + `uninstall.cmd`) |
| `gromfetch-windows-x86_64.exe` | the program on its own; also what the one-line installer downloads |
| `install.ps1` | the PowerShell one-liner |
| `gromfetch-linux-x86_64.tar.gz` | the static Linux binary |

The file names don't include the version, so `releases/latest/download/...` links (used in the README and installer) always point to the newest release.

### Adding builds to an existing release

Actions → **Build (Linux + Windows)** → **Run workflow** → enter the release's tag → **Run workflow**.

## Versions

| Version | Highlights |
|---|---|
| **v1.1** | CPU line fixed (no longer repeats per thread), distro name, cores + threads, every GPU, uptime in days, CMake 4 support, native Windows build with one-click Windows Terminal installer, automatic release builds |
| **v1** | first release |
