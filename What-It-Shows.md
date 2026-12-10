# What It Shows

| Line | Example | Linux | Windows |
|---|---|---|---|
| **OS** | `Arch Linux x86_64` · `Windows 11 Pro 24H2 x86_64` | `PRETTY_NAME` in `/etc/os-release` + `uname` | `ProductName` and `DisplayVersion` from the registry + native architecture |
| **Kernel** | `6.18.4-arch1-1` · `NT 10.0.26100` | `uname` | `RtlGetVersion` |
| **Uptime** | `2 days 7 hours 33 minutes` | `/proc/uptime` | `GetTickCount64` |
| **CPU** | `AMD Ryzen 7 7800X3D 8-Core Processor` | first `model name` in `/proc/cpuinfo` | `ProcessorNameString` in the registry |
| **Cores** | `8 (16 threads)` | `cpu cores` + `processor` count in `/proc/cpuinfo` | `GetLogicalProcessorInformationEx` + `GetActiveProcessorCount` |
| **Memory** | `31944 MB` | total physical memory (`sysconf`) | `GlobalMemoryStatusEx` |
| **GPU** | one line per GPU | `lspci` (VGA / 3D / display devices) | DXGI adapters |

## Details

- **Windows 11** still calls itself "Windows 10" in the registry, so gromfetch uses the build number (22000 and up is Windows 11).
- **Windows version numbers:** `GetVersionEx` gives wrong answers to programs without a special manifest, so gromfetch asks `ntdll`'s `RtlGetVersion` instead.
- **Every GPU on Windows:** DXGI lists a laptop's NVIDIA card even when no screen is attached to it. Windows' own *Microsoft Basic Render Driver* is hidden unless it's the only adapter (VMs, servers).
- **CPU without a model name** (some ARM boards): shows `CPU: Unknown` and still counts threads.
- **Memory** is the *total* installed memory, not current usage.

## Options

```bash
gromfetch           # print the info
gromfetch --shell   # Linux/macOS: print a build-and-run script (see [[Building from Source]])
```
