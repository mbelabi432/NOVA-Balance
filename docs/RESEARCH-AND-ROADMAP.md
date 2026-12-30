# NOVA Balance — investigación y plan de mejora

## Referencias estudiadas
- Linux Mint ofrece una experiencia de escritorio completa, aplicaciones cotidianas y un flujo centralizado de actualizaciones.
- Fedora Workstation y KDE ofrecen ediciones con escritorios distintos, aplicaciones modernas y ciclos de actualización claros.
- Debian Live permite componer el sistema con listas modulares de paquetes y hooks.

## Objetivo de NOVA Balance
La edición principal para estudiar, trabajar, navegar, multimedia y uso diario. Debe ser fácil para principiantes, estable y razonablemente ligera.

## Contenido recomendado
- XFCE bien integrado como escritorio base (KDE opcional solo si se crea una variante separada).
- Firefox ESR, LibreOffice, lector PDF, reproductor multimedia, gestor de archivos, capturas, compresión y utilidades.
- PipeWire, NetworkManager, Bluetooth, CUPS opcional y configuración gráfica de dispositivos.
- NOVA Store con APT y Flatpak, capturas y descripciones, estado instalado y actualizaciones.
- Centro de control con apariencia, pantalla, audio, red, usuarios, energía, privacidad y actualizaciones.
- Copias de seguridad y puntos de restauración con herramienta gráfica compatible con el sistema de archivos elegido.
- Compatibilidad de aplicaciones explicada como: nativa, Flatpak, AppImage, Wine/Proton o no compatible; no prometer compatibilidad universal.

## Límites de diseño
Mantener fuera de la ISO herramientas especializadas de pentesting, compiladores grandes y juegos. Evitar duplicar aplicaciones para la misma función.

## Próximos hitos
1. Base Debian Live y paquetes verificados.
2. Instalador, bienvenida y asistente de primer inicio.
3. NOVA Store y actualizador funcionales.
4. Centro de control, copias de seguridad y ayuda.
5. Pruebas UEFI/Legacy, Wi-Fi, Bluetooth, audio, impresoras, actualizaciones y recuperación.

## Criterios de aceptación
Instalación completa en VM, primer inicio sin conexión y con conexión, actualizaciones correctas, tienda instalando y retirando una aplicación de prueba, recuperación documentada y checksums publicados.
