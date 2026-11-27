# FFmpeg source

The application uses unmodified **FFmpeg 9.0.2** (`release/9.0`, commit `d838f9f9aeb0e09b4d068e2af20a46a12640696f` / `n9.0.2-57-gd838f9f9ae`) under the
[GNU Lesser General Public License, version 2.1 or later](COPYING.LGPLv2.1).

This repository provides the complete corresponding FFmpeg source archive,
the license text, the component configuration, the exported symbols list,
and the build script used for the application's FFmpeg shared libraries.

## Source

- Upstream project: <https://ffmpeg.org/>
- Release: FFmpeg 9.0.2 (`release/9.0`, `d838f9f9aeb0e09b4d068e2af20a46a12640696f`)
- Unmodified source: [`ffmpeg-git.zip`](ffmpeg-git.zip)
- License text: [`COPYING.LGPLv2.1`](COPYING.LGPLv2.1)
- Component configuration: [`ffmpeg-components-android.conf`](ffmpeg-components-android.conf)
- Exported symbols allowlist: [`symbols.txt`](symbols.txt)
- Build script: [`build-ffmpeg-android.sh`](build-ffmpeg-android.sh)
- Local FFmpeg changes: none

## Rebuilding

The script builds FFmpeg out-of-tree as separate shared libraries for the Android target (`arm64-v8a`, API 33)
used by the application.

Install Android NDK 30 (e.g. `30.0.16248370`, which provides the Vulkan headers in its sysroot), extract the source archive, and run the build script:

```sh
# Unpack the source archive
unzip ffmpeg-git.zip -d .

# Build for Android (arm64-v8a, API 33)
export ANDROID_NDK_HOME=/path/to/android-ndk
./build-ffmpeg-android.sh \
    --source-dir ./ffmpeg-git \
    --ndk "$ANDROID_NDK_HOME" \
    --symbols-file ./symbols.txt
```

`build-ffmpeg-android.sh` loads `./ffmpeg-components-android.conf` by default (pass `--config PATH` to override).
To build without symbol stripping (exporting all symbols), omit `--symbols-file ./symbols.txt`.

Build products are written to `output/android/` (`lib/`, `include/`, and `lib/pkgconfig/`).

## Linking and Relinking

The application links to these FFmpeg libraries dynamically and includes them as
separate files in the distributed application package.

An interface-compatible FFmpeg build produced by these scripts can replace the
corresponding packaged FFmpeg shared libraries. Mobile application packages
must be signed again after any such replacement.

FFmpeg is a trademark.
This project is not affiliated with or endorsed by the FFmpeg project.
