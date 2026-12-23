# cinnamon-scaling-2x

A Debian package for Cinnamon that doubles text and GTK3, GTK4 and libadwaita window decoration scaling while preserving the native desktop resolution and coordinate space.

Unlike fractional desktop scaling, this approach does not require rendering the entire desktop at a larger resolution and downsampling it.

## Installation

Download the appropriate `.deb` from [GitHub Releases](https://github.com/disafronov/cinnamon-scaling-2x/releases), then install it with:

```sh
sudo apt install ./cinnamon-scaling-2x_*_all.deb
```

Run this command in a directory containing only the intended package. Log out and back in to apply the session environment changes.

## How it works

- Sets the default Cinnamon text scaling factor to 2.0 using a GSettings schema override. Existing user overrides remain effective.
- Generates GTK3 and GTK4 theme overlays for installed system themes, enlarging default window title bars and their control buttons.
- Makes the overlays available through the Cinnamon X11 session environment without modifying the original themes.
- Extends libadwaita window decorations through a GLib resource overlay.
- Regenerates overlays when system themes change through a dpkg trigger.

## Scope and limitations

Designed for Cinnamon on X11, tested on Linux Mint. Wayland support has not been validated. This is not a general-purpose HiDPI solution: application-specific scaling, client-side decorations outside the targeted GTK3 and GTK4 selectors, and applications launched with a different session environment may behave differently.

Theme overlays target the `gtk-3.0` and `gtk-4.0` directories. Version-specific theme directories are not modified. The libadwaita overlay relies on the internal `Adwaita-empty` resource and GLib's `G_RESOURCE_OVERLAYS` mechanism.

If an existing text scaling preference overrides the package default, reset it as your desktop user:

```sh
gsettings reset org.cinnamon.desktop.interface text-scaling-factor
```

## Removal

```sh
sudo apt remove cinnamon-scaling-2x
```

Log out and back in. Generated overlays are removed with the package; existing user settings are not forcibly changed.

## Build from source

On a Debian-based build environment:

```sh
sudo apt install dpkg-dev debhelper
dpkg-buildpackage -b -us -uc
```

The resulting Debian package is created in the parent directory.

Pull requests build downloadable CI artifacts. Published GitHub releases also receive the built Debian packages. Debian prerelease versions use the tilde convention (for example, `1.0.0~rc.1`); GitHub may normalize the asset filename without changing the package version.

## License

Apache License 2.0. See [LICENSE](LICENSE).
