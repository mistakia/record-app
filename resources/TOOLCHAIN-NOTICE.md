# Bundled tools

Record runs two command-line programs to import audio files, `ffmpeg` and `fpcalc`, and one for the "Masked through Tor" network privacy setting, `tor`. They are separate executables in `Record.app/Contents/Resources/bin`. Record starts them as their own processes and does not link them into itself.

## ffmpeg 9.1

This software uses code of [FFmpeg](https://ffmpeg.org), licensed under the [GNU Lesser General Public License (LGPL) version 2.1 or later](FFmpeg-COPYING.LGPLv2.1). FFmpeg is a trademark of Fabrice Bellard, originator of the FFmpeg project.

- The binary was built from the unmodified release tarball <https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz> (SHA-256 `1a4d394ae63d190a526cd052eb4415c156b5c5e2df37efab41a7de0b8fde2433`, signed by FFmpeg's release key `FCF9 86EA 15E6 E293 A564 4F10 B432 2F04 D676 58D8`, which the build verifies).
- It was configured with `--disable-gpl --disable-nonfree --disable-version3`, so no GPL or non-free component is included.
- The complete configure line is in `cli/build-toolchain.sh` in the Record app repository, at the commit this release was built from. `ffmpeg -buildconf` also prints it.

## fpcalc 1.6.2 (Chromaprint)

`fpcalc` is the unmodified universal release binary of [Chromaprint](https://acoustid.org/chromaprint) 1.6.2, <https://github.com/acoustid/chromaprint/releases/download/v1.6.2/chromaprint-fpcalc-1.6.2-macos-universal.tar.gz> (SHA-256 `53d9368f96017fb288d74f6ed4d928f7bbbfb2ff81e69b4ef67b6ceeb217d9b2`).

- Chromaprint's own code is under the MIT license.
- The binary statically includes FFmpeg 8.0's libavcodec, libavformat, libavutil, and libswresample, under the LGPL 2.1 or later. As a whole it is therefore under the LGPL 2.1. See [Chromaprint-LICENSE.md](Chromaprint-LICENSE.md).
- Chromaprint source: <https://github.com/acoustid/chromaprint/releases/download/v1.6.2/chromaprint-1.6.2.tar.gz> (SHA-256 `d54ada62c16b2db396d3251ec54fc7a58909c163131a1cfcf7fa6407dbc14360`). Its release build script, `package/build.sh`, links FFmpeg 8.0 as built by `acoustid/ffmpeg-build` at tag `v8.0-1` (commit `ed1fc8487f6ff07dce1d077ab8984f613ff02db0`). That repository's `common.sh` and `build-macos.sh` hold the FFmpeg configure line.
- FFmpeg 8.0 source: <https://ffmpeg.org/releases/ffmpeg-8.0.tar.xz> (SHA-256 `b2751fccb6cc4c77708113cd78b561059b6fa904b24162fa0be2d60273d27b8e`, signed by FFmpeg's release key `FCF9 86EA 15E6 E293 A564 4F10 B432 2F04 D676 58D8`). `ffmpeg-build` downloads the same release as `ffmpeg-8.0.tar.gz`.

## Tor 0.4.9.13

`tor` and `libevent-2.1.7.dylib` are the unmodified binaries of the Tor Project's expert bundle 15.0.24 for macOS, the arm64 and x86_64 builds merged into one universal file each and given an ad-hoc code signature. The bundles are <https://archive.torproject.org/tor-package-archive/torbrowser/15.0.24/tor-expert-bundle-macos-aarch64-15.0.24.tar.gz> (SHA-256 `d47afd04b6c751129978390ad003d74ac8b88adfbb939350f0f89999e6570644`) and <https://archive.torproject.org/tor-package-archive/torbrowser/15.0.24/tor-expert-bundle-macos-x86_64-15.0.24.tar.gz> (SHA-256 `8acb0b590f6be34084dcb6d84009ac0c61cc7c5261b7a19d2ab94845aa9bd5b6`), signed by the Tor Browser Developers key `EF6E 286D DA85 EA2A 4BA7 DE68 4E2C 6E87 9329 8290`, which the build verifies.

- Tor is under the 3-clause BSD license. See [Tor-LICENSE.txt](Tor-LICENSE.txt), which also lists the licenses of the components Tor uses.
- libevent is under the 3-clause BSD license. See [libevent-LICENSE.txt](libevent-LICENSE.txt).
- Record starts Tor only while the network privacy setting is Masked through Tor.

## Source offer

You can get the complete corresponding source code of both programs from the links above. For three years after we distribute this version of Record, we will also provide a copy on request. It costs no more than the cost of physically performing the distribution. Ask at: <chunk.bull.motor@usecloaked.com>.

You may replace either program with your own build of the same version, for example to change it, by putting it in place of the file in `Resources/bin`. Record's ingest accepts only these exact versions.

## Maintainer notes

These notes are for whoever builds Record. They are not part of the notice above.

- Follow-up: build fpcalc 1.6.2 from source against our own LGPL FFmpeg in `cli/build-toolchain.sh`, as is already done for ffmpeg 9.1. The universal release binary is used until then.
