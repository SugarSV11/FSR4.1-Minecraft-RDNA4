# Changelog

Cambios relevantes de FSR4.1-Minecraft-RDNA4. Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/).

## [Sin publicar]

### Cambiado
- **Licencia: el código pasa de MIT a GPL-3.0-or-later** desde la próxima versión, con un permiso adicional para enlazar con Minecraft y con las DLL de AMD FidelityFX (`LICENSE-EXCEPTION.txt`). La versión 1.0.0-beta.2 ya publicada sigue bajo MIT.
- El mod se renombra de `fsr4linux` a `fsr4mc` (id, paquetes, recursos, configuración y teclas). Al arrancar migra solo la configuración y las teclas antiguas, con tests unitarios.

### Añadido
- Textos completos de las licencias de terceros, `THIRD_PARTY.txt` con autor y enlace, y las licencias dentro del jar.
- Kit de publicación en Modrinth (`docs/MODRINTH.md`).
- `docs/ARCHITECTURE.md`: organización del código y flujo de un fotograma.
- README: aviso para Linux, columna «Sin el mod», aclaración del FG ×2, tabla de mods incluidos y versión en inglés.

## [1.0.0-beta.2] - 2026-11-15

### Añadido
- Primera publicación del código: FSR 4.1 + AMD Frame Generation ×2 para Minecraft Java (Fabric) en Radeon RDNA 4 con Windows, en un jar todo en uno.

[Sin publicar]: https://github.com/SugarSV11/FSR4.1-Minecraft-RDNA4/compare/v1.0.0-beta.2...HEAD
[1.0.0-beta.2]: https://github.com/SugarSV11/FSR4.1-Minecraft-RDNA4/releases/tag/v1.0.0-beta.2
