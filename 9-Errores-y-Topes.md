# 9 · Errors and roadblocks (the catalog of pain)

**English** · [Español](#español)

This is the section I most wanted documented. Every line here is a real stumble
that cost me time, reboots, or a brick scare. If any of these hits you, here's the
explanation and the way out.

## Boot roadblocks (bootloop / freeze)

| Symptom | Real cause | Fix |
|---|---|---|
| **Bootloop on the ZTE logo** | The bootloader **rejects** AVB. Almost always: invalid signature or `rollback_index` lower than expected (0 instead of 1). | Re-sign with `--rollback_index 1` ([section 6](6-La-Clave-Firma-AVB)). |
| **Frozen on the ZTE logo** (still) | Verity active but the image doesn't match, **or** simply a slow first boot. | If it's <5 min, **wait**. Otherwise check the `system` signature. |
| **Freeze at the end of the Telcel animation** | The kernel boots but **`/data` won't mount/decrypt**. Usually `/data`/metadata corruption after much churn. | `erase metadata` + `erase userdata` via fastbootd. |
| **Black flickering screen entering recovery** | An invalid `vbmeta` breaks even recovery. | Restore the factory `vbmeta` via boot ROM. |
| **Compiled ROM bootlooped** | Missing `TARGET_USES_64BIT_BINDER := true` (`a64` device). | Add that flag to the device tree. |

### The distinction you must be crystal clear on

- **Loop = bootloader rejection** (AVB/signature problem). Dies **before** the
  kernel.
- **Freeze = AVB already passed**, the kernel booted and dies in userspace
  (`system` verity, `/data`, or `fstab` waiting for a partition).

Not confusing them saves hours.

## Roadblocks with "turning off verity"

- **`fastboot --disable-verity` is ignored** on this bootloader. Verity stays on.
  (Confirmed in the `uboot_log` and by XDA users.)
- **`fastboot --disable-verity` broke the vbmeta signature** → freeze on the logo.
  The flag touches the header and the signature no longer validates.
- **Conclusion:** you don't turn verity off. You **re-sign** so it accepts
  ([section 6](6-La-Clave-Firma-AVB)).

## Write roadblocks (fastboot / boot ROM)

| Roadblock | Detail | Way out |
|---|---|---|
| **Bootloader fastboot hangs the USB with `vbmeta`** | The serial becomes `????????????`, everything gives `Write to device failed (no link)`. | Use **fastbootd** for vbmeta, not the bootloader fastboot. |
| **`Not enough space to resize partition`** | The GSI doesn't fit in `super` with factory `product`/`system_ext`. **Also happens if you deleted those of the wrong slot**: the error names the slot (`Resizing 'system_a'` = your active slot is `a`). | Delete `product_<slot>`/`system_ext_<slot>` of the **ACTIVE** slot (`fastboot getvar current-slot`) and recreate them empty ([section 8](8-Instalar-un-GSI)). |
| **spd_dump: `unexpected response (0xffffffff)` / `written: 0xf8000`** | Boot ROM `vbmeta` write unstable; rejects the last block. | Retry; or better use fastbootd. With stable USB, it writes full (`0x100000`). |
| **`The unit size is wrong!`** in spd_dump | Geometry warning; sometimes the write goes in anyway, sometimes not. | Verify with `ro.boot.vbmeta.digest` whether it actually changed. |
| **Resetting the USB driver from Windows makes it worse** | `Disable/Enable-PnpDevice` leaves the device un-enumerated; the USB gadget doesn't come back on its own. | Don't do it. Power off ~20 s and reconnect. |
| **usbipd: `libusb_open_device failed`** | A stuck vhci port or a "Persisted" binding from a prior session. | `usbipd detach --all` + `usbip detach -p N` in WSL; retry. |

## Magisk roadblocks

- **Magisk v31 picked `metadata` as pre-init** → trouble (it's the encryption-keys
  partition). Use **v26.4** with `BOOTMODE=false`.
- **`su` gave "Permission denied" from adb** → the Magisk app wasn't installed or
  hadn't granted the shell. Install the **matching-version** app and grant in the
  window.
- **Magisk app as a "stub" (version 1.0)** → install the full v26.4 APK over it.

## `product` / `system_ext` roadblocks

One of the most stubborn (the "product dilemma"):

| What you do | What happens |
|---|---|
| Delete `product` outright | `init` waits for it (`fstab wait`) → **hangs** |
| Create a full empty 64 MB `product` | mounts empty but may **hide** the GSI's `/system/product` |
| **Create an empty 16 MB `product`** | **works**: the `fstab` mounts it, no hang, and the GSI uses its own |

## "My own" terminal mistakes (so you don't repeat them)

- **`adb push` from Git Bash rewrites the path** to `C:/Program Files/Git/...` →
  always `export MSYS_NO_PATHCONV=1`.
- **`mkdir -p /root/{a,b,c}`** doesn't work in Alpine's `sh` (busybox) → it creates
  a literal `{a,b,c}` folder.
- **`pkill -f "script.sh"`** can **kill your own SSH session** if the pattern
  matches your command line → use the bracket trick `scri[p]t.sh`.
- **Editing a script while it runs** → bash reads by byte offset and explodes
  (`line 114: ide: command not found`).
- **`grep -f "a\|b"` in ERE** → `\|` is a literal pipe, not alternation.
- **`docker cp source dest` nests** if the destination exists → delete first.

## The limit you have to accept

This device **doesn't record userspace panics** (`sysdumpdb` comes out empty,
there's no serial console). Debugging a userspace hang is nearly blind. The only
reliable diagnostic source is the **`uboot_log`** for what happens **before** the
kernel. Learn to read it (`scripts/verlog.sh` helps).

Next: [10 · Lessons →](10-Aprendizajes)

---
---

## Español

[English](#9--errors-and-roadblocks-the-catalog-of-pain) · **Español**

Esta es la sección que más pedí que se documentara. Cada línea aquí es un tropiezo
real que me costó tiempo, reinicios o un susto de brick. Si te pasa alguno, aquí
está la explicación y la salida.

## Topes de arranque (bootloop / cuelgue)

| Síntoma | Causa real | Solución |
|---|---|---|
| **Bootloop en el logo ZTE** | El bootloader **rechaza** el AVB. Casi siempre: firma inválida o `rollback_index` menor al esperado (0 en vez de 1). | Re-firmar con `--rollback_index 1` ([sección 6](6-La-Clave-Firma-AVB)). |
| **Congelado en el logo ZTE** (quieto) | Verity activo pero la imagen no cuadra, **o** simplemente primer arranque lento. | Si son <5 min, **espera**. Si no, revisa la firma del `system`. |
| **Cuelgue al final de la animación de Telcel** | Arranca el kernel pero **`/data` no monta/descifra**. Suele ser corrupción de `/data`/metadata tras mucho trajín. | `erase metadata` + `erase userdata` por fastbootd. |
| **Pantalla negra parpadeante al entrar a recovery** | El `vbmeta` inválido rompe hasta el recovery. | Reponer `vbmeta` de fábrica por boot ROM. |
| **ROM compilada daba bootloop** | Faltaba `TARGET_USES_64BIT_BINDER := true` (equipo `a64`). | Añadir esa bandera al device tree. |

### La distinción que hay que tener clarísima

- **Bucle = rechazo del bootloader** (problema de AVB/firma). Muere **antes** del
  kernel.
- **Cuelgue = ya pasó AVB**, el kernel arrancó y muere en userspace (verity de
  `system`, `/data`, o `fstab` esperando una partición).

No confundirlos ahorra horas.

## Topes con el "apagar verity"

- **`fastboot --disable-verity` se ignora** en este bootloader. Verity sigue
  activo. (Confirmado en el `uboot_log` y por usuarios de XDA.)
- **`fastboot --disable-verity` rompió la firma del vbmeta** → cuelgue en el
  logo. El flag toca el header y la firma deja de valer.
- **Conclusión:** no se apaga verity. Se **re-firma** para que lo acepte
  ([sección 6](6-La-Clave-Firma-AVB)).

## Topes de escritura (fastboot / boot ROM)

| Tope | Detalle | Salida |
|---|---|---|
| **El fastboot del bootloader cuelga el USB con `vbmeta`** | El serie pasa a `????????????`, todo da `Write to device failed (no link)`. | Usar **fastbootd** para vbmeta, no el fastboot del bootloader. |
| **`Not enough space to resize partition`** | El GSI no cabe en `super` con `product`/`system_ext` de fábrica. **También pasa si borraste las del slot equivocado**: el error nombra el slot (`Resizing 'system_a'` = tu slot activo es `a`). | Borrar `product_<slot>`/`system_ext_<slot>` del slot **ACTIVO** (`fastboot getvar current-slot`) y recrearlas vacías ([sección 8](8-Instalar-un-GSI)). |
| **spd_dump: `unexpected response (0xffffffff)` / `written: 0xf8000`** | Escritura de `vbmeta` por boot ROM inestable; rechaza el último bloque. | Reintentar; o mejor usar fastbootd. Con USB estable, escribe completo (`0x100000`). |
| **`The unit size is wrong!`** en spd_dump | Aviso de geometría; a veces la escritura entra igual, a veces no. | Verificar con `ro.boot.vbmeta.digest` si de verdad cambió. |
| **Reiniciar el driver USB desde Windows lo empeora** | `Disable/Enable-PnpDevice` deja el equipo sin enumerar; el gadget USB no vuelve solo. | No hacerlo. Apagar con Power ~20 s y reconectar. |
| **usbipd: `libusb_open_device failed`** | Queda un puerto vhci pegado o un enlace "Persisted" de una sesión anterior. | `usbipd detach --all` + `usbip detach -p N` en WSL; reintentar. |

## Topes con Magisk

- **Magisk v31 elegía `metadata` como pre-init** → problemas (es la partición de
  claves de cifrado). Usar **v26.4** con `BOOTMODE=false`.
- **`su` daba "Permission denied" desde adb** → la app de Magisk no estaba
  instalada o no había concedido al shell. Instalar la app **de la misma versión**
  y conceder en la ventana.
- **App de Magisk como "stub" (versión 1.0)** → instalar la APK completa v26.4
  encima.

## Topes de la partición `product` / `system_ext`

Este fue de los más tercos (el "dilema del product"):

| Qué se hace | Qué pasa |
|---|---|
| Borrar `product` del todo | `init` la espera (`fstab wait`) → **cuelga** |
| Crear `product` vacío de 64 MB completo | monta vacío pero puede **tapar** el `/system/product` del GSI |
| **Crear `product` vacío de 16 MB** | **funciona**: el `fstab` la monta, no cuelga, y el GSI usa el suyo |

## Errores "míos" de terminal (para que no los repitas)

- **`adb push` desde Git Bash traduce la ruta** a `C:/Program Files/Git/...` →
  siempre `export MSYS_NO_PATHCONV=1`.
- **`mkdir -p /root/{a,b,c}`** no funciona en el `sh` de Alpine (busybox) → crea
  una carpeta literal `{a,b,c}`.
- **`pkill -f "script.sh"`** puede **matar tu propia sesión SSH** si el patrón
  coincide con tu línea de comandos → usar truco de corchetes `scri[p]t.sh`.
- **Editar un script mientras corre** → bash lee por offset de bytes y explota
  (`line 114: ide: command not found`).
- **`grep -f "a\|b"` en ERE** → `\|` es un pipe literal, no alternación.
- **`docker cp origen destino` anida** si el destino existe → borrar antes.

## El límite que hay que aceptar

Este equipo **no registra los pánicos de userspace** (`sysdumpdb` sale vacío, no
hay consola serie). Depurar un cuelgue de userspace es casi a ciegas. La única
fuente fiable de diagnóstico es el **`uboot_log`** para lo que pasa **antes** del
kernel. Aprende a leerlo (`scripts/verlog.sh` ayuda).

Sigue a [10 · Aprendizajes →](10-Aprendizajes)
