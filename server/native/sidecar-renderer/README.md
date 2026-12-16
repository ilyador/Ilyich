# Immich sidecar renderer

This helper develops an original photo using an external Lightroom XMP sidecar
and streams an RGBA bitmap into Immich's existing preview pipeline. It writes no
image files and does not create library assets. Photos without applicable sidecar
edits remain on Immich's normal preview path.

The renderer pins [Lightcraft 0.23.0 with Ilyich's fixes](https://github.com/ilyador/lightcraft/commit/c9ce89f5bf5531df37aab4149f57fbb6e286db81)
and its [craft-raw decoder](https://github.com/ilyador/craft-libs/commit/109ee72b0cff16b4bfee302f4018ee72d38940f5)
through Cargo. The Lightcraft app is optional. The fixes preserve monochrome
profiles, select the enhanced image in DNGs, and keep the white balance values
Lightroom saved for Auto and named presets. The profile's own table, curve
and other parameters remain unsupported and are reported as `Look`.

## Build and test

Use Rust 1.95 or newer (Docker and CI use 1.98.0), `pkg-config` and
`libraw-dev` version 0.21 or newer on Debian/Ubuntu.

```sh
cargo build --release --locked
cargo test --locked
cargo clippy --locked --all-targets -- -D warnings
cargo fmt --check
```

Custom LibRaw installations can set `LIBRAW_INCLUDE_DIR` to the directory
containing `libraw/libraw.h` and `LIBRAW_LIB_DIR` to the directory containing
`libraw_r.so`. Production uses `pkg-config` and the distribution package.
For a bare `pnpm` server process, set `IMMICH_SIDECAR_RENDERER` to the absolute
path of `target/release/immich-sidecar-renderer`.

## Invocation and response

```sh
immich-sidecar-renderer --version
immich-sidecar-renderer --original PHOTO.NEF --sidecar PHOTO.xmp --colorspace srgb --size 1440
```

`--sidecar` is required. External sidecar settings take precedence over embedded
XMP. `--size` is a positive short-edge size, preserving Immich's `fit: outside`
behavior without upscaling. Omit it for native developed resolution. The source
retains native detail before XMP cropping, including tight crops. Output supports
`srgb` and `p3`: pixels are gamma-encoded in that space for Sharp's existing
profile attachment and encoding.

Stdout contains one JSON line (at most 64 KiB), then exactly
`width * height * 4` interleaved RGBA bytes. A developed header has:

```json
{
  "version": 1,
  "rendererVersion": "immich-sidecar-renderer/0.1.0/adapter/BUILD_HASH/lightcraft/c9ce89f5bf5531df37aab4149f57fbb6e286db81/libraw/0.21.5-Release",
  "status": "developed",
  "width": 2160,
  "height": 1440,
  "channels": 4,
  "colorspace": "srgb",
  "nativeWidth": 6000,
  "nativeHeight": 4000,
  "unmapped": ["CameraProfile", "Look"]
}
```

Metadata-only packets with unchanged source orientation, unsupported-only packets
and `AlreadyApplied` packets return `status: "skipped"`,
`reason: "no-applicable-development"`, and no pixels. Supported neutral controls
(including explicit monochrome-off, zero scalars and identity curves) still render.
Errors exit nonzero without a successful frame, allowing the caller to retain its
last valid cache. Source/XMP fingerprinting and cache publication belong to Immich.

## Source handling and limits

The loader uses Lightcraft's native RAW decoding, camera calibration and tone
preparation. It rejects Lightcraft's embedded-JPEG fallback and instead uses
LibRaw for unsupported RAW variants. A small C++ shim calls
LibRaw's public API and owns its allocation; no decoder implementation is copied.
Camera support follows the decoders and file metadata, without camera-model
branches in this adapter. Only bundled camera profiles are used: the process points
Lightcraft's user profile directory at a path that cannot exist, so the host's
profile directories cannot alter previews. It also ignores the host's
`LIGHTCRAFT_LENSFUN_DIR` setting.
The adapter preserves the calibration returned by Lightcraft's loader; appearance
corrections belong in that dependency rather than Immich.

Enhanced DNG pixels take precedence over retained original CFA data. Corrupt or
unsupported enhanced data fails rather than silently reverting to the noisy
original. Decoder differences, LibRaw's bounded 16-bit processing and source
white-point estimation can still affect appearance. Source dimensions are retained
for noise-reduction and sharpening scale.

Decoded pixels are already source-oriented. An XMP orientation applies only the
required delta. Saved crop corners are converted through Lightcraft's public
geometry APIs before mapping to the target orientation. Rotated local-mask/spot
coordinate fidelity still needs a controlled Lightroom XMP/export fixture; the
adapter does not add an unverified transform.

XMP is limited to 128 MiB, 64 nesting levels and 200,000 XML nodes. Source decoding
is limited to 100 million pixels. Transparent inputs with applicable edits are
rejected because the current pipeline discards alpha. Unsupported adjustments are
reported through `unmapped`, including a profile's own look (`Look`); they are not
claims of Lightroom fidelity. `LIGHTCRAFT_PROFILE=1` enables timing diagnostics
on stderr.

Response diagnostics are bounded to fit the protocol header. If names are too
long or numerous, `AdditionalUnsupportedSettingsOmitted` reports the omission.

Procedural unit/protocol fixtures cover sidecar-only invocation, RAW/native detail,
enhanced DNG selection and corruption, external precedence, grayscale,
monochrome looks, deferred settings, crop/orientation, sizing without upscaling,
colorspaces, malformed XML and transparency. They verify the
integration contract, not Lightroom appearance parity.
