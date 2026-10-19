# Installation and First Launch

## Getting a Binary

The recommended way to install Imza is a pre-built binary from the
[releases page](https://github.com/umutsevdi/imza/releases/latest). Artifacts
are named `imza-<version>-<os>-<arch>.<ext>` and ship as native packages.

- **macOS (Apple Silicon)**: `brew install umutsevdi/imza/imza`, or
  download the `.pkg`. Downloaded packages are unsigned; right-click →
  **Open** on first launch to bypass Gatekeeper.
- **Debian/Ubuntu**: `sudo apt install ./imza-<version>-linux-x64.deb`
- **Fedora/RHEL**: `sudo dnf install ./imza-<version>-linux-x64.rpm`
- **Windows**: run the installer.

![Windows Installer](images/installer.png)

## Building From Source

Requires a C++23 compiler, CMake 3.31 or newer, Python 3.10 or newer,
libcurl. On Linux additionally requires libsecret development headers
(`libsecret-1-dev` on Debian/Ubuntu, `libsecret-devel` on Fedora/RHEL).

```sh
git clone https://github.com/umutsevdi/imza
cd imza
git submodule update --init --recursive
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cpack --config build/CPackConfig.cmake -G DEB -B build   # Debian/Ubuntu
sudo apt install build/imza-*.deb
```

On Linux the generator is `DEB;RPM`. Build only the one you need as above;
the RPM path requires `rpmbuild`. On macOS use `-G productbuild` for a
`.pkg`.

Packages install under the configured prefix, which defaults to `/usr/local`.
To use another prefix:

```sh
cmake -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=/your/prefix
```

If you prefer not to install a package, the built binary is available at:
```text
./build/release/imza
```


## First Launch

Run `imza` inside a project directory:

```sh
cd ~/Source/my-project
imza
# or simply
imza ~/Source/my-project
```

On first launch there is no provider configured, so the **Connections**
modal opens automatically:

![First launch: connections modal](images/first-launch.png)

Add a provider and pick a model (see
[Connecting a model](02_Connecting-a-Model)); after that you land in the
chat with a fresh session in **Plan** mode. Sessions are saved
automatically when you exit.

## Updates

Installed builds check for a newer compatible release in the background at
most once a day. When one is found, a notice appears in the side panel and
at startup. Checks never install anything on their own. To download and
install the update:

```sh
imza --update
```

This detects your OS and package manager, downloads the matching native
installer, and launches it.

`imza --help` lists every command-line option.
