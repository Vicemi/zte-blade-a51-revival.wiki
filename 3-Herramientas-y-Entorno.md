# 3 · Tools and environment

**English** · [Español](#español)

I did all of this from **Windows**, leaning on **WSL2** (Ubuntu) for the Linux
tools. Here's what you need.

## Software

| Tool | For | Where |
|---|---|---|
| **platform-tools** (adb + fastboot) | talk to the device in Android/fastboot | developer.android.com |
| **spd_dump** | read/write partitions via the Unisoc **boot ROM** | github.com/ilyakurdyukov/spreadtrum_flash |
| **usbipd-win** + **WSL2** | pass the device's USB to WSL for `spd_dump` | github.com/dorssel/usbipd-win |
| **avbtool** | sign/inspect AVB images | from AOSP (`external/avb`); a copy is in `firma/` |
| **Magisk** (v26.4) | root | github.com/topjohnwu/Magisk |
| **Python 3** | run avbtool and the analysis scripts | python.org |
| **lpunpack / lpmake** (optional) | unpack/repack `super` | from AOSP |

> **Note on Magisk**: I used **v26.4**, not the latest (v31). v26.4 is
> contemporary with Android 11, ships the classic `magisk32` binary (32-bit) and
> doesn't pick the `metadata` partition as pre-init storage (which causes trouble
> on this device). See [section 7](7-Root-con-Magisk).

## The three flashing modes, and when to use each

Picking the right one saves a lot of pain:

### fastbootd (the good one for GSIs)

- Enter: with the device on, `adb reboot fastboot`; or if it won't boot, enter
  **recovery** (VOL- and Power) → menu → **"Enter fastboot"**.
  - Reference video for entering recovery:
    https://www.youtube.com/watch?v=uvh23sqrP30 — **note:** we only use it to reach
    recovery and pick **"Enter fastboot"**. The wipe cache / factory reset shown in
    the video is **not** needed for our process.
- Check: `fastboot getvar is-userspace` → `yes`.
- Use for: flashing `system`, `vbmeta`, `vbmeta_system`, creating/deleting logical
  partitions in `super`, `erase`. **It's reliable.**

### boot ROM / spd_dump (last resort)

- Enter: phone **fully off** → hold **VOL+ and VOL−** → connect USB without
  releasing them. The screen stays black (normal).
- Use for: read/write any partition when the device **won't even reach fastboot**.
  It's the path the backup was taken with.
- Careful: its `vbmeta` writes are sometimes unstable (see
  [section 9](9-Errores-y-Topes)). Reads are reliable.

### bootloader fastboot (the problematic one)

- Enter: `adb reboot bootloader`.
- **Avoid it for `vbmeta`**: it hangs the USB. Only use it for `boot` if you don't
  have fastbootd handy.

## A golden tip with WSL + Git Bash

If you use Git Bash on Windows, **always export** this before talking to adb:

```bash
export MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL='*'
```

Without it, Git Bash turns `/data/local/tmp` into
`C:/Program Files/Git/data/local/tmp` and `adb push` fails silently (it says "1
file pushed" on one line and the real error on the next). It cost me time.

Next: [4 · Bootloader unlock →](4-Desbloqueo-del-Bootloader)

---
---

## Español

[English](#3--tools-and-environment) · **Español**

Todo esto lo hice desde **Windows**, apoyándome en **WSL2** (Ubuntu) para las
herramientas de Linux. Aquí está lo que necesitas.

## Software

| Herramienta | Para qué | Dónde |
|---|---|---|
| **platform-tools** (adb + fastboot) | hablar con el equipo en Android/fastboot | developer.android.com |
| **spd_dump** | leer/escribir particiones por el **boot ROM** de Unisoc | github.com/ilyakurdyukov/spreadtrum_flash |
| **usbipd-win** + **WSL2** | pasar el USB del equipo a WSL para `spd_dump` | github.com/dorssel/usbipd-win |
| **avbtool** | firmar/inspeccionar imágenes AVB | del AOSP (`external/avb`); copia en `firma/` |
| **Magisk** (v26.4) | root | github.com/topjohnwu/Magisk |
| **Python 3** | correr avbtool y los scripts de análisis | python.org |
| **lpunpack / lpmake** (opcional) | desarmar/armar el `super` | del AOSP |

> **Nota sobre Magisk**: usé la **v26.4** y no la última (v31). La v26.4 es
> contemporánea de Android 11, trae el binario `magisk32` clásico (32 bits) y no
> elige la partición `metadata` como almacén pre-init (que en este equipo causa
> problemas). Ver [sección 7](7-Root-con-Magisk).

## Los tres modos de flasheo, y cuándo usar cada uno

Elegir el correcto ahorra muchísimo dolor:

### fastbootd (la buena para GSIs)

- Se entra: con el equipo encendido, `adb reboot fastboot`; o si no arranca,
  **recovery** (VOL- y Power) → menú → **"Enter fastboot"**.
  - Video de referencia para entrar a recovery:
    https://www.youtube.com/watch?v=uvh23sqrP30 — **ojo:** solo lo usamos para
    llegar a recovery y elegir **"Enter fastboot"**. El wipe cache / borrado que
    hacen en el video **no** hace falta para nuestro proceso.
- Se comprueba: `fastboot getvar is-userspace` → `yes`.
- Sirve para: flashear `system`, `vbmeta`, `vbmeta_system`, crear/borrar
  particiones lógicas del `super`, `erase`. **Es fiable.**

### boot ROM / spd_dump (el último recurso)

- Se entra: equipo **apagado del todo** → mantener **VOL+ y VOL−** → conectar
  el USB sin soltarlas. La pantalla queda negra (es normal).
- Sirve para: leer/escribir cualquier partición cuando el equipo **no arranca ni
  a fastboot**. Es la vía por la que se hizo el respaldo.
- Cuidado: sus escrituras de `vbmeta` son a veces inestables (ver
  [sección 9](9-Errores-y-Topes)). Las lecturas son fiables.

### fastboot del bootloader (el problemático)

- Se entra: `adb reboot bootloader`.
- **Evítalo para `vbmeta`**: cuelga el enlace USB. Solo úsalo para `boot` si no
  tienes fastbootd a mano.

## Un consejo de oro con WSL + Git Bash

Si usas Git Bash en Windows, **exporta siempre** esto antes de hablar con adb:

```bash
export MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL='*'
```

Sin esto, Git Bash convierte `/data/local/tmp` en
`C:/Program Files/Git/data/local/tmp` y el `adb push` falla en silencio (te dice
"1 file pushed" en una línea y el error real en la siguiente). Me costó tiempo
darme cuenta.

Sigue a [4 · Desbloqueo del bootloader →](4-Desbloqueo-del-Bootloader)
