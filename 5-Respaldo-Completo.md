# 5 · Full backup

**English** · [Español](#español)

**Before touching anything, I took a full backup.** It saved me from a brick about
ten times over the project. Don't skip this.

## How to take it (via boot ROM, with spd_dump)

The dump is done via the **boot ROM** with `spd_dump`, reading each partition. You
need the device's signed FDL (`fdl1-sign.bin`, `fdl2-sign.bin`) and the partition
table. In this repo, `scripts/RESCATE2.sh` has the `leer` and `leervolver` modes
showing how to read.

The result: **62 partitions, ~3.6 GB**. I verified that:
- Sizes are exact.
- `super.img` has its two LP metadata slots.
- `boot_a`/`boot_b` are valid `ANDROID!` v2 headers.

## VERY IMPORTANT: what must NOT be shared or flashed on another device

From the full backup, **some partitions are unique to each phone** and carry
personal or calibration data. **These are NOT in the public backup**, and you
**must not flash them on another device** (you'd break its IMEI or calibration):

| Partition | What it holds |
|---|---|
| `l_fixnv1`, `l_fixnv2` | **Modem NV: IMEI**, band, RF calibration |
| `l_deltanv` | NV deltas |
| `l_runtimenv1`, `l_runtimenv2` | runtime NV |
| `prodnv` | production NV: **serial number, WiFi/BT MAC** |
| `persist` | sensor calibration, MAC |
| `ztepersist`, `ztecfg` | ZTE config/persist (possible serial) |
| `miscdata` | misc device data |
| `teecfg` | TEE config (device keys) |

The public backup (`respaldos/v1.13-generico/`) has the **46 generic partitions**
— the same on every A51 V1.13 — that revive the firmware **without touching your
identity**: `boot`, `vbmeta*`, `super`, `dtb/dtbo`, `socko`, `odmko`, `uboot`,
`vendor_boot`, `l_modem`, DSPs, GPS, `wcnmodem`, `trustos`, `logo`, etc. With
checksums in `SHA256SUMS`.

> I verified with an IMEI search over the 46 published partitions: **0 matches**.
> There is no personal data in what's shared.

> **Download**: the large image files are hosted outside the git repo because
> GitHub doesn't host multi-GB files in a normal repo. Full generic V1.13 backup:
> **[MediaFire — v1.13-generico.zip](https://www.mediafire.com/file/42a9cm8vp5ch9yq/v1.13-generico.zip/file)**

## Restore back to stock

If something goes wrong, back to V1.13 two ways:

- **Via boot ROM** (always available, even if it won't boot):
  `scripts/RESCATE2.ps1 volver` restores `super` + `vbmeta_a` + `vbmeta_b` +
  `misc` and wipes data. Tested many times.
- **Via fastbootd** (if you can reach it): flash `super.img` + the stock `vbmeta`
  + `boot`, and `erase userdata`.

> Note: `RESCATE2.ps1 volver` **wipes your user data**. That's expected when
> restoring. It does **not** touch your personal partitions (IMEI, etc.).

## The minimum backup that really matters

If you're only going to keep a few files just in case, keep these (the ones most
used to un-brick):

- `boot_b.img` — to restore a boot that won't start.
- `vbmeta_a.img`, `vbmeta_b.img` — to restore factory verification.
- `super.img` — to restore system/vendor/product fully.
- `misc.img` — the BCB and slot state.

Next: [6 · The key — AVB signing →](6-La-Clave-Firma-AVB)

---
---

## Español

[English](#5--full-backup) · **Español**

**Antes de tocar nada, saqué un respaldo completo.** Esto me salvó del brick unas
diez veces a lo largo del proyecto. No te saltes este paso.

## Cómo se saca (por boot ROM, con spd_dump)

El volcado se hace por el **boot ROM** con `spd_dump`, leyendo cada partición.
Se necesita el FDL firmado del equipo (`fdl1-sign.bin`, `fdl2-sign.bin`) y la
tabla de particiones. En este repo, el script `scripts/RESCATE2.sh` tiene el modo
`leer` y `leervolver` que muestran cómo se lee.

El resultado: **62 particiones, ~3.6 GB**. Verifiqué que:
- Los tamaños son exactos.
- `super.img` tiene sus dos slots de metadatos LP.
- `boot_a`/`boot_b` son cabeceras `ANDROID!` v2 válidas.

## MUY IMPORTANTE: qué NO se debe compartir ni flashear en otro equipo

Del respaldo completo, **hay particiones que son únicas de cada teléfono** y
llevan datos personales o de calibración. **Estas NO están en el respaldo
público**, y **no debes flasheárselas a otro equipo** (le romperías el IMEI o la
calibración):

| Partición | Qué contiene |
|---|---|
| `l_fixnv1`, `l_fixnv2` | **NV del módem: IMEI**, banda, calibración RF |
| `l_deltanv` | deltas de NV |
| `l_runtimenv1`, `l_runtimenv2` | NV en runtime |
| `prodnv` | NV de producción: **número de serie, MAC WiFi/BT** |
| `persist` | calibración de sensores, MAC |
| `ztepersist`, `ztecfg` | config/persist de ZTE (posible serie) |
| `miscdata` | datos varios del equipo |
| `teecfg` | config del TEE (claves del equipo) |

En el respaldo público (`respaldos/v1.13-generico/`) están las **46 particiones
genéricas** — las mismas en todos los A51 V1.13 — que sirven para revivir el
firmware **sin tocar tu identidad**: `boot`, `vbmeta*`, `super`, `dtb/dtbo`,
`socko`, `odmko`, `uboot`, `vendor_boot`, `l_modem`, DSPs, GPS, `wcnmodem`,
`trustos`, `logo`, etc. Con checksums en `SHA256SUMS`.

> Verifiqué con una búsqueda del IMEI sobre las 46 particiones publicadas: **0
> coincidencias**. No hay datos personales en lo que se comparte.

> **Descarga**: las imágenes grandes se alojan fuera del repo git porque GitHub no
> aloja ficheros de varios GB en un repo normal. Respaldo V1.13 genérico completo:
> **[MediaFire — v1.13-generico.zip](https://www.mediafire.com/file/42a9cm8vp5ch9yq/v1.13-generico.zip/file)**

## Restaurar de vuelta a stock

Si algo sale mal, se vuelve a la V1.13 de dos maneras:

- **Por boot ROM** (siempre disponible, aunque no arranque):
  `scripts/RESCATE2.ps1 volver` restaura `super` + `vbmeta_a` + `vbmeta_b` +
  `misc` y borra datos. Probado muchas veces.
- **Por fastbootd** (si llegas a él): flashear `super.img` + los `vbmeta` de
  fábrica + `boot`, y `erase userdata`.

> Nota: `RESCATE2.ps1 volver` **borra tus datos de usuario**. Es lo esperado al
> restaurar. Tus particiones personales (IMEI, etc.) **no** las toca.

## El respaldo mínimo que de verdad importa

Si solo vas a guardar unos pocos ficheros por si acaso, guarda estos (son los que
más se usan para des-brickear):

- `boot_b.img` — para reponer un boot que no arranca.
- `vbmeta_a.img`, `vbmeta_b.img` — para reponer la verificación de fábrica.
- `super.img` — para restaurar system/vendor/product completos.
- `misc.img` — el BCB y el estado de slots.

Sigue a [6 · La clave — Firma AVB →](6-La-Clave-Firma-AVB)
