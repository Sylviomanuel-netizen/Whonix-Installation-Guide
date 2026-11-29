# BLACKARCH OPS | Instalación de Whonix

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

[English](README.md)

Whonix separa el entorno de trabajo de la puerta de enlace Tor. Descarga las imágenes oficiales correspondientes a tu virtualizador desde https://www.whonix.org/wiki/Download.

1. Comprueba los [requisitos](https://www.whonix.org/wiki/System_Requirements) y respalda las máquinas existentes.
2. Elige [KVM](https://www.whonix.org/wiki/KVM) en Linux o [VirtualBox](https://www.whonix.org/wiki/VirtualBox) en una plataforma compatible.
3. Verifica las firmas de las imágenes según la documentación oficial.
4. Importa Gateway y Workstation con sus redes originales, siguiendo las instrucciones de tu virtualizador.
5. Inicia Gateway, configura Tor y espera a que se conecte.
6. Inicia Workstation, actualiza ambos sistemas mediante sus herramientas oficiales y comprueba Tor desde Tor Browser.

No conectes Workstation directamente a una red externa. Whonix no garantiza anonimato absoluto. Esta guía documental no incluye nuevas pruebas físicas.
