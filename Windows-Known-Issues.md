# Windows Known Issues

Things that can catch you out on Windows, and what to do about each. Most are about Windows security defaults rather than bugs in gromfetch.

| Issue | Status |
|---|---|
| [gromfetch doesn't show when a tab opens](#gromfetch-doesnt-show-when-a-tab-opens) | By design, two fixes |
| ["Windows protected your PC" / antivirus warning](#windows-protected-your-pc--antivirus-warning) | Files aren't code-signed |
| [`gromfetch` isn't recognised after installing](#gromfetch-isnt-recognised-after-installing) | Open a new window |
| [Command Prompt tabs don't show it](#command-prompt-tabs-dont-show-it) | Not supported |
| [Installed PowerShell 7 later and it doesn't show there](#installed-powershell-7-later-and-it-doesnt-show-there) | Re-run the installer |
| [GPU shows "Microsoft Basic Render Driver"](#gpu-shows-microsoft-basic-render-driver) | No GPU driver, or a VM |
| [Work or school PC: installer fails or is blocked](#work-or-school-pc-installer-fails-or-is-blocked) | Managed by your IT policy |
| [Older Windows 10: no version number on the OS line](#older-windows-10-no-version-number-on-the-os-line) | Cosmetic |
| [Windows on ARM](#windows-on-arm) | Runs under emulation |
| [`--shell` doesn't work](#--shell-doesnt-work) | Linux only |
| [Memory shows total, not used](#memory-shows-total-not-used) | Same on Linux |

---

## gromfetch doesn't show when a tab opens

**Why:** Windows PowerShell's script policy is `Restricted` by default on Windows 10 and 11, which blocks *all* profile scripts. The installer finds that and skips the startup line rather than change a security setting for you. It prints a "skipped" message when it does.

**Check:** in a tab, run `Get-ExecutionPolicy`. If it says `Restricted` (or `AllSigned`), this is the cause.

**Fix A (no security change):** Windows Terminal → **Settings → Startup → Default profile → gromfetch** → **Save**. Every new tab is then PowerShell with gromfetch at the top, in Blood Moon colours. The profile runs gromfetch as a command, which the policy doesn't block.

**Fix B (your call):** allow your own scripts, then run `install.cmd` again:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

`RemoteSigned` lets scripts on your PC run, while scripts downloaded from the internet still need a signature. It's PowerShell 7's default. Microsoft explains the options in [about_Execution_Policies](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_execution_policies).

## "Windows protected your PC" / antivirus warning

**Why:** the `.exe` and scripts aren't code-signed (a signing certificate costs money every year), so SmartScreen warns about any new download. Some antivirus tools also flag small unsigned programs by reputation alone.

**Fix:** click **More info → Run anyway** if you trust the release. Every release is built from this repo's source by [GitHub Actions](https://github.com/Edx-X11/Gromfetch/actions/workflows/build.yml), so you can see exactly what went into it. Or [build it yourself](Building-from-Source).

## `gromfetch` isn't recognised after installing

**Why:** programs that were already open keep the PATH they started with. A new tab inside an already-open Windows Terminal window counts as already open.

**Fix:** close Windows Terminal completely and open it again. Signing out and back in also works.

## Command Prompt tabs don't show it

**Why:** the installer only adds the startup line to PowerShell. Command Prompt has no profile script, and the only way to hook it changes a registry setting that affects every `cmd.exe`, including the ones other programs start in the background.

**Fix:** use the **gromfetch** profile (or make it your default, see above), or type `gromfetch`.

## Installed PowerShell 7 later and it doesn't show there

**Why:** PowerShell 7 and Windows PowerShell have separate profiles. The installer only sets up the versions it finds when it runs.

**Fix:** run `install.cmd` again. It adds PowerShell 7 and won't duplicate anything.

## GPU shows "Microsoft Basic Render Driver"

**Why:** that's Windows' built-in software renderer. gromfetch only shows it when there's no real GPU to report: no graphics driver installed, a virtual machine, or a server.

**Fix:** install your graphics driver from NVIDIA, AMD or Intel. In a VM this is expected.

## Work or school PC: installer fails or is blocked

**Why:** managed PCs can enforce a script policy through Group Policy, which overrides `install.cmd`'s one-run bypass. They can also block adding to PATH, or stop programs running from `%LOCALAPPDATA%`.

**Fix:** download `gromfetch-windows-x86_64.exe` on its own and run it from a terminal. If that's blocked too, ask your IT team. Don't try to work around a managed policy.

## Older Windows 10: no version number on the OS line

**Why:** the version label (like `22H2`) comes from a registry value that Windows 10 versions before 20H2 don't have. You'll see `OS: Windows 10 Pro x86_64` without it.

**Fix:** nothing needed. Windows 10 is out of mainstream support, so updating is a good idea anyway.

## Windows on ARM

**Why:** releases only include an x86-64 `.exe`. Windows 11 on ARM runs it through its built-in emulation. The OS line still shows `arm64`, because gromfetch reports the real hardware.

**Fix:** works as is. For a native ARM build, see [Building from Source](Building-from-Source) and use `cmake -B build -A ARM64`.

## `--shell` doesn't work

**Why:** `gromfetch --shell` prints a Linux/macOS shell script, so on Windows it explains that and exits.

**Fix:** see [Building from Source](Building-from-Source) for the Windows build steps.

## Memory shows total, not used

**Why:** gromfetch shows installed memory on every platform. Graphics card memory (VRAM) isn't shown.

**Fix:** none yet. It's on the [ideas list](Contributing).

---

Found something else? [Open an issue](https://github.com/Edx-X11/Gromfetch/issues) with your Windows version (`winver`) and the output of `gromfetch`.
