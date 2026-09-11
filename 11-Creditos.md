# 11 · Credits and sources

**English** · [Español](#español)

This project wouldn't have been possible without the work of many people who
published their tools, their ROMs and their knowledge. I put the pieces together,
but the pieces are theirs. Thanks to everyone.

## Unlock and signing (the most important)

- **TomKing062** — the Unisoc bootloader unlock and, above all, the **AVB signing
  keys** and the re-signing method (the key to the whole project).
  - github.com/TomKing062/CVE-2022-38694_unlock_bootloader
  - github.com/TomKing062/vendor_sprd_proprietories-source_packimage
    (folder `sign_image/config-unisoc`, the `rsa4096` keys)
- **Javialonqv** — in issue #78 of TomKing's repo he documented step by step how
  he rooted his ZTE Blade A51 by signing the boot, and confirmed that
  `--disable-verity` doesn't disable AVB on this device. That discussion was the
  lead that unlocked everything.
- **Skorpion96** — confirmed the method on the ZTE Blade A52, with a sample zip.

## GSIs (the systems I installed)

- **TrebleDroid** — the `arm32_binder64` (`a64`) GSIs and the
  [GSI list](https://github.com/TrebleDroid/treble_experimentations/wiki/Generic-System-Image-%28GSI%29-list).
  - github.com/TrebleDroid/treble_experimentations
- **AndyYan** — his GSI builds, including **LineageOS 20 a64 with GApps**, which is
  the final version that ended up installed.
  - sourceforge.net/projects/andyyan-gsi/
- **phhusson** — the original Treble/GSI work everything rests on.
  - github.com/phhusson/treble_experimentations
- **LineageOS** — the system itself.

## Tools

- **ilyakurdyukov** — `spd_dump` (read/write via the Unisoc boot ROM).
  - github.com/ilyakurdyukov/spreadtrum_flash
- **topjohnwu** — **Magisk** (root).
  - github.com/topjohnwu/Magisk
- **AOSP / Google** — `avbtool` (`external/avb`), fastboot, adb.
- **dorssel** — `usbipd-win` (pass USB to WSL).
  - github.com/dorssel/usbipd-win

## References I studied

Among others, I read: the **XDA Developers** forum (A51 root threads and 32-bit
GSI threads), the **issues and wikis** of the repos above, and several community
**discussions** on Treble. The [TrebleDroid GSI list](https://github.com/TrebleDroid/treble_experimentations/wiki/Generic-System-Image-%28GSI%29-list)
and TomKing's issue #78 were the two documents that carried the most weight.

## About the technical assistance

Much of the mechanical work — decoding the AVB and PAC formats, writing the rescue
scripts, reading and analyzing the `uboot_log`s, automating the flashing — I did
leaning on **Claude** (Anthropic's AI). It was a very useful tool for the heavy
lifting. I also leaned on **DeepSeek** to research and find data about compatible
GSIs and other things along the way. That said, the direction, the research of the
key leads and the constant verification were mine: I had to correct the tools'
course more than once and bring in from outside the findings that broke through
the walls.

## And for whoever made it this far

If this helps you revive your ZTE Blade A51, I'm well paid. That was the point: so
an old phone doesn't end up in the trash. If you improve something or find a
better GSI, share it — that's what this is for.

---
---

## Español

[English](#11--credits-and-sources) · **Español**

Este proyecto no habría sido posible sin el trabajo de mucha gente que publicó
sus herramientas, sus ROMs y su conocimiento. Yo junté las piezas, pero las
piezas son suyas. Gracias a todos.

## Desbloqueo y firma (lo más importante)

- **TomKing062** — el desbloqueo del bootloader Unisoc y, sobre todo, las
  **claves de firma AVB** y el método de re-firmar (la clave de todo el proyecto).
  - github.com/TomKing062/CVE-2022-38694_unlock_bootloader
  - github.com/TomKing062/vendor_sprd_proprietories-source_packimage
    (carpeta `sign_image/config-unisoc`, las claves `rsa4096`)
- **Javialonqv** — en el issue #78 del repo de TomKing documentó paso a paso cómo
  rooteó su ZTE Blade A51 firmando el boot, y confirmó que `--disable-verity` no
  desactiva el AVB en este equipo. Esa discusión fue la pista que lo destrabó todo.
- **Skorpion96** — confirmó el método en el ZTE Blade A52, con un zip de ejemplo.

## GSIs (los sistemas que instalé)

- **TrebleDroid** — los GSIs `arm32_binder64` (`a64`) y la
  [lista de GSIs](https://github.com/TrebleDroid/treble_experimentations/wiki/Generic-System-Image-%28GSI%29-list).
  - github.com/TrebleDroid/treble_experimentations
- **AndyYan** — sus builds GSI, incluyendo **LineageOS 20 a64 con GApps**, que es
  la versión final que quedó instalada.
  - sourceforge.net/projects/andyyan-gsi/
- **phhusson** — el trabajo original de Treble/GSI sobre el que todo esto se apoya.
  - github.com/phhusson/treble_experimentations
- **LineageOS** — el sistema en sí.

## Herramientas

- **ilyakurdyukov** — `spd_dump` (leer/escribir por el boot ROM de Unisoc).
  - github.com/ilyakurdyukov/spreadtrum_flash
- **topjohnwu** — **Magisk** (el root).
  - github.com/topjohnwu/Magisk
- **AOSP / Google** — `avbtool` (`external/avb`), fastboot, adb.
- **dorssel** — `usbipd-win` (pasar el USB a WSL).
  - github.com/dorssel/usbipd-win

## Referencias que estudié

Me leí, entre otros: el foro de **XDA Developers** (hilos de root del A51 y de
GSIs de 32 bits), los **issues y wikis** de los repos de arriba, y varias
**discusiones** de la comunidad Treble. La [lista de GSIs de TrebleDroid](https://github.com/TrebleDroid/treble_experimentations/wiki/Generic-System-Image-%28GSI%29-list)
y el issue #78 de TomKing fueron los dos documentos que más peso tuvieron.

## Sobre la asistencia técnica

Gran parte del trabajo mecánico —decodificar el formato AVB y el PAC, escribir
los scripts de rescate, leer y analizar los `uboot_log`, automatizar el flasheo—
lo hice apoyándome en **Claude** (la IA de Anthropic). Fue una herramienta muy
útil para el trabajo pesado. También me apoyé en **DeepSeek** para investigar y
encontrar datos sobre los GSIs compatibles y otras cosas por el camino. Dicho
esto, el rumbo, la investigación de las pistas clave y la verificación constante
los puse yo: hubo que corregirle el camino a las herramientas más de una vez y
traer de fuera los hallazgos que destrabaron los muros.

## Y para el que llegó hasta aquí

Si esto te sirve para revivir tu ZTE Blade A51, me doy por bien pagado. Ese era
el punto: que un celular viejo no termine en la basura. Si mejoras algo o
encuentras un GSI mejor, comparte, que para eso está.
