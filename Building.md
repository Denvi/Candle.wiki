Candle is a Qt 5 application built with CMake. Dependencies: Qt5 (core/widgets/gui, serialport, script, websockets, multimedia, help) and SQLite (via vcpkg on Windows/macOS); SSE2-capable x86 or ARM CPU.

Prebuilt binaries: [Releases](https://github.com/Denvi/Candle/releases) · [Nightly](https://github.com/Denvi/Candle/releases/tag/nightly). CI definitions live in `.github/workflows/` (release + nightly for Windows and macOS).

## Windows

Requires [CMake](https://cmake.org) and [vcpkg](https://github.com/microsoft/vcpkg).

```bat
git clone https://github.com/microsoft/vcpkg.git
vcpkg\bootstrap-vcpkg.bat

git clone https://github.com/Denvi/Candle.git
cd Candle
set CMAKE_TOOLCHAIN_FILE={PATH_TO_VCPKG}\scripts\buildsystems\vcpkg.cmake

vcpkg install
mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX="%CD%\Candle"
cmake --build . --config Release
cmake --install .
```

The executable and a deployment-ready bundle appear in `build\Candle`.

## Linux (Ubuntu, Fedora, Raspberry Pi OS)

Ubuntu / Raspberry Pi OS (Trixie):

```sh
sudo apt update
sudo apt install cmake build-essential qtbase5-dev libqt5serialport5-dev \
    qtscript5-dev qttools5-dev libqt5websockets5-dev qtmultimedia5-dev
```

Fedora:

```sh
sudo dnf group install development-tools
sudo dnf install cmake qt5-qtbase-devel qt5-qtserialport-devel qt5-qtscript-devel \
    qt5-qttools-static qt5-qttools-devel qt5-qtwebsockets-devel qt5-qtmultimedia-devel
```

Then:

```sh
git clone https://github.com/Denvi/Candle.git
cd Candle
mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=~/programs/Candle
cmake --build . --config Release
cmake --install .
```

## macOS

Qt 5's OpenGL configuration needs the legacy AGL headers, so use **Xcode 16.4 with the macOS 15 SDK** (not the newest SDK):

```sh
export DEVELOPER_DIR=/Applications/Xcode_16.4.app/Contents/Developer
brew install cmake ninja automake autoconf-archive pkgconf
git clone https://github.com/microsoft/vcpkg.git "$HOME/vcpkg"
"$HOME/vcpkg/bootstrap-vcpkg.sh" -disableMetrics
git clone https://github.com/Denvi/Candle.git
cd Candle
cmake --preset osx-arm64-release
cmake --build --preset osx-arm64-release --parallel 4
cmake --install build-arm64 --config Release
```

Package the app bundle with `macdeployqt` and ad-hoc sign it as shown in [`readme.md`](https://github.com/Denvi/Candle#readme) (the full loop is scripted in the *Release / Mac* workflow). CMake 3.28+ is required for the presets; on Intel Macs substitute `x64` for `arm64` in preset, triplet, and build-directory names. If vcpkg lives elsewhere, pass `-DCMAKE_TOOLCHAIN_FILE=$HOME/vcpkg/scripts/buildsystems/vcpkg.cmake`.

The CI produces notarization-free, ad-hoc signed `candle-<version>-macos-{x64,arm64}.dmg` — first launch may need `xattr -d com.apple.quarantine`.