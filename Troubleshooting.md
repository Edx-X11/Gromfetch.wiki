# Troubleshooting

> On Windows? See [[Windows Known Issues]] for the full list.

<details><summary><b>Windows: gromfetch doesn't show when I open a tab</b></summary>

Your PowerShell's script policy is probably `Restricted`, so the installer didn't add the startup line. Fix it without any security change by setting the **gromfetch** profile as your default tab. See [[Windows Terminal]].
</details>

<details><summary><b>Windows: "Windows protected your PC"</b></summary>

The files aren't code-signed, so SmartScreen warns about new downloads. Click **More info → Run anyway** if you trust the release. Every release is built from this repo by [GitHub Actions](https://github.com/Edx-X11/Gromfetch/actions/workflows/build.yml).
</details>

<details><summary><b>Windows: <code>gromfetch</code> isn't recognised</b></summary>

Windows that were open before installing keep the old PATH. Open a **new** Windows Terminal window (not just a new tab in the old one).
</details>

<details><summary><b>Windows: GPU shows "Microsoft Basic Render Driver"</b></summary>

No graphics driver is installed (or you're in a VM). Install your GPU's driver from NVIDIA, AMD or Intel.
</details>

<details><summary><b>Linux: <code>GPU: Unknown</code></b></summary>

Install `pciutils`: `sudo pacman -S pciutils` (Arch), `sudo apt install pciutils` (Ubuntu/Debian).
</details>

<details><summary><b>Linux: the CPU line appears many times</b></summary>

That's gromfetch v1. Update to [v1.1 or newer](https://github.com/Edx-X11/Gromfetch/releases/latest).
</details>

<details><summary><b>CMake: "Compatibility with CMake &lt; 3.5 has been removed"</b></summary>

Also gromfetch v1. Update to v1.1 or newer.
</details>

Still stuck? [Open an issue](https://github.com/Edx-X11/Gromfetch/issues) with your OS and the output of `gromfetch`.
