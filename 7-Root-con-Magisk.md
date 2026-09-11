# 7 · Root with Magisk

**English** · [Español](#español)

With the signing technique from [section 6](6-La-Clave-Firma-AVB), root was almost
straightforward. These are the details that matter on **this** device.

## Use Magisk v26.4 (not the latest)

I used **Magisk v26.4**, not v31, for good reasons:

- It ships the classic **`magisk32`** binary, correct for a 32-bit userspace.
- Its `magiskinit` is contemporary with the Android 11 / kernel 4.14.
- With `BOOTMODE=false` it does **not** pick `metadata` as pre-init storage. (v31
  picked `metadata`, which on this device is exactly the encryption-keys partition
  — and touching it caused trouble.)

## Patch parameters (deduced from the device, not assumed)

I checked each flag against the real device before patching:

| Flag | Value | Why |
|---|---|---|
| `KEEPVERITY` | `true` | `/` is system-as-root (`/dev/block/dm-*`) |
| `KEEPFORCEENCRYPT` | `true` | `ro.crypto.state=encrypted`, type `file` (FBE) |
| `PATCHVBMETAFLAG` | `false` | a `vbmeta` partition exists |
| `RECOVERYMODE` | `false` | recovery lives inside the boot ramdisk |
| `LEGACYSAR` | `false` | dynamic partitions |

> The three `Failed to patch` on the DTB while patching are **correct**: with
> `KEEPVERITY=true` we don't want it touching the `fstab`.

## The steps

1. **Patch the factory boot** with the Magisk v26.4 binaries. It can be done
   entirely from the PC over adb, without the app: extract the `.so` from the APK,
   push them to `/data/local/tmp` and run:
   ```bash
   ASH_STANDALONE=1 ./busybox sh ./boot_patch.sh boot.img
   ```
   with the variables above exported.
2. **Re-sign** the patched boot (Case A of [section 6](6-La-Clave-Firma-AVB)).
3. **Flash** via fastboot: `fastboot flash boot_b boot-magisk-signed.img`. (`boot`
   can be written via the bootloader fastboot; it's `vbmeta` that's a problem
   there.)
4. **Boot.** The first boot does **one** reboot (normal for Magisk) and enters.
   It's not a bootloop.
5. **Install the Magisk app** that **matches** the core (v26.4) so it can manage
   su permissions. Open it once, and when you request `su` from adb, **grant it in
   the window** on the phone.

## Removing Android Go mode (bonus)

With root, you can disable Go mode, which is what caps split screen and "display
over other apps":

- Live: `resetprop ro.config.low_ram false`.
- Permanent: a **Magisk module** with a `system.prop` setting
  `ro.config.low_ram=false`, and a `post-fs-data.sh` doing the `resetprop`.

> Honest warning: removing Go mode **adds features but uses more RAM**, not less.
> On 1.9 GB it shows. If it feels tight, disable the module and go back to Go
> behavior while keeping root.

## Rollback

Restoring the factory boot removes root:
```bash
fastboot flash boot_b boot_b.img   # from your V1.13 backup
```

Next: [8 · Install a GSI →](8-Instalar-un-GSI)

---
---

## Español

[English](#7--root-with-magisk) · **Español**

Con la técnica de firma de la [sección 6](6-La-Clave-Firma-AVB), el root fue casi
directo. Estos son los detalles que importan en **este** equipo.

## Usa Magisk v26.4 (no la última)

Usé **Magisk v26.4** y no la v31, por buenas razones:

- Trae el binario **`magisk32`** clásico, correcto para un userspace de 32 bits.
- Su `magiskinit` es contemporáneo del Android 11 / kernel 4.14.
- Con `BOOTMODE=false` **no elige `metadata`** como partición de pre-init.
  (La v31 elegía `metadata`, que en este equipo es justo la partición de las
  claves de cifrado — y tocarla daba problemas.)

## Parámetros de parcheo (deducidos del equipo, no supuestos)

Comprobé cada bandera contra el equipo real antes de parchear:

| Bandera | Valor | Por qué |
|---|---|---|
| `KEEPVERITY` | `true` | `/` es system-as-root (`/dev/block/dm-*`) |
| `KEEPFORCEENCRYPT` | `true` | `ro.crypto.state=encrypted`, tipo `file` (FBE) |
| `PATCHVBMETAFLAG` | `false` | existe partición `vbmeta` |
| `RECOVERYMODE` | `false` | recovery va dentro del ramdisk de boot |
| `LEGACYSAR` | `false` | particiones dinámicas |

> Los tres `Failed to patch` del DTB al parchear son **correctos**: con
> `KEEPVERITY=true` no queremos que toque el `fstab`.

## Los pasos

1. **Parchear el boot de fábrica** con los binarios de Magisk v26.4. Se puede
   hacer entero desde el PC por adb, sin usar la app: extraer los `.so` de la
   APK, empujarlos a `/data/local/tmp` y correr:
   ```bash
   ASH_STANDALONE=1 ./busybox sh ./boot_patch.sh boot.img
   ```
   con las variables de arriba exportadas.
2. **Re-firmar** el boot parcheado (Caso A de la [sección 6](6-La-Clave-Firma-AVB)).
3. **Flashear** por fastboot: `fastboot flash boot_b boot-magisk-firmado.img`.
   (El `boot` sí se puede escribir por el fastboot del bootloader; es el `vbmeta`
   el que da problemas ahí.)
4. **Arranca.** El primer arranque hace **un** reinicio (normal de Magisk) y
   entra. No es bootloop.
5. **Instalar la app de Magisk** que **coincida** con el núcleo (v26.4) para que
   pueda gestionar los permisos su. Abrirla una vez, y cuando pidas `su` desde
   adb, **conceder en la ventana** del móvil.

## Quitar el modo Android Go (bonus)

Con root, se puede desactivar el modo Go, que es lo que capa la pantalla dividida
y "mostrar sobre otras apps":

- En caliente: `resetprop ro.config.low_ram false`.
- Permanente: un **módulo Magisk** con un `system.prop` que ponga
  `ro.config.low_ram=false`, y un `post-fs-data.sh` que haga el `resetprop`.

> Aviso honesto: quitar el modo Go **añade funciones pero gasta más RAM**, no
> menos. En 1.9 GB se nota. Si va justo, se desactiva el módulo y vuelves al
> comportamiento Go conservando el root.

## Vuelta atrás

Reponer el boot de fábrica quita el root:
```bash
fastboot flash boot_b boot_b.img   # el de tu respaldo V1.13
```

Sigue a [8 · Instalar un GSI →](8-Instalar-un-GSI)
