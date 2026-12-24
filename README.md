# reloc-ldprobe-test

Experimental public test repository applying a minimal `ldprobe` dual-stack loopback socket patch onto [`Reukix/Reloc`](https://github.com/Reukix/Reloc) (`v1.0.2`, commit `cdf6224`) to test unsigned `.ipa` builds on iOS 27.4 (`24D5036l`).

## Attribution & License

- **Base project**: [`Reukix/Reloc`](https://github.com/Reukix/Reloc) at tag `v1.0.2` (commit `cdf6224`) — licensed under `AGPL-3.0-only`.
- **Loopback socket technique**: [`zhosix/ldprobe`](https://github.com/zhosix/ldprobe) (`poc/LDProbe/ProbeApp.swift`).
- **License**: `AGPL-3.0-only` (see [`LICENSE`](LICENSE) — preserved verbatim from upstream).

## Safety & Credentials Notice

- This repository **does not** contain any MFi-v3 credentials (`certificate.p7b` / `identity.pk8`) or device pairing records (`.rppairing` / `.mobiledevicepairing`).
- Users must supply their own legitimate pairing record and credentials on-device.

## What Changed

Only `Reloc/Core/ObjC/RLTLSSocket.m` is modified (see [`patches/RLTLSSocket.m.patch`](patches/RLTLSSocket.m.patch)):

- Added headers: `<ifaddrs.h>`, `<net/if.h>`, `<netinet/in.h>`, `<os/log.h>`, `<string.h>`.
- Added `RLFindLocalIPv4ForLoopback()` to select an active non-loopback local IPv4 address (`en0` preferred for Wi-Fi, `bridge100` fallback for Personal Hotspot; skips `pdp_ip*`, `lo*`, `utun*`, `ipsec*`, `127.*`, and `169.254.*`).
- Added `RLConnectMappedLoopback()` using `AF_INET6` + `IPV6_V6ONLY = 0` + `IPV6_BOUND_IF = if_nametoindex("lo0")`, binding source when requested before setting `O_NONBLOCK` and calling `connect()` via existing `RLPollFD`.
- Tries `src->self`, `nosrc->ip`, and `src->0.0.0.0` in order for loopback targets (`10.7.0.1`, `127.0.0.1`, `localhost`, `::1`), falling back seamlessly to the original `getaddrinfo` path when unavailable or unsuccessful.
- Added `os_log` diagnostics (`dev.reloc.ios` / `TLSSocket`) logging strategy, interface, IP, destination, port, and `errno`.
- Preserved `RLTLSSocket.h`, `RLLockdownClient.m`, `SecureTransport` (`STARTTLS`), timeout, nudge, and close logic untouched.

## Building an Unsigned `.ipa`

Upstream `Reukix/Reloc@cdf6224` already ships a prebuilt `Vendor/RelocDeviceBridge.xcframework` (both `ios-arm64` and `ios-arm64-simulator` slices) and committed `Reloc.xcodeproj/project.pbxproj`, so no Rust toolchain, CocoaPods, or SwiftPM resolution is needed on `macos-latest`.

The GitHub Actions workflow checks out `Reukix/Reloc` at `cdf6224`, overlays `Reloc/Core/ObjC/RLTLSSocket.m` from this repository, compiles with:

```bash
xcodebuild \
  -project Reloc.xcodeproj \
  -scheme Reloc \
  -configuration Release \
  -sdk iphoneos \
  -destination 'generic/platform=iOS' \
  CODE_SIGNING_ALLOWED=NO \
  CODE_SIGNING_REQUIRED=NO \
  CODE_SIGN_IDENTITY="" \
  CONFIGURATION_BUILD_DIR=build/Release-iphoneos \
  build
```

Then packages `Payload/Reloc.app` into an unsigned `Reloc-ldprobe-test-unsigned.ipa` and uploads it as a workflow artifact.
