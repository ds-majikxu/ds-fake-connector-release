# DS Connectors: the fake connectors (releases)

This repository only carries **releases** (no source) of the plugins of the fake connectors for **DS Connectors**, a proof of concept to develop DS Core without a device. Each plugin provides one connector. The plugins are listed by two stores, which read their versions from the releases here.

| Plugin | Connector | Store | Tag of a release |
| - | - | - | - |
| `ds-fake-cadcam` | CAD/CAM Connector (fake) | [DS Official](https://github.com/ds-majikxu/ds-connectors-store-official) | `ds-fake-cadcam-v<version>` |
| `ds-fake-psneo` | PS NEO Connector (fake) | [DS Official](https://github.com/ds-majikxu/ds-connectors-store-official) | `ds-fake-psneo-v<version>` |
| `ds-fake-sidexis-beta` | Sidexis Uploader (fake) | [Beta plugins](https://github.com/ds-majikxu/ds-connectors-store-beta) | `ds-fake-sidexis-beta-v<version>` |

The releases `ds-fake-official-v*` and `ds-fake-partner-v1.0.0` are of the earlier plugins `ds-fake-official` (two connectors) and `ds-fake-partner`. No store lists them any more.

## What a release has

For each platform (`darwin-amd64`, `darwin-arm64`, `linux-amd64`, `linux-arm64`, `windows-amd64`, `windows-arm64`):

- `<id>_<version>_<platform>.zip`: the plugin (`plugin.toml` and the program in `bin/`);
- `<id>_<version>_<platform>.zip.sig`: its detached Ed25519 signature.

DS Connectors installs a package only if the signature is by a key that the service trusts; what this page, the tags and the file names say decides only what is offered. A draft or a prerelease is not offered.

## Using a plugin

1. Add a store in DS Connectors (**Plugins > Discover > Add store**), see the stores above.
2. Open the plugin, choose a version, **Install**.
3. **Add Connectors** now offers the connectors of the plugin.

## Making a release

The files are made by `components/ds-fake-connector/scripts/release-assets.mjs` of the source repository and published by hand with `gh release create`.
