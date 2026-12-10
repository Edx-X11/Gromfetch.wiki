# Windows Terminal

## What the installer changes

Everything is per-user; no admin rights needed.

| | Change | Where |
|---|---|---|
| 1 | Installs `gromfetch.exe` | `%LOCALAPPDATA%\Programs\gromfetch` |
| 2 | Adds it to your PATH | your *user* PATH |
| 3 | Runs gromfetch when a PowerShell tab opens | your PowerShell profile, **only if PowerShell is allowed to run it** (see below) |
| 4 | Adds a **gromfetch** profile with the *Blood Moon* 🌕 colour scheme | a Windows Terminal [fragment](https://learn.microsoft.com/windows/terminal/json-fragment-extensions) in `%LOCALAPPDATA%\Microsoft\Windows Terminal\Fragments\gromfetch`. Your `settings.json` is never edited. |

Running the installer again updates gromfetch and never adds duplicate lines.

## Seeing gromfetch in every new tab

Step 3 depends on PowerShell's **script policy**. On Windows 10 and 11, **Windows PowerShell** starts as `Restricted`, which blocks profile scripts entirely. When the installer finds that, it skips step 3 and tells you, rather than change a security setting for you.

Check yours in a tab:

```powershell
Get-ExecutionPolicy
```

If it says `Restricted`, choose one:

### Option A: make the gromfetch profile your default (no security change)

Windows Terminal → **Settings → Startup → Default profile → gromfetch** → **Save**.

Every new tab is now PowerShell with gromfetch at the top, in Blood Moon colours. It works because the profile runs gromfetch as a command, which the script policy doesn't block.

### Option B: allow your own profile script

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

Then run `install.cmd` again. `RemoteSigned` lets scripts on your PC run, while scripts downloaded from the internet still need a signature. It's the default for PowerShell 7. Whether to change it is your decision; Microsoft explains the options in [about_Execution_Policies](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_execution_policies).

### PowerShell 7

If you have PowerShell 7 (`pwsh`), its default policy already allows profiles, so step 3 works there out of the box. The gromfetch profile also uses PowerShell 7 when it's installed.

### Command Prompt tabs

The installer doesn't hook into `cmd.exe`. Use the gromfetch profile, or type `gromfetch`.

> More Windows gotchas: [[Windows Known Issues]].

## The Blood Moon scheme

The installer also adds the **Blood Moon** colour scheme. Use it for any profile: Settings → *(profile)* → Appearance → Color scheme → **Blood Moon**. It matches the [KDE rice](https://github.com/Edx-X11/E_DX-s-Arch-install-Script/wiki/Blood-Moon-Rice) from E_DX's Arch script.

## Uninstall

Double-click **`uninstall.cmd`** from the zip, or:

```powershell
irm https://github.com/Edx-X11/Gromfetch/releases/latest/download/install.ps1 -OutFile $env:TEMP\gf.ps1
& $env:TEMP\gf.ps1 -Uninstall
```

This removes the program, the PATH entry, the startup lines it added and the Windows Terminal profile. Nothing else in your profile is touched.

## Installer options

```powershell
.\install.ps1              # install
.\install.ps1 -NoProfile   # install, but don't add the startup line
.\install.ps1 -Uninstall   # remove everything
```
