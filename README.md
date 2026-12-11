# Zyxel OpenWrt 25.12 overlay: NXC2500

Builds OpenWrt 25.12 for the Zyxel NXC2500 wireless LAN controller. This
repository is split from [zyxel-openwrt](https://github.com/chiouss/zyxel-openwrt),
which builds the Zyxel access points: the NXC2500 needs kernel options that
the OpenWrt release kernel doesn't have, so its images can't use the release's
kernel modules and get their own (see [Kernel modules](#kernel-modules)).
Images are on the [releases](https://github.com/chiouss/zyxel-openwrt-nxc2500/releases)
and the [download page](https://chiouss.github.io/zyxel-openwrt-nxc2500/), built once a day when
`main` changed the images; run the Publish workflow by hand for a release
sooner. The layout follows TIP
OpenWiFi's [wlan-ap](https://github.com/Telecominfraproject/wlan-ap): a pinned
OpenWrt release, a patch series on top, and per-device profiles.

Current added supported models:
- octeon: NXC2500

## Layout

- `config.yml`: OpenWrt repository and the release tag the patches apply to
- `patches-25.12/`: `git am` series applied on top of that tag
- `profiles/`: one profile per device, plus shared ones (`release`,
  `openwrt-feeds`) that device profiles include
- `keys/`: the public key of the kernel module repository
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

Kernel modules (`kmod-*`) are the exception, see below.

Options that only add build outputs (SDK, ImageBuilder, toolchain, SBOM,
all target-specific packages) are disabled to save build time.

Attended sysupgrade and `owut` request images for the device from the
upstream sysupgrade server, which doesn't know these devices, so upgrade
by flashing a sysupgrade image from this overlay instead.

## Kernel modules

The NXC2500 needs kernel options the release's octeon kernel doesn't have
(`NVMEM_BLOCK`, `GPIO_GENERIC_PLATFORM`), so its kernel has another vermagic
than the release and the official `kmod-*` packages don't install. The
images take them from this repository instead: the profile sets
`CONFIG_VERSION_KMODS_REPO` (added by
`patches-25.12/0004-base-files-add-a-separate-kernel-module-repository.patch`)
to the GitHub Pages site, so the kmods line of
`/etc/apk/repositories.d/distfeeds.list` is

```
https://chiouss.github.io/zyxel-openwrt-nxc2500/targets/octeon/generic/kmods/<kernel>-<release>-<vermagic>/packages.adb
```

and the image trusts `keys/zyxel-openwrt-nxc2500.pem` (as
`/etc/apk/keys/public-key.pem`) next to the OpenWrt release key. All other
packages still come from the OpenWrt release, so `apk add kmod-…` and
`apk add <package>` both work.

The CI signs the packages with the `APK_SIGNING_KEY` repository secret, the
private half of that key, and checks it against `keys/`. Each release has the
kernel modules of its kernel as `kmods-octeon-generic-<kernel>.tar.gz`, and
the Pages workflow unpacks the newest one of each kernel to the site, so
images of earlier releases keep finding theirs while their kernel's tarball
is on one of the last 30 releases.

Local builds sign with the key in `openwrt/private-key.pem`, which OpenWrt
generates when it's missing, and their images trust that key instead: they
can't install the published kernel modules, only the ones from the same
build in `openwrt/bin/targets/octeon/generic/packages/`.

Replacing the key means new images no longer trust the old one: put the new
public key in `keys/`, set the secret, and publish a release. Pages keeps
only the newest tarball of each kernel, so images of older releases with the
same kernel then reject its kernel modules until they're upgraded.

## Installing on the NXC2500

OpenWrt keeps the Zyxel partition table and uses the partitions that the
Zyxel firmware leaves free:

| Partition | Zyxel firmware | OpenWrt |
|---|---|---|
| 5 | kernel | kernel, after the Zyxel version header in the first sector (the only partition the bootloader boots) |
| 6, 7 | code and configuration (ext3) | not touched |
| 8 | second kernel, unused | squashfs root file system |
| 10 | second configuration, unused | overlay (1 GiB) |

The bootloader, MyZyXEL, MRD, the Zyxel recovery kernel and the Zyxel file
systems on partitions 6 and 7 are not touched, so the Zyxel firmware can be
installed again from the recovery kernel.

Install the factory image,
`openwrt-octeon-generic-zyxel_nxc2500-squashfs-factory.bin`, in one of two
ways. It's a Zyxel firmware image that writes the root file system, a new
overlay and the kernel, so the device restarts into the installed OpenWrt.

- **From the Zyxel web interface:** upload it as the new firmware under
  Maintenance > File Manager > Firmware Package.
- **From the Zyxel recovery kernel:** this also works when OpenWrt is already
  installed. Connect to the serial console (115200 8N1), enter the debug mode
  of the bootloader during boot, then set the recovery options (`-u` updates
  the firmware, `-l` sets its address) and boot it:

  ```
  ATKZ -u -l 192.168.1.1
  ATGO f
  ```

  When it asks for the firmware, upload the factory image over FTP in binary
  mode to that address, on the port it names. Logging in to the FTP server
  without uploading makes it report "Wrong firmware format" once; it then
  waits for the upload again.

Later upgrades use the sysupgrade image, from `sysupgrade` or LuCI.

### Moving from the earlier layout

Releases before the factory image kept the root file system and the overlay
on partition 6. Their sysupgrade refuses the new image ("The root file system
moved from partition 6 to partition 8"); don't force it. Back up the settings,
install the factory image from the recovery kernel, then restore them.

The Zyxel recovery kernel never formats partition 6, and refuses to install
the Zyxel firmware while partition 6 isn't ext3. Once OpenWrt runs from
partition 8, make it ext3 again, so that the Zyxel firmware can be installed
later:

```sh
apk add e2fsprogs
mke2fs -t ext3 /dev/mmcblk0p6
```

### Going back to the Zyxel firmware

Upload the Zyxel firmware image (`.bin`) to the recovery kernel as above.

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
