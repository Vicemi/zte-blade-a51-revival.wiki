# Key findings (what I discovered by investigating)

**English** · [Español](#español)

This page collects the **discoveries** that made the project possible. I want to
be clear about one thing: **I brought many of these findings myself**, they didn't
come out of nowhere. I dug through **XDA forums, GitHub repos, issues, discussions
and wikis** until I found the pieces, and then passed them along and tested them.
The AI helped with the technical work, but the leads that broke through the walls
came from that hands-on research.

## Finding 1 — You must SIGN / CERTIFY the images, not disable verification

The central discovery. After weeks trying to "turn off verity" with no luck, I
found (in a GitHub issue of TomKing062 and in XDA threads) that on these unlocked
Unisoc devices **AVB verification isn't turned off: it's satisfied**.

That is, the modified images must be **certified**:

- You need specific **certificates / signing keys**: the AVB **`rsa4096`** keys
  published by TomKing062
  (`vendor_sprd_proprietories-source_packimage/sign_image/config-unisoc`).
- With those keys you **re-sign** the `boot` (for root) and build a **certified**
  `vbmeta_system` with the GSI's hashtree (for the ROM).
- Being unlocked, the bootloader **accepts** an image signed with that public key
  even if it isn't ZTE's (it tolerates the `Public key ... does not match` that
  shows in the `uboot_log`).

Without this finding, the project was dead. With it, root, the first GSI and
LineageOS all booted. Full detail in [6 · The key — AVB signing](6-La-Clave-Firma-AVB).

> **Source I brought:** issues #78 and #77 of
> `TomKing062/CVE-2022-38694_unlock_bootloader`, where a user (Javialonqv)
> documented step by step how he rooted his A51 by signing the boot, and confirmed
> that `--disable-verity` did **not** disable AVB on this device.

## Finding 2 — The device is `a64` (arm32_binder64), and that limits everything

Investigating why ROMs wouldn't boot, I found the device is **`a64`**: 32-bit
userspace with a 64-bit binder. That means:

- Only **`a64` GSIs** work (rare). I found the ones from **TrebleDroid**,
  **AndyYan** and **phhusson**.
- To compile you need `TARGET_USES_64BIT_BINDER := true`.

> **Sources I brought:** the [TrebleDroid GSI list](https://github.com/TrebleDroid/treble_experimentations/wiki/Generic-System-Image-%28GSI%29-list),
> XDA threads about 32-bit GSIs, and discussions explaining `arm32_binder64`.

## Finding 3 — The `rollback index` must be 1

A silly bootloop that turned out to be anti-rollback: the device stores a rollback
index (1) in RPMB, and if you sign an image with index 0, it **rejects it**. I
found it by comparing what I was signing against what the `uboot_log` expected.

## Finding 4 — fastbootd exists and is the reliable path

For a long time we fought the bootloader fastboot (which hangs the USB) and the
boot ROM (unstable for vbmeta). The finding that **`fastboot getvar is-userspace`
returns `yes`** — i.e., that **fastbootd is reachable** (recovery → "Enter
fastboot") — changed the game: fastbootd writes `vbmeta` and logical partitions
**without hanging**.

## Finding 5 — The empty `product`/`system_ext` trick

To fit a large GSI in the small `super`, you must delete `product` (and sometimes
`system_ext`). But deleting them outright hangs the `fstab`. The finding was that
**recreating them as an empty 16 MB ext4** satisfies the `fstab` without hiding
the content the GSI carries inside `/system`.

## Finding 6 — The Magisk version matters

"The latest" doesn't work. **v26.4** is the one that fits this Android 11 / 32-bit,
with `BOOTMODE=false` so it doesn't touch `metadata`.

## Finding 7 — Reading always beats assuming

Not technical, but the meta-finding. Every time we verified against the real
device (the `uboot_log`, the `fstab`, `/proc/config.gz`, the AVB descriptors with
`avbtool info_image`, `ro.boot.vbmeta.digest`), we got it right. Every time we
assumed "it behaves like a normal Android", we failed. On this device, that's
almost a law.

---

All these findings cost hours of reading other people's forums, repos and
discussions. Full credits in [11 · Credits](11-Creditos).

---
---

## Español

[English](#key-findings-what-i-discovered-by-investigating) · **Español**

Esta página junta los **descubrimientos** que hicieron posible el proyecto.
Quiero dejar claro algo: **muchos de estos hallazgos los traje yo**, no salieron
de la nada. Me metí a leer **foros de XDA, repos de GitHub, issues, discusiones y
wikis** hasta encontrar las piezas, y luego las fui pasando y probando. La IA
ayudó con el trabajo técnico, pero las pistas que destrabaron los muros vinieron
de esa investigación a mano.

## Hallazgo 1 — Hace falta FIRMAR / CERTIFICAR las imágenes, no desactivar la verificación

El descubrimiento central. Después de semanas intentando "apagar verity" sin
éxito, encontré (en un issue de GitHub de TomKing062 y en hilos de XDA) que en
estos Unisoc desbloqueados **la verificación AVB no se apaga: se satisface**.

Es decir, hay que **certificar** las imágenes modificadas:

- Se necesitan **certificados / claves de firma** concretas: las **`rsa4096`** de
  AVB que publica TomKing062
  (`vendor_sprd_proprietories-source_packimage/sign_image/config-unisoc`).
- Con esas claves se **re-firma** el `boot` (para root) y se construye un
  `vbmeta_system` **certificado** con el hashtree del GSI (para la ROM).
- El bootloader, al estar desbloqueado, **acepta** una imagen firmada con esa
  clave pública aunque no sea la de ZTE (tolera el
  `Public key ... does not match` que sale en el `uboot_log`).

Sin este hallazgo, el proyecto estaba muerto. Con él, arrancó el root, el primer
GSI y LineageOS. Detalle completo en [6 · La clave — Firma AVB](6-La-Clave-Firma-AVB).

> **Fuente que traje:** el issue #78 y #77 de
> `TomKing062/CVE-2022-38694_unlock_bootloader`, donde un usuario (Javialonqv)
> documentó paso a paso cómo rooteó su A51 firmando el boot, y confirmó que
> `--disable-verity` **no** desactivaba el AVB en este equipo.

## Hallazgo 2 — El equipo es `a64` (arm32_binder64) y eso limita todo

Investigando por qué las ROMs no arrancaban, di con que el equipo es
**`a64`**: userspace de 32 bits con binder de 64. Eso significa:

- Solo sirven **GSIs `a64`** (raros). Encontré los de **TrebleDroid**,
  **AndyYan** y **phhusson**.
- Para compilar hace falta `TARGET_USES_64BIT_BINDER := true`.

> **Fuentes que traje:** la [lista de GSIs de TrebleDroid](https://github.com/TrebleDroid/treble_experimentations/wiki/Generic-System-Image-%28GSI%29-list),
> hilos de XDA sobre GSIs de 32 bits, y discusiones donde explican el
> `arm32_binder64`.

## Hallazgo 3 — El `rollback index` tiene que ser 1

Un bootloop tonto que resultó ser anti-rollback: el equipo guarda en RPMB un
índice de rollback (1), y si firmas una imagen con índice 0, la **rechaza**. Lo
descubrí comparando lo que firmaba con lo que el `uboot_log` esperaba.

## Hallazgo 4 — fastbootd existe y es la vía fiable

Durante mucho tiempo peleamos con el fastboot del bootloader (que cuelga el USB) y
con el boot ROM (inestable para vbmeta). El hallazgo de que **`fastboot getvar
is-userspace` da `yes`** — o sea, que **fastbootd es alcanzable** (recovery →
"Enter fastboot") — cambió el juego: fastbootd escribe `vbmeta` y particiones
lógicas **sin colgarse**.

## Hallazgo 5 — El truco del `product`/`system_ext` vacío

Para meter un GSI grande en el `super` pequeño, hay que borrar `product` (y a
veces `system_ext`). Pero borrarlas del todo cuelga el `fstab`. El hallazgo fue
que **recrearlas como un ext4 vacío de 16 MB** satisface al `fstab` sin tapar el
contenido que el GSI trae dentro de `/system`.

## Hallazgo 6 — La versión de Magisk importa

No sirve "la última". La **v26.4** es la que encaja con este Android 11 / 32 bits,
con `BOOTMODE=false` para que no toque `metadata`.

## Hallazgo 7 — Leer siempre gana a suponer

No es técnico, pero es el metahallazgo. Cada vez que verificamos contra el equipo
real (el `uboot_log`, el `fstab`, `/proc/config.gz`, los descriptores AVB con
`avbtool info_image`, el `ro.boot.vbmeta.digest`), acertamos. Cada vez que
supusimos "se comporta como un Android normal", fallamos. En este equipo, eso es
casi una ley.

---

Todos estos hallazgos costaron horas de leer foros, repos y discusiones ajenas.
Los créditos completos, en [11 · Créditos](11-Creditos).
