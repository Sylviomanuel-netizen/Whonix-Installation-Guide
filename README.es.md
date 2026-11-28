# BLACKARCH OPS | Instalación de Whonix

[English](README.md)

Whonix separa el entorno de trabajo de la puerta de enlace Tor. Descarga las imágenes oficiales correspondientes a tu virtualizador desde https://www.whonix.org/wiki/Download.

1. Comprueba los [requisitos](https://www.whonix.org/wiki/System_Requirements) y respalda las máquinas existentes.
2. Elige [KVM](https://www.whonix.org/wiki/KVM) en Linux o [VirtualBox](https://www.whonix.org/wiki/VirtualBox) en una plataforma compatible.
3. Verifica las firmas de las imágenes según la documentación oficial.
4. Importa Gateway y Workstation con sus redes originales, siguiendo las instrucciones de tu virtualizador.
5. Inicia Gateway, configura Tor y espera a que se conecte.
6. Inicia Workstation, actualiza ambos sistemas mediante sus herramientas oficiales y comprueba Tor desde Tor Browser.

No conectes Workstation directamente a una red externa. Whonix no garantiza anonimato absoluto. Esta guía documental no incluye nuevas pruebas físicas.
