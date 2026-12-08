# OpenWrt Packages

Signed APK repository for packages maintained by `madwind` on OpenWrt 25.12 and mainline SNAPSHOT.

## Packages

- `luci-app-nftflow`

Runtime dependencies such as `xray-core` are not mirrored here. They remain managed by the official OpenWrt repositories.

## Supported OpenWrt releases

- OpenWrt 25.12 (including 25.12 snapshots)
- OpenWrt mainline SNAPSHOT (APK-based)

Both use the existing `25.12/` feed because `luci-app-nftflow` is architecture-independent. Runtime dependencies are resolved from the device's official feeds. Compatibility with future SNAPSHOT LuCI and ucode changes is not guaranteed.

## Supported architectures

- `x86_64`: `luci-app-nftflow`
- `aarch64_generic`: `luci-app-nftflow`

`luci-app-nftflow` is architecture-independent.

## Add the repository

After the first repository publish succeeds:

```sh
wget -O- https://raw.githubusercontent.com/madwind/openwrt-packages/main/install.sh | sh
```

Then install the packages available for your architecture:

```sh
apk add luci-app-nftflow
```

To refresh package metadata and upgrade installed packages, use `apk update` followed by `apk add --upgrade <package>`.

The installer adds the repository public key to `/etc/apk/keys/` and adds the architecture-specific `packages.adb` URL to `/etc/apk/repositories.d/customfeeds.list`.

## Repository layout

The generated `repo` branch is the package repository:

```text
keys/
  madwind.pem
25.12/
  x86_64/
    packages.adb
    luci-app-nftflow-*.apk
  aarch64_generic/
    packages.adb
    luci-app-nftflow-*.apk
```

The publish workflow downloads the latest stable GitHub Release APKs from `madwind/luci-app-nftflow`, builds signed APK v3 indexes, and replaces the generated `repo` branch only when its contents change.

## Signing setup

Generate one persistent NIST P-256 private key locally:

```sh
umask 077
openssl ecparam -name prime256v1 -genkey -noout -out madwind-apk.pem
```

Add the complete contents of `madwind-apk.pem` as the repository Actions secret `APK_SIGNING_KEY`.

Keep that private key backed up securely. Do not commit it. The workflow derives and publishes only the corresponding public key.

After adding the secret, run **Actions → Publish APK repository → Run workflow** once.
