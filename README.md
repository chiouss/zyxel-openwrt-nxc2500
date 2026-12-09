# Zyxel OpenWrt 25.12 overlay: NXC2500

Builds OpenWrt 25.12 for the Zyxel NXC2500 wireless LAN controller. This
branch (`zyxel_nxc2500`) is split from `main`, which builds the Zyxel access
points: the NXC2500 needs kernel options that the OpenWrt release kernel
doesn't have, so its images can't share kernel modules with the release (see
[Image configuration](#image-configuration)). The layout follows TIP
OpenWiFi's [wlan-ap](https://github.com/Telecominfraproject/wlan-ap): a pinned
OpenWrt release, a patch series on top, and per-device profiles.

Current added supported models:
- octeon: NXC2500

## Layout

- `config.yml`: OpenWrt repository and the release tag the patches apply to
- `patches-25.12/`: `git am` series applied on top of that tag
- `profiles/`: one profile per device, plus shared ones (`release`,
  `openwrt-feeds`) that device profiles include
- `build.py`: clones OpenWrt and applies the patches, regenerates them,
  configures the tree for a profile (`feeds.conf`, feeds, `.config`) and
  builds it

## Building

Install the
[OpenWrt build prerequisites](https://openwrt.org/docs/guide-developer/toolchain/install-buildsystem)
plus `python3-yaml`, then:

```sh
./build.py zyxel_nxc2500
```

This clones OpenWrt on the first run (`--clone`) or rebases it afterwards
(`--rebase`), configures the tree for the profile and runs `make download`
and `make`. Arguments after `--` go to the final `make`, for example
`./build.py zyxel_nxc2500 -- V=s`. The rebase drops commits in `openwrt/`
that were not exported with `./build.py --update` (see below).

or step by step:

```sh
./build.py --clone          # --rebase on later runs
./build.py --setup zyxel_nxc2500
make -C openwrt -j$(nproc) download
make -C openwrt -j$(nproc)
```

Images end up in `openwrt/bin/targets/<target>/<subtarget>/`.
`./build.py --list` shows the available profiles, `./build.py --clean`
removes the feeds and `.config` from the tree and `./build.py --help`
lists all actions and options.

## Image configuration

The `release` profile reproduces the configuration of the official OpenWrt
release images, taken from the release's `config.buildinfo` and
`feeds.buildinfo` (for example
<https://downloads.openwrt.org/releases/25.12.6/targets/mediatek/filogic/>):
the same packages (LuCI over HTTPS, package manager, attended sysupgrade),
version settings and all five feeds. The image installs packages from the
official repositories with `apk`.

Kernel modules (`kmod-*`) are the exception. The NXC2500 needs kernel options
the release's octeon kernel doesn't have (`NVMEM_BLOCK`,
`GPIO_GENERIC_PLATFORM`), so its kernel has another vermagic than the release
and the official `kmod-*` packages don't install. Take them from the build
instead: it builds all kernel modules, in
`openwrt/bin/targets/octeon/generic/packages/`.

Options that only add build outputs (SDK, ImageBuilder, toolchain, SBOM,
all target-specific packages) are disabled to save build time.

Attended sysupgrade and `owut` request images for the device from the
upstream sysupgrade server, which doesn't know these devices, so upgrade
by flashing a sysupgrade image from this overlay instead.

## Installing on the NXC2500

OpenWrt keeps the Zyxel partition layout: the kernel goes to partition 5
(after the Zyxel version header in its first sector), the root file system
and the overlay to partition 6. The bootloader, MyZyXEL, MRD and the Zyxel
recovery kernel are not touched.

1. Connect to the serial console (115200 8N1) and enter the debug mode of the
   bootloader during boot.
2. Set the board and server addresses with `ATNA` and `ATNS`, then boot the
   initramfs image from TFTP over port P1:

   ```
   ATZZ tftpboot 0x20000000 openwrt-octeon-generic-zyxel_nxc2500-initramfs-kernel.bin
   ATZZ bootoctlinux 0x20000000 numcores=2
   ```

3. Copy the sysupgrade image to `/tmp` and install it:

   ```sh
   sysupgrade -n /tmp/openwrt-octeon-generic-zyxel_nxc2500-squashfs-sysupgrade.tar
   ```

Later upgrades use the sysupgrade image, from `sysupgrade` or LuCI.

## Changing the patches

`openwrt/` is a normal git checkout with one commit per patch. Edit, amend or
add commits there, then regenerate the series:

```sh
./build.py --update
```

`--rebase` resets `openwrt/` to the pinned tag and re-applies
`patches-25.12/`, dropping any commits that were not exported with
`--update` first.

To move to a newer 25.12 release, change `revision` in `config.yml`, run
`./build.py --rebase`, resolve any conflicts in `openwrt/` and run
`./build.py --update`. Update the feed revisions in
`profiles/openwrt-feeds.yml` to match that release's `feeds.buildinfo`, and
compare `profiles/release.yml` with its `config.buildinfo`, including
`CONFIG_VERSION_REPO`.

## License

`build.py` is derived from wlan-ap's `setup.py` and `gen_config.py` and
stays under its BSD-3-Clause license (see `LICENSE.wlan-ap`). The patches
and packages follow OpenWrt's licensing (GPL-2.0 unless stated otherwise).
