# jangcuber Repo

Public Sileo/APT repository for jailbreak tweaks by jangcuber.

Add this source in Sileo:

```text
https://jangcuber.github.io/
```

## Layout

```text
Release
Packages{,.gz,.bz2,.xz}
CydiaIcon{,@2x,@3x}.png
sileo-featured.json
debs/
depictions/<package>/
```

Place release packages below `debs/`, make sure their control metadata points
at the public depiction, then run:

```sh
./scripts/rebuild-repository.sh
```

The generator rebuilds the flat APT indexes. It intentionally omits
`Packages.zst` for compatibility with older Sileo builds.

## Packages

- [PinAnim](https://github.com/jangcuber/pinanim) — passcode-dot animations for
  rootless jailbreaks on iOS 14–26.
- [PanoramaPages](https://github.com/jangcuber/panoramapages) — one continuous
  panorama across Home Screen pages.
- [mineland](https://github.com/jangcuber/mineland) — an unofficial fork of
  34306/mineland with an off-by-default Dynamic Island activation toggle for
  rootless devices.
- [LSSeconds](https://github.com/jangcuber/LSSeconds) — lock-screen and
  status-bar seconds for iOS 17–18, with native clock positioning and
  wallpaper depth-effect support.
- [KnockControl](https://github.com/jangcuber/KnockControl) — Double tap to wake/sleep and swipe-to-unlock enhancements.
- [T9Dialer](https://github.com/jangcuber/T9Dialer) — Korean initial-consonant
  contact search, Korean keypad labels, and speed dial for the Phone app.
  Tested on iOS 16–18 and on iOS 26.6.2 and 27.1 in vPhone RootHide.

- [hidetalk](https://jangcuber.github.io/depictions/hidetalk/) — choose a build
  for your KakaoTalk version. Sileo lists hidetalk and hidetalk v2 separately. Install only one at a time.
  - **Legacy 0.10.2**, for supported KakaoTalk builds through 26.10.0.
    [Rootless](debs/hidetalk_0.10.2_iphoneos-arm64.deb) ·
    [RootHide](debs/hidetalk_0.10.2_iphoneos-arm64e.deb).
  - **V2 0.9.25~v2.0**, for KakaoTalk 25.11.3, 26.9.2, 26.10.1, 26.10.2,
    26.10.3, and 26.11.0. [Rootless](debs/hidetalk-v2_0.9.25~v2.0_iphoneos-arm64.deb) ·
    [RootHide](debs/hidetalk-v2_0.9.25~v2.0_iphoneos-arm64e.deb).

## License

Repository tooling and web assets are available under the [MIT License](LICENSE).
