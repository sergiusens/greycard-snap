# greycard snap

Snap packaging for [greycard](https://github.com/jessolmstead/greycard), a RAW
photo editor built for accurate color reproduction and non-destructive
processing. It develops on the GPU through Vulkan, and offers learned
denoising, subject and object masks, and fill.

This repository holds only the packaging. The application source is pulled
from upstream at build time, and the snap's version is the upstream workspace
version plus the commit, e.g. `0.14.0+git0f3e037`.

## Building

```sh
snapcraft pack
```

The snap uses `core26` and builds for `amd64` and `arm64`. The build:

- compiles `greycard-ui` and `greycard-cli` with the Rust plugin;
- prefetches the pinned `dnglab` commit shallowly, since GitHub tends to cut
  off a full clone;
- downloads the published ONNX Runtime static build (with retries and hash
  checking) and links `libonnxruntime.so`, which enables the AI features
  (CPU only on arm64);
- installs the desktop file, icon and MIME type.

## Installing a local build

```sh
sudo snap install --dangerous greycard_*.snap
```

## Running

| Command        | What it runs        |
| -------------- | ------------------- |
| `greycard`     | The editor UI       |
| `greycard.cli` | The command-line tool |

Models are downloaded the first time a feature needs them. To get a newer
lens database than the one shipped in the snap:

```sh
greycard.cli lenses --fetch
```

## Confinement

The snap is strictly confined and uses the `gnome` extension, which also
supplies the GPU drivers. It connects these interfaces:

- `opengl`: GPU access
- `home`, `removable-media`: reading and writing photos
- `network`, `network-status`: update checks, model and lens database downloads

File dialogs go through the xdg-desktop-portal.

## License

greycard is licensed under GPL-3.0-or-later.
