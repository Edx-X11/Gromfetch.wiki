# Contributing

Contributions are welcome! Open an [issue](https://github.com/Edx-X11/Gromfetch/issues) to discuss an idea, or send a pull request.

## How

1. Fork and clone the repo
2. Make your change in `gromfetch.c`. Keep Linux and Windows output identical: Windows code goes in the `#ifdef _WIN32` section, Linux code in the `#else` section.
3. Build and test (see [[Building from Source]])
4. Open a pull request. It's built and tested on Linux **and** Windows automatically, including the installer.

## Style

- C11, no external libraries
- Every line is `Label: value`
- Fail softly: print `Unknown` rather than crash or print errors
- Windows scripts keep CRLF line endings, everything else LF (`.gitattributes` handles it)

## Ideas

- 🎨 ASCII distro logos next to the info
- 📊 Memory used as well as total
- 🖥️ Display resolution, shell, terminal name
- 🌈 Colour output (with a `--no-color` option)
- 🍎 macOS support
- 📦 An AUR package
