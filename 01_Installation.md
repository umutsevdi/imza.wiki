# Installation and First Launch

## Getting a Binary

Every platform installer is one click away on the
[download section](https://imza.run/#get-started); all artifacts are also
listed on the [releases page](https://github.com/umutsevdi/imza/releases/latest).
Packages follow the `imza-<version>-<os>-<arch>.<ext>` format.

If you're a macOS user, you can install `imza` with Homebrew and keep it updated
with `brew upgrade`:

```sh
brew install umutsevdi/imza/imza
```

The downloaded macOS package is unsigned; right-click → **Open** on first
launch to satisfy Gatekeeper.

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

On first launch there is no provider configured, so the **Settings** modal
opens automatically on the **Connections** tab. If OpenCode or Codex is
installed, the
[migration wizard](02_Connecting-a-Model#migrating-from-opencode-or-codex)
opens first.

![First launch: connections modal](images/first-launch.png)

Add a provider and pick a model (see
[Connecting a model](02_Connecting-a-Model)); after that you land in the
chat with a fresh session in **Plan** mode. Sessions are saved
automatically when you exit.

## Updates

Installed builds check for a newer compatible release in the background at
most once a day. When one is found, a notice appears in the notification
overlay. Checks never install anything on their own; you can change the
frequency in `/settings` (**Preferences** tab) or in `config.json` (see
[Update Checks](11_Configuration#update-checks)). To download and install the
update:

```sh
imza --update
```

This detects your OS and package manager, downloads the matching native
installer, and launches it. On Linux the download runs behind a progress
spinner; the installer then takes over the terminal and may ask for your
sudo password.

`imza --help` lists every command-line option.
