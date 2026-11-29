![BLACKARCH OPS | Whonix Installation Guide](file_00000000fafc81f5882d84ce194dbc99.png)

<h1 align="center">Whonix Installation Guide</h1>

<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

<p align="center">
  <img alt="Whonix" src="https://img.shields.io/badge/Whonix-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48Y2lyY2xlIGN4PSIxMiIgY3k9IjUiIHI9IjMiLz48Y2lyY2xlIGN4PSI1IiBjeT0iMTkiIHI9IjMiLz48Y2lyY2xlIGN4PSIxOSIgY3k9IjE5IiByPSIzIi8%2BPHBhdGggZD0iTTEwIDggNiAxNm04LTggNCA4TTggMTloOCIvPjwvc3ZnPg%3D%3D">
  <img alt="Tor" src="https://img.shields.io/badge/Tor-101015?style=for-the-badge&amp;logo=torproject&amp;logoColor=E82127">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-101015?style=for-the-badge&amp;logo=linux&amp;logoColor=E82127">
  <img alt="BlackArch" src="https://img.shields.io/badge/BlackArch-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127">
  <img alt="Debian" src="https://img.shields.io/badge/Debian-101015?style=for-the-badge&amp;logo=debian&amp;logoColor=E82127">
  <img alt="KVM" src="https://img.shields.io/badge/KVM-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJtMTIgMiAxMCA2djlsLTEwIDUtMTAtNVY4em0wIDExdjlNMiA4bDEwIDUgMTAtNSIvPjwvc3ZnPg%3D%3D">
  <img alt="QEMU" src="https://img.shields.io/badge/QEMU-101015?style=for-the-badge&amp;logo=qemu&amp;logoColor=E82127">
  <img alt="VirtualBox" src="https://img.shields.io/badge/VirtualBox-101015?style=for-the-badge&amp;logo=virtualbox&amp;logoColor=E82127">
</p>

[Español](README.es.md) · [Official downloads](https://www.whonix.org/wiki/Download)

Independent educational guide to Whonix, Tor networking and virtual machine isolation, with an emphasis on BlackArch and Arch Linux. This documentation release has not been newly installation-tested.

## Architecture

```mermaid
flowchart LR
 W[Workstation] --> I[Isolated network]
 I --> G[Gateway]
 G --> T[Tor]
 T --> N[Internet]
```

## Choose an installation method

| Platform | Method |
|:---| --- |
| Arch / BlackArch Linux | [KVM and QEMU](docs/blackarch-kvm.md) |
| Supported Linux, Windows and macOS hosts | [VirtualBox](docs/virtualbox.md) |
| Qubes OS | [Official Qubes-Whonix instructions](https://www.whonix.org/wiki/Qubes) |

Check the [official system requirements](https://www.whonix.org/wiki/System_Requirements) and platform support before downloading.

## Installation workflow

1. Back up existing virtual machines and check host compatibility.
2. Install the appropriate hypervisor following its host-specific instructions.
3. Obtain official images and verify their signatures.
4. Import both guests with the supplied network definitions.
5. Start Gateway, complete Tor connection setup, then start Workstation.
6. Update both guests and check connectivity from Workstation.

Never connect Workstation directly to an external network. Do not replace existing VM disks or networks to resolve an import conflict.

## Documentation

- [Architecture and limitations](docs/architecture.md)
- [BlackArch / Arch KVM](docs/blackarch-kvm.md)
- [VirtualBox installation](docs/virtualbox.md)
- [Image verification](docs/image-verification.md)
- [Tor connectivity and maintenance](docs/tor-connectivity.md)
- [Security policy](SECURITY.md)

Whonix cannot guarantee anonymity or protect against every compromised host, account correlation or traffic analysis scenario.

## BLACKARCH OPS portfolio

[Main profile](https://github.com/Sylviomanuel-netizen) · [BlackArch-Android](https://github.com/Sylviomanuel-netizen/BlackArch-Android) · [RestlessOS-Moto-G-2025](https://github.com/Sylviomanuel-netizen/RestlessOS-Moto-G-2025) · [BlackArch-OPS-Dotfiles](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-Dotfiles) · [GrapheneOS-Installation-Guide](https://github.com/Sylviomanuel-netizen/GrapheneOS-Installation-Guide) · [GrapheneOS-Privacy-Guide](https://github.com/Sylviomanuel-netizen/GrapheneOS-Privacy-Guide.) · [BlackArch-Installation-Guide](https://github.com/Sylviomanuel-netizen/BlackArch-Installation-Guide) · [BlackArch-LUKS-Encryption](https://github.com/Sylviomanuel-netizen/BlackArch-LUKS-Encryption)

Independent project; not affiliated with Whonix or the Tor Project. Upstream developers retain credit for their software. No VM images are distributed here.
