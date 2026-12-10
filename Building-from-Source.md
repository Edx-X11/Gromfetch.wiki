# Building from Source

gromfetch is a single C11 file (`gromfetch.c`) with a small `CMakeLists.txt`.

## Linux

Install a compiler, CMake and git:

```bash
sudo pacman -S --needed git cmake gcc pciutils   # Arch
sudo apt install git cmake gcc pciutils          # Ubuntu / Debian
sudo dnf install git cmake gcc pciutils          # Fedora
```

Build:

```bash
git clone https://github.com/Edx-X11/Gromfetch
cd Gromfetch
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/gromfetch
```

Without CMake:

```bash
gcc -O2 -o gromfetch gromfetch.c
```

A static binary, like the release one:

```bash
gcc -std=c11 -D_DEFAULT_SOURCE -O2 -static -s -o gromfetch gromfetch.c
```

### `--shell`

`gromfetch --shell` prints a script that configures, builds and runs gromfetch with CMake:

```bash
./gromfetch --shell > build.sh && sh build.sh
```

## Windows

Install **Visual Studio Build Tools** (C++ workload) and **CMake**, then from a *Developer PowerShell*:

```powershell
git clone https://github.com/Edx-X11/Gromfetch
cd Gromfetch
cmake -B build -A x64
cmake --build build --config Release
.\build\Release\gromfetch.exe
```

The C runtime is linked statically, so the `.exe` runs without the Visual C++ redistributable. It links `dxgi`, `dxguid` and `advapi32`.

## Tests

```bash
ctest --test-dir build              # Linux
ctest --test-dir build -C Release   # Windows
```

The test runs gromfetch and checks it prints the `OS:`, `CPU:` and `Memory:` lines.

For deeper checks on Linux:

```bash
gcc -std=c11 -D_DEFAULT_SOURCE -Wall -Wextra -Wpedantic -Werror -o /tmp/g gromfetch.c
gcc -g -fsanitize=address,undefined -o /tmp/g-asan gromfetch.c && /tmp/g-asan
```

## Requirements

| | Minimum |
|---|---|
| CMake | 3.5 (CMake 4 supported) |
| Compiler | any C11 compiler: GCC, Clang, MSVC |
| Windows | 10 or 11 (64-bit) |
