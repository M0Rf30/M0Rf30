<picture>
  <source media="(prefers-color-scheme: dark)" srcset="metrics/banner-dark.svg">
  <img alt="M0Rf30: free-software developer, Linux packager and upstream contributor" src="metrics/banner-light.svg" width="100%">
</picture>

I write and package **free software**. Most of my time goes into mainline **Linux** and **Nura** (formerly postmarketOS) support for Qualcomm phones, Linux distribution tooling, and small, fast system services in **Rust** and **Go**. When something upstream breaks, I send the fix back. Over the years that has meant patches to the Linux kernel, Nura, systemd, LocalAI, ScummVM, DevilutionX and EasyEffects.

<a href="https://ko-fi.com/W7W61U8IUL"><img src="https://img.shields.io/badge/Ko--fi-Support%20my%20work-ff5e5b?logo=ko-fi&logoColor=white" alt="Support my work on Ko-fi"></a>

### Get my software

| Repository | For | Add it |
| :--- | :--- | :--- |
| [**Flatpak**](https://github.com/M0Rf30/flatpak) | emporio, sonda, opencie on any distribution; signed, rebuilt automatically on every release | `flatpak remote-add --user --if-not-exists m0rf30 https://m0rf30.github.io/flatpak/m0rf30.flatpakrepo` |
| [**Arch Linux (OBS)**](https://build.opensuse.org/project/show/home:M0Rf30) | the packages from [PKGBUILD](https://github.com/M0Rf30/PKGBUILD), built on the Open Build Service | `[home_M0Rf30_Arch]` in `pacman.conf`, `Server = https://download.opensuse.org/repositories/home:/M0Rf30/Arch/$arch` |

### What I work on

| Area | Highlights |
| :--- | :--- |
| **Kernel** | [**Linux mainline**](https://github.com/torvalds/linux/commits?author=M0Rf30): Qualcomm MSM8953/SDM630 device trees, PMI8950 PWM support in `leds-qcom-lpg`, a Novatek touchscreen fix, native DSD for the Fosi Audio DS2 in `snd-usb-audio` · [**Nura**](https://gitlab.postmarketos.org/M0Rf30): `linux-postmarketos-qcom-msm8953` kernel upgrades, ALSA UCM audio profiles, `lk2nd-msm8953`, and the ports for the Xiaomi Redmi 5 Plus (vince) and Redmi Note 6 Pro (tulip) · [**x96-m200-nura**](https://github.com/M0Rf30/x96-m200-nura): flashing and debug tooling for Nura on the X96 M200 (Amlogic S905A) |
| **Artifacts** | [**OpenArtifact**](https://github.com/openartifact/openartifact): a self-hosted package registry for deb, rpm, apk, pacman, npm, PyPI, Maven, Docker, Helm, Cargo, Go, NuGet, RubyGems, Conda, Conan, Terraform, Nix, Ansible and raw files. Hosted, proxy and group repositories, vulnerability scanning with a local OSV mirror, SSO and federation; AGPL, one Go binary |
| **Distribution** | [**MorfeOS**](https://github.com/M0Rf30/morfeos): an immutable Arch Linux based OS forked from ParticleOS and built with mkosi: A/B signed dm-verity `/usr`, unified kernel images, TPM2-bound LUKS, systemd-homed and systemd-sysupdate, the Multikernel Linux kernel and the Mandara shell on niri, with packages from my OBS repository |
| **Packaging** | [**yap**](https://github.com/M0Rf30/yap): builds deb, rpm and apk packages from PKGBUILD specs · [**pkgformat**](https://github.com/M0Rf30/pkgformat): a pure-Go library to build, parse, verify and sign rpm, deb, apk and pacman packages and their repository indexes · [**PKGBUILD**](https://github.com/M0Rf30/PKGBUILD): the Arch Linux recipes I maintain · [**android-udev-rules**](https://github.com/M0Rf30/android-udev-rules): one of the most comprehensive sets of Android udev rules around |
| **Music** | [**aulos**](https://github.com/M0Rf30/aulos): a cross-platform music player in Rust on gpui for Linux, Windows, macOS, Android and the browser, with local library, MPD, Subsonic, podcasts, radio, tag editor and visualizer · [**rmpd**](https://github.com/M0Rf30/rmpd): an MPD server in pure Rust with DSD and multi-room audio · shared crates [**playcore**](https://github.com/M0Rf30/playcore) (Symphonia-based decoding, DSD/DoP, crossfade, DSP, resampling) and [**tagcore**](https://github.com/M0Rf30/tagcore) (tag I/O, MusicBrainz, AcoustID, Discogs) · [**opensubsonic-rs**](https://github.com/M0Rf30/opensubsonic-rs): an async OpenSubsonic API client |
| **Visuals & audio** | [**lactea**](https://github.com/M0Rf30/lactea): a MilkDrop 2/3 and projectM-compatible music visualizer in pure Rust on wgpu, also as a [Kodi add-on](https://github.com/M0Rf30/visualization.lactea) · [**easyeffects-presets**](https://github.com/M0Rf30/easyeffects-presets) · [**fosi-ds2-pipewire-config**](https://github.com/M0Rf30/fosi-ds2-pipewire-config): bit-perfect PipeWire setup with native DSD256 for the Fosi Audio DS2 · [**rivulet-engine**](https://github.com/rivulet-kodi/rivulet-engine) · [**shisper**](https://github.com/M0Rf30/shisper): subtitles generated with whisper.cpp |
| **Networking & desktop** | [**netsukuku-rs**](https://github.com/M0Rf30/netsukuku-rs): a new implementation of the Netsukuku mesh network · [**emporio**](https://github.com/M0Rf30/emporio): a Flatpak app store in Rust on gpui, with Flatseal-style permission editing, portal permissions and repository management |
| **Cloud & CI** | [**pacboard**](https://github.com/M0Rf30/pacboard): a read-only dashboard for Tekton Pipelines-as-Code · [**omp-kube**](https://github.com/M0Rf30/omp-kube): runs the oh-my-pi coding agent on Kubernetes |
| **Identity** | [**opencie**](https://github.com/M0Rf30/opencie): an app for signing and verifying documents with the Italian electronic ID card (CIE) · [**opencie-pkcs11**](https://github.com/M0Rf30/opencie-pkcs11): a cross-platform PKCS#11 library for the CIE, with [Rust](https://github.com/M0Rf30/opencie-pkcs11-rs), [Go](https://github.com/M0Rf30/opencie-pkcs11-go) and [Python](https://github.com/M0Rf30/opencie-pkcs11-py) bindings |
| **Reverse engineering** | [**sonda**](https://github.com/M0Rf30/sonda): a debugger, disassembler and decompiler in Rust on gpui |
| **Embedded** | [**simonpi**](https://github.com/M0Rf30/simonpi): runs Raspberry Pi images in QEMU · [**qemu-kernels-rpi**](https://github.com/M0Rf30/qemu-kernels-rpi): the matching QEMU kernel builds |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="metrics/stats-dark.svg">
  <img alt="GitHub statistics for M0Rf30" src="metrics/stats-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="metrics/activity-dark.svg">
  <img alt="Contributions per year" src="metrics/activity-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="metrics/languages-dark.svg">
  <img alt="Most used languages" src="metrics/languages-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="metrics/kernel-dark.svg">
  <img alt="Linux kernel and Nura contributions" src="metrics/kernel-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="metrics/notable-dark.svg">
  <img alt="Open-source projects M0Rf30 has contributed to, ranked by stars" src="metrics/notable-light.svg" width="100%">
</picture>

**Recently merged upstream**

<!-- recent-prs:start -->
- [openartifact/openartifact#901](https://github.com/openartifact/openartifact/pull/901) — refactor(proxy): split the verification out of store · <sub>2026-12-30</sub>
- [konflux-ci/konflux-ci#9967](https://github.com/konflux-ci/konflux-ci/pull/9967) — feat(operator): add stable metrics label to managed ServiceMonitors · <sub>2026-12-30</sub>
- [openartifact/openartifact#804](https://github.com/openartifact/openartifact/pull/804) — fix: release immutability, token revocation, signed sidecars, input limits and feed imports · <sub>2026-12-30</sub>
- [openartifact/openartifact#803](https://github.com/openartifact/openartifact/pull/803) — fix: complete backups of policies and quarantines, exact RPM versions in SBOM findings, signature evaluation · <sub>2026-12-30</sub>
- [openartifact/openartifact#805](https://github.com/openartifact/openartifact/pull/805) — fix: web load handling, import and apply accuracy, release tags and example defaults · <sub>2026-12-30</sub>
- [openartifact/openartifact#802](https://github.com/openartifact/openartifact/pull/802) — fix: bound YAML decoding, serve wrapped Terraform modules, apply proxy rules to cached content · <sub>2026-12-30</sub>
<!-- recent-prs:end -->

<div align="center">

<!-- updated:start -->
<sub>Cards regenerated daily by <a href=".github/workflows/metrics.yml">a GitHub Actions workflow</a> · last run 2026-12-30</sub>
<!-- updated:end -->

</div>
