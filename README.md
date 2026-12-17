<div align="center">

<img src="snap/gui/quiet-md.png" alt="Quiet logo" width="128" />

# Quiet

**Local-first notes, boards and tables.**

[![quiet-md](https://snapcraft.io/quiet-md/badge.svg)](https://snapcraft.io/quiet-md)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architecture: amd64](https://img.shields.io/badge/Architecture-amd64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Quiet](https://github.com/s1dashu/quiet-md), a local-first editor for notes, boards and tables.

</div>

---

## Getting Started

<a href="https://snapcraft.io/quiet-md"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install quiet-md
```

Open **Quiet** from your application menu and select a folder in your home directory. Use `quiet-md.cli` for the command line tool.

For notebooks on removable storage, run `sudo snap connect quiet-md:removable-media`.

## Configure

There are no `snap set` options.

## Limitations

- Sign in with email for cloud sync. Google sign-in requires upstream OAuth credentials.
- For Cloudflare setup in the CLI, use `--token-stdin`.
- Application updates are managed by snapd.

## Build

```bash
git clone https://github.com/sidalit/quiet-md-snap.git
cd quiet-md-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/quiet-md-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/s1dashu/quiet-md/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/quiet-md-snap/blob/main/LICENSE).
