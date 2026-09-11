# 2 · The device

**English** · [Español](#español)

## Spec sheet

| | |
|---|---|
| Marketing name | ZTE Blade A51 |
| Board name | **P963F60** |
| SoC | **Unisoc SC9863A** (`s9863a1h10_go_32b`) |
| CPU | 8× Cortex-A55 |
| Kernel | Linux **4.14.193**, **32-bit ARM** (`CONFIG_ARM=y`, `uname` = `armv7l`) |
| RAM | ~1.9 GB |
| Stock Android | **11 (Go edition)** |
| Reference firmware | **V1.13** (`TEL_MX_ZTE_Blade_A51V1.13`) |
| Panel | `lcd_icnl9911c_skyworth_mipi_hd` (720×1600) |
| Bootloader | u-boot 2015.07 (sharkl3) |

## Why this device is special (and hard)

If you come from rooting/porting on "normal" Qualcomm or MediaTek devices, forget
several things. Here are the quirks that shaped the whole project:

### 1. It's `a64` (arm32_binder64)

The userspace is **32-bit** (`armeabi-v7a`), but the binder (Android's IPC) is
**64-bit**. This is called **`a64`** or **`arm32_binder64`**.

Practical consequence: **only `a64`-type GSIs work**, which are few and from
specific maintainers (TrebleDroid, AndyYan, phhusson). A normal `arm` GSI or an
`arm64` one won't boot. Also, to compile you need
`TARGET_USES_64BIT_BINDER := true` (kernel 4.14 dropped
`CONFIG_ANDROID_BINDER_IPC_32BIT`).

### 2. AVB (Android Verified Boot) is enforced EVEN with the bootloader unlocked

This is **the central trap of the project**. On a normal Android, unlocking the
bootloader makes it ignore image verification. **Not here.** This Unisoc u-boot
runs `avb_slot_verify` fully on every boot, and **the `--disable-verity` flag
does NOT disable anything** (it's ignored).

If you modify boot or system, the AVB signature no longer matches and the device
**bootloops or freezes on the logo**. For a long time we didn't know this was the
reason. The solution is in [section 6](6-La-Clave-Firma-AVB): instead of turning
verification off, you **re-sign** so it accepts.

### 3. Dynamic partitions + Virtual A/B

- `system`, `vendor`, `product`, `system_ext` live inside a logical `super` of
  **2936012800 bytes (2800 MiB)**.
- There are A/B slots, but it's **Virtual A/B**: the active slot is `_b` and `_a`
  barely exists as a separate partition.
- `super` is nearly full from the factory, which complicates fitting large GSIs
  (see [section 8](8-Instalar-un-GSI)).

### 4. recovery-as-boot

There's no separate `recovery` partition. Recovery lives **inside the `boot`
ramdisk**. So restoring a `boot` that doesn't work also takes down recovery.

### 5. Bootloader fastboot is unstable; fastbootd works

- The **bootloader fastboot** (low mode) **hangs the USB** when writing `vbmeta`
  (the serial becomes `????????????` and everything gives `no link`). Writing
  `boot` does work.
- **fastbootd** (userspace fastboot, entered via recovery → "Enter fastboot") is
  **reliable** for writing any partition, including the logical ones in `super`.
  **This is the good path to install GSIs.**
- The **boot ROM** (`spd_dump`, with VOL+ and VOL− and the phone off) is always
  available as a last resort, though its `vbmeta` writes are sometimes unstable.

### 6. No serial console, no reliable panic log

When something hangs in userspace, the device **saves nothing useful**:
`sysdumpdb` comes out empty (u-boot itself says `mini_dump_allow: 0`). This makes
debugging a hang very hard. The only thing that gives information is the
**`uboot_log`** (partition `uboot_log`), which records what the bootloader does
before handing control to the kernel. Reading it was key to understanding the
bootloops.

Next: [3 · Tools and environment →](3-Herramientas-y-Entorno)

---
---

## Español

[English](#2--the-device) · **Español**

## Ficha técnica

| | |
|---|---|
| Modelo comercial | ZTE Blade A51 |
| Nombre de placa | **P963F60** |
| SoC | **Unisoc SC9863A** (`s9863a1h10_go_32b`) |
| CPU | 8× Cortex-A55 |
| Kernel | Linux **4.14.193**, **ARM de 32 bits** (`CONFIG_ARM=y`, `uname` = `armv7l`) |
| RAM | ~1.9 GB |
| Android de fábrica | **11 (Go edition)** |
| Firmware de referencia | **V1.13** (`TEL_MX_ZTE_Blade_A51V1.13`) |
| Panel | `lcd_icnl9911c_skyworth_mipi_hd` (720×1600) |
| Bootloader | u-boot 2015.07 (sharkl3) |

## Por qué este equipo es especial (y difícil)

Si vienes de rootear/portar en equipos Qualcomm o MediaTek "normales", olvida
varias cosas. Aquí van las particularidades que definieron todo el proyecto:

### 1. Es `a64` (arm32_binder64)

El userspace es de **32 bits** (`armeabi-v7a`), pero el binder (la IPC de
Android) es de **64 bits**. Esto se llama **`a64`** o **`arm32_binder64`**.

Consecuencia práctica: **solo sirven GSIs de tipo `a64`**, que son pocos y de
mantenedores concretos (TrebleDroid, AndyYan, phhusson). Un GSI `arm` normal o
`arm64` no arranca. Además, para compilar hace falta
`TARGET_USES_64BIT_BINDER := true` (el kernel 4.14 quitó
`CONFIG_ANDROID_BINDER_IPC_32BIT`).

### 2. AVB se aplica AUNQUE el bootloader esté desbloqueado

Esta es **la trampa central del proyecto**. En un Android normal, desbloquear el
bootloader hace que ignore la verificación de las imágenes. **Aquí NO.** Este
u-boot de Unisoc corre `avb_slot_verify` completo en cada arranque, y **el flag
`--disable-verity` NO desactiva nada** (lo ignora).

Si modificas boot o system, la firma AVB deja de cuadrar y el equipo **hace
bootloop o se cuelga en el logo**. Durante mucho tiempo no supimos que este era
el motivo. La solución está en la [sección 6](6-La-Clave-Firma-AVB): en vez de
apagar la verificación, hay que **re-firmar** para que la acepte.

### 3. Particiones dinámicas + Virtual A/B

- El `system`, `vendor`, `product`, `system_ext` viven dentro de un `super`
  lógico de **2936012800 bytes (2800 MiB)**.
- Hay slots A/B, pero es **Virtual A/B**: el slot activo es `_b` y el `_a` casi
  no existe como partición separada.
- El `super` está casi lleno de fábrica, lo que complica meter GSIs grandes
  (ver [sección 8](8-Instalar-un-GSI)).

### 4. recovery-as-boot

No hay partición `recovery` separada. El recovery vive **dentro del ramdisk del
`boot`**. Por eso, reponer un `boot` que no arranca también te tumba el recovery.

### 5. El fastboot del bootloader es inestable; fastbootd sí funciona

- El **fastboot del bootloader** (modo bajo) **cuelga el USB** al escribir
  `vbmeta` (el serie pasa a `????????????` y todo da `no link`). Escribir `boot`
  sí funciona.
- **fastbootd** (el fastboot en espacio de usuario, se entra por recovery →
  "Enter fastboot") es **fiable** para escribir cualquier partición, incluidas
  las lógicas del `super`. **Esta es la vía buena para instalar GSIs.**
- El **boot ROM** (`spd_dump`, con VOL+ y VOL− y el equipo apagado) siempre está
  disponible como último recurso, aunque sus escrituras de `vbmeta` son a veces
  inestables.

### 6. No hay consola serie ni registro fiable de pánicos

Cuando algo se cuelga en userspace, el equipo **no guarda nada útil**:
`sysdumpdb` sale vacío (el propio u-boot dice `mini_dump_allow: 0`). Esto hace
que depurar un cuelgue sea muy difícil. Lo único que sí da información es el
**`uboot_log`** (partición `uboot_log`), que registra lo que hace el bootloader
antes de entregar el control al kernel. Leerlo fue clave para entender los
bootloops.

Sigue a [3 · Herramientas y entorno →](3-Herramientas-y-Entorno)
