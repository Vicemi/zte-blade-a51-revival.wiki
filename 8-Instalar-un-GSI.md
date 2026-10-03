# 8 · Install a GSI (and LineageOS 20 with Google Play)

**English** · [Español](#español)

Here's the complete recipe that **finally** made a custom system boot. All via
**fastbootd** (the reliable path).

## Prerequisites

- Unlocked bootloader ([section 4](4-Desbloqueo-del-Bootloader)).
- V1.13 backup done ([section 5](5-Respaldo-Completo)).
- An **`a64` (arm32_binder64) GSI** of Android ≥ 11. The ones I tried and that
  work are from **AndyYan** and **TrebleDroid**:
  - TrebleDroid AOSP a64 vanilla (Android 13) — the first that booted.
  - **AndyYan LineageOS 20 a64 gapps** (`a64_bgN`) — the final version, with Play.
    > sourceforge.net/projects/andyyan-gsi/files/lineage-20-td/
- `avbtool` + the `rsa4096_vbmeta.pem` key ([section 6](6-La-Clave-Firma-AVB)).

## The `super` space problem

`super` is **2800 MiB** and ships nearly full. With factory `product` and
`system_ext` a large GSI won't fit. The solution is to **delete** those logical
partitions to make room, and **recreate them empty** (16 MB) so the `fstab`
doesn't hang waiting for them:

- A medium GSI (AOSP vanilla, ~1.4 GB): deleting `product` is enough.
- A large GSI with GApps (LineageOS 20, ~2 GB): delete `product` **and**
  `system_ext`. The GSI carries its own `product`/`system_ext` inside `/system`,
  so the empty partitions break nothing.

> **Why empty and not deleted outright:** if you delete the logical partition and
> don't recreate it, the ZTE `fstab` keeps waiting for it (`wait`) and **hangs**.
> If you recreate it as an empty 16 MB ext4, the `fstab` mounts it, doesn't hang,
> and its content doesn't matter because the GSI uses its own.

## Full recipe (LineageOS 20 with GApps)

> **Use YOUR active slot.** The `_b` in my first version of this guide was *my* slot. Deleting `product`/`system_ext` of the **inactive** slot frees nothing: the GSI is written to `system` of the **active** slot, so that's where room is needed. If you see `Resizing 'system_a' FAILED (Not enough space...)` your slot is `a` — the commands below pick it up automatically in `$SLOT` (on Windows `cmd`, replace `$SLOT` by `a` or `b` by hand). Check it with `fastboot getvar current-slot`.

All in **fastbootd** (`adb reboot fastboot`, or recovery → "Enter fastboot"):

```bash
# 0. detect your ACTIVE slot (a or b): every product/system_ext command uses it
SLOT=$(fastboot getvar current-slot 2>&1 | sed -n 's/^current-slot: *//p' | head -1)
echo "active slot: $SLOT"

# 1. make room
fastboot delete-logical-partition product_$SLOT
fastboot delete-logical-partition system_ext_$SLOT

# 2. flash the GSI to system (fastbootd resizes automatically)
fastboot flash system lineage-20-a64-gapps.img

# 3. verification: make verity ACCEPT the GSI (see section 6)
#    vbmeta_system with the GSI hashtree, signed:
#    avbtool make_vbmeta_image --include_descriptors_from_image lineage.img \
#      --rollback_index 1 --padding_size 1048576 \
#      --algorithm SHA256_RSA4096 --key rsa4096_vbmeta.pem \
#      --output vbmeta_system_gsi.img
fastboot flash vbmeta_system_a vbmeta_system_gsi.img
fastboot flash vbmeta_system_b vbmeta_system_gsi.img

#    leave the main vbmeta from FACTORY (verity ON, valid top):
fastboot flash vbmeta_a vbmeta_a.img
fastboot flash vbmeta_b vbmeta_b.img

# 4. recreate empty product and system_ext (for the fstab)
fastboot create-logical-partition product_$SLOT 16777216
fastboot flash product_$SLOT product_empty.img          # empty 16 MB ext4
fastboot create-logical-partition system_ext_$SLOT 16777216
fastboot flash system_ext_$SLOT product_empty.img

# 5. clean data
fastboot erase metadata
fastboot erase userdata

# 6. boot
fastboot reboot
```

`product_empty.img` (an empty 16 MB ext4) is in `respaldos/roms-modificadas/`,
along with the already-signed `vbmeta_system_*`.

> **The boot**: for the GSI's first boot I left the **clean factory boot** (no
> Magisk) to remove variables. Magisk root is re-added afterward (it lives in
> `boot`, not `system`, so it survives reflashing the GSI).

## VERY IMPORTANT: the first boot is SLOW

A GSI's first boot (and more so with GApps) can take **over 5 minutes** seemingly
stuck on the ZTE logo. **It's not a hang** — it's formatting `/data` and booting
Android for the first time. Wait. It fooled me: I thought it was dead and it was
just slow.

Distinguish:
- **Bootloop** (logo → black → logo repeating) = the bootloader rejects something
  (signature/rollback). See [section 9](9-Errores-y-Topes).
- **Frozen** on the logo, still, not rebooting, first minutes = it's booting,
  **wait**.

## LineageOS: adb root and the wizard

- On LineageOS `adb root` comes **disabled**. Root is via **Magisk** (su with
  granted permission).
- The **LineageOS setup wizard** (`org.lineageos.setupwizard`) is left to complete
  on screen: language, WiFi and **Google account** (needed to activate Play
  Store).

## Which GSI to choose

| GSI | Fits | Notes |
|---|---|---|
| TrebleDroid AOSP a64 vanilla (A13) | yes, deleting `product` | pure Android, no Google, runs smooth |
| AndyYan LineageOS 20 a64 **gapps** (A13) | yes, deleting `product`+`system_ext` | **Play Store included**, fuller, heavier |
| AndyYan LineageOS 20 a64 vndklite | yes | lighter variant |

Next: [9 · Errors and roadblocks →](9-Errores-y-Topes)

---
---

## Español

[English](#8--install-a-gsi-and-lineageos-20-with-google-play) · **Español**

Aquí está la receta completa que **por fin** hizo arrancar un sistema custom.
Todo por **fastbootd** (la vía fiable).

## Requisitos previos

- Bootloader desbloqueado ([sección 4](4-Desbloqueo-del-Bootloader)).
- Respaldo V1.13 hecho ([sección 5](5-Respaldo-Completo)).
- Un **GSI de tipo `a64` (arm32_binder64)** de Android ≥ 11. Los que probé y
  funcionan son de **AndyYan** y **TrebleDroid**:
  - TrebleDroid AOSP a64 vanilla (Android 13) — el primero que arrancó.
  - **AndyYan LineageOS 20 a64 gapps** (`a64_bgN`) — la versión final, con Play.
    > sourceforge.net/projects/andyyan-gsi/files/lineage-20-td/
- `avbtool` + la clave `rsa4096_vbmeta.pem` ([sección 6](6-La-Clave-Firma-AVB)).

## El problema del espacio en `super`

El `super` es de **2800 MiB** y viene casi lleno. Con `product` y `system_ext` de
fábrica no cabe un GSI grande. La solución es **borrar** esas particiones lógicas
para hacer sitio, y **recrearlas vacías** (16 MB) para que el `fstab` no se
cuelgue esperándolas:

- Un GSI mediano (AOSP vanilla, ~1.4 GB): basta con borrar `product`.
- Un GSI grande con GApps (LineageOS 20, ~2 GB): hay que borrar `product` **y**
  `system_ext`. El GSI trae su propio `product`/`system_ext` dentro de `/system`,
  así que las particiones vacías no rompen nada.

> **Por qué vacías y no borradas del todo:** si borras la lógica y no la
> recreas, el `fstab` de ZTE se queda esperándola (`wait`) y **se cuelga**. Si la
> recreas como un ext4 vacío de 16 MB, el `fstab` la monta, no se cuelga, y su
> contenido no importa porque el GSI usa el suyo.

## Receta completa (LineageOS 20 con GApps)

> **Usa TU slot activo.** El `_b` de la primera versión de esta guía era *mi* slot. Borrar `product`/`system_ext` del slot **inactivo** no libera nada: el GSI se escribe en `system` del slot **activo**, ahí es donde hace falta sitio. Si ves `Resizing 'system_a' FAILED (Not enough space...)` tu slot es `a` — los comandos de abajo lo recogen solos en `$SLOT` (en `cmd` de Windows, cambia `$SLOT` por `a` o `b` a mano). Compruébalo con `fastboot getvar current-slot`.

Todo en **fastbootd** (`adb reboot fastboot`, o recovery → "Enter fastboot"):

```bash
# 0. detecta tu slot ACTIVO (a o b): todos los comandos de product/system_ext lo usan
SLOT=$(fastboot getvar current-slot 2>&1 | sed -n 's/^current-slot: *//p' | head -1)
echo "slot activo: $SLOT"

# 1. hacer sitio
fastboot delete-logical-partition product_$SLOT
fastboot delete-logical-partition system_ext_$SLOT

# 2. flashear el GSI en system (fastbootd redimensiona solo)
fastboot flash system lineage-20-a64-gapps.img

# 3. la verificacion: que verity ACEPTE el GSI (ver seccion 6)
#    vbmeta_system con el hashtree del GSI, firmado:
#    avbtool make_vbmeta_image --include_descriptors_from_image lineage.img \
#      --rollback_index 1 --padding_size 1048576 \
#      --algorithm SHA256_RSA4096 --key rsa4096_vbmeta.pem \
#      --output vbmeta_system_gsi.img
fastboot flash vbmeta_system_a vbmeta_system_gsi.img
fastboot flash vbmeta_system_b vbmeta_system_gsi.img

#    el vbmeta principal se deja de FABRICA (verity ON, top valido):
fastboot flash vbmeta_a vbmeta_a.img
fastboot flash vbmeta_b vbmeta_b.img

# 4. recrear product y system_ext vacios (para el fstab)
fastboot create-logical-partition product_$SLOT 16777216
fastboot flash product_$SLOT product_empty.img          # ext4 vacio de 16 MB
fastboot create-logical-partition system_ext_$SLOT 16777216
fastboot flash system_ext_$SLOT product_empty.img

# 5. datos limpios
fastboot erase metadata
fastboot erase userdata

# 6. arrancar
fastboot reboot
```

`product_empty.img` (un ext4 vacío de 16 MB) está en
`respaldos/roms-modificadas/`, junto con los `vbmeta_system_*` ya firmados.

> **El boot**: para el primer arranque del GSI dejé el **boot de fábrica limpio**
> (sin Magisk) para quitar variables. El root con Magisk se re-añade después
> (vive en el `boot`, no en el `system`, así que sobrevive a reflashear el GSI).

## MUY IMPORTANTE: el primer arranque es LENTÍSIMO

El primer arranque de un GSI (y más con GApps) puede tardar **más de 5 minutos**
colgado aparentemente en el logo de ZTE. **No es un cuelgue** — está formateando
`/data` y arrancando Android por primera vez. Espera. A mí me engañó: creí que
estaba muerto y era solo lento.

Distinguir:
- **Bucle** (logo → negro → logo repitiendo) = el bootloader rechaza algo
  (firma/rollback). Ver [sección 9](9-Errores-y-Topes).
- **Congelado** en el logo, quieto, sin reiniciar, primeros minutos = está
  arrancando, **espera**.

## LineageOS: adb root y el asistente

- En LineageOS `adb root` viene **capado**. El root es por **Magisk** (su con
  permiso concedido en la app).
- Queda el **asistente de LineageOS** (`org.lineageos.setupwizard`) para
  completar en pantalla: idioma, WiFi y **cuenta de Google** (necesaria para
  activar Play Store).

## Qué GSI elegir

| GSI | Cabe | Notas |
|---|---|---|
| TrebleDroid AOSP a64 vanilla (A13) | sí, borrando `product` | Android puro, sin Google, va fino |
| AndyYan LineageOS 20 a64 **gapps** (A13) | sí, borrando `product`+`system_ext` | **Play Store incluido**, más completo, más pesado |
| AndyYan LineageOS 20 a64 vndklite | sí | variante más ligera |

Sigue a [9 · Errores y topes →](9-Errores-y-Topes)
