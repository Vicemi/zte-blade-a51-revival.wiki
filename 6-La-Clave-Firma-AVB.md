# 6 · The key — AVB signing

**English** · [Español](#español)

This is **the most important page of the whole wiki**. If you understand this, you
understand why nothing booted before and why in the end everything worked. And
this was the lead **I brought** to the project (from XDA and a GitHub issue), the
one that unlocked everything after weeks of roadblocks.

## The mistake we were making: trying to "turn off" verity

The "normal" path to flash a modified boot or a GSI is to disable verification:

```
fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
```

On this device, **that doesn't work**, for two reasons I discovered the hard way:

1. **The bootloader ignores the "verity disabled" flag.** I confirmed it by
   reading the `uboot_log`: even with the flags set, it still runs full
   `avb_slot_verify`. (An XDA user had noted it: "--disable-verity doesn't disable
   AVB on this device".)
2. **Worse:** the fastboot flag modifies the `vbmeta` header, which **invalidates
   its signature**. And an invalid signature makes the bootloader reject it →
   **freeze on the logo or bootloop**.

So every attempt to "turn off verity" either broke the signature (bootloop) or was
ignored (verity still on → the GSI didn't match → freeze). Dead end.

## The solution: don't turn verification off, make it ACCEPT

The right idea, learned from **TomKing062's** work and the XDA thread:

> Instead of asking the bootloader **not to verify**, we give it an AVB
> description that **does match** our modified image, **signed with a known key**
> (TomKing062's). Since the bootloader is unlocked, it **tolerates** the key not
> being ZTE's, and accepts the image.

It's exactly what their root method does: they don't disable verity, they
**re-sign the boot**.

### The keys

TomKing062 publishes the AVB signing keys (AVB test keys) at:
> github.com/TomKing062/vendor_sprd_proprietories-source_packimage
> (folder `sign_image/config-unisoc`)

In this repo they're in `firma/` (`rsa4096_vbmeta.pem`, `rsa4096_boot.pem`). They
are **publicly-available test keys**, not secret — anyone has them; the unlocked
bootloader tolerates them.

## How it's applied (two cases)

### Case A — a modified `boot` (for root)

`magiskboot` keeps the AVB footer when patching, but the hash no longer matches.
Re-sign with `avbtool`, setting the **correct rollback index** (here **1**) and the
same props as the factory boot:

```bash
avbtool add_hash_footer \
  --image boot-magisk.img \
  --partition_name boot --partition_size 67108864 \
  --key rsa4096_boot.pem --algorithm SHA256_RSA4096 \
  --rollback_index 1 \
  --prop com.android.build.boot.fingerprint:<YOUR_BOOT_FINGERPRINT> \
  --prop com.android.build.boot.os_version:11 \
  --salt <YOUR_BOOT_SALT>
```

Get `<FINGERPRINT>` and `<SALT>` from the factory boot with
`avbtool info_image --image boot_b.img`.

### Case B — a GSI's `system` (to install the ROM)

Here the trick is different and more elegant. The GSI **already comes signed** and
carries its own **hashtree** (the dm-verity hash tree). What's needed is for the
device's `vbmeta_system` partition to **describe that hashtree**, so `init` sets up
dm-verity with the GSI's correct hash and verifies OK:

```bash
avbtool make_vbmeta_image \
  --include_descriptors_from_image <GSI>.img \
  --rollback_index 1 --padding_size 1048576 \
  --algorithm SHA256_RSA4096 --key rsa4096_vbmeta.pem \
  --output vbmeta_system_gsi.img
```

`--include_descriptors_from_image` **copies the GSI's hashtree descriptor** (with
its Root Digest and salt) into the new `vbmeta_system`. Flash that to
`vbmeta_system`, leave the main `vbmeta` from **factory** (verity ON, valid top),
and the GSI passes verification.

## The three signing traps (each cost me an attempt)

1. **rollback index.** If you sign with `rollback_index 0` and the device expects
   `1` (anti-rollback, stored in RPMB), the bootloader **rejects it → bootloop**.
   Always `--rollback_index 1`.
2. **The signature must be valid.** A `vbmeta` with the header edited by hand but
   not re-signed = broken signature = freeze on the logo. You must actually
   re-sign.
3. **Each modified partition needs its own coherent vbmeta.** If you change
   `system` **and** `product`, both need their verification to match (or the empty
   partition not to matter — see [section 8](8-Instalar-un-GSI)).

## How to know a vbmeta write "took"

Don't trust the tool's messages. The bootloader computes `ro.boot.vbmeta.digest`
on every boot over the vbmeta chain. **If it doesn't change, the vbmeta didn't
change:**

```bash
adb shell getprop ro.boot.vbmeta.digest
```

Next: [7 · Root with Magisk →](7-Root-con-Magisk)

---
---

## Español

[English](#6--the-key--avb-signing) · **Español**

Esta es **la sección más importante de toda la wiki**. Si entiendes esto,
entiendes por qué antes nada arrancaba y por qué al final todo funcionó. Y esta
fue la pista que **yo traje** al proyecto (desde XDA y un issue de GitHub), la que
lo destrabó todo después de semanas de topes.

## El error que cometíamos: intentar "apagar" verity

El camino "normal" para meter un boot modificado o un GSI es desactivar la
verificación:

```
fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
```

En este equipo, **eso no funciona**, por dos motivos que descubrí a fuerza de
golpes:

1. **El bootloader ignora el flag de "verity desactivado".** Lo confirmé leyendo
   el `uboot_log`: aunque pongas los flags, sigue corriendo `avb_slot_verify`
   completo. (Un usuario de XDA ya lo había notado: "--disable-verity no desactiva
   el AVB en este equipo").
2. **Peor aún:** el flag de fastboot modifica el header del `vbmeta`, lo que
   **invalida su firma**. Y una firma inválida hace que el bootloader lo rechace
   → **cuelgue en el logo o bootloop**.

Es decir: cada intento de "apagar verity" o rompía la firma (bootloop) o era
ignorado (verity seguía activo → el GSI no cuadraba → cuelgue). Callejón sin
salida.

## La solución: no apagar la verificación, hacer que la ACEPTE

La idea correcta, que aprendí del trabajo de **TomKing062** y del hilo de XDA:

> En vez de pedirle al bootloader que **no verifique**, le damos una descripción
> AVB que **sí cuadra** con nuestra imagen modificada, **firmada con una clave
> conocida** (la de TomKing062). Como el bootloader está desbloqueado, **tolera**
> que la clave no sea la de ZTE, y acepta la imagen.

Es exactamente lo mismo que hace su método de root: no desactivan verity, **re-
firman el boot**.

### Las claves

TomKing062 publica las claves de firma de AVB (test keys) en:
> github.com/TomKing062/vendor_sprd_proprietories-source_packimage
> (carpeta `sign_image/config-unisoc`)

En este repo van en `firma/` (`rsa4096_vbmeta.pem`, `rsa4096_boot.pem`). Son
**test keys disponibles públicamente**, no secretas — cualquiera las tiene; el
bootloader desbloqueado las tolera.

## Cómo se aplica (dos casos)

### Caso A — un `boot` modificado (para root)

`magiskboot` conserva el pie AVB al parchear, pero el hash ya no cuadra. Se
re-firma con `avbtool`, poniendo el **rollback index correcto** (aquí **1**) y
los mismos props del boot de fábrica:

```bash
avbtool add_hash_footer \
  --image boot-magisk.img \
  --partition_name boot --partition_size 67108864 \
  --key rsa4096_boot.pem --algorithm SHA256_RSA4096 \
  --rollback_index 1 \
  --prop com.android.build.boot.fingerprint:<FINGERPRINT_DE_TU_BOOT> \
  --prop com.android.build.boot.os_version:11 \
  --salt <SALT_DE_TU_BOOT>
```

El `<FINGERPRINT>` y el `<SALT>` los sacas del boot de fábrica con
`avbtool info_image --image boot_b.img`.

### Caso B — un `system` de GSI (para instalar la ROM)

Aquí el truco es distinto y más elegante. El GSI **ya viene firmado** y trae su
propio **hashtree** (el árbol de hashes de dm-verity). Lo que hace falta es que la
partición `vbmeta_system` del equipo **describa ese hashtree**, para que `init`
monte dm-verity con el hash correcto del GSI y lo verifique OK:

```bash
avbtool make_vbmeta_image \
  --include_descriptors_from_image <GSI>.img \
  --rollback_index 1 --padding_size 1048576 \
  --algorithm SHA256_RSA4096 --key rsa4096_vbmeta.pem \
  --output vbmeta_system_gsi.img
```

`--include_descriptors_from_image` **copia el descriptor hashtree del GSI**
(con su Root Digest y su salt) al nuevo `vbmeta_system`. Se flashea eso en
`vbmeta_system`, se deja el `vbmeta` principal de **fábrica** (verity ON, top
válido), y el GSI pasa la verificación.

## Las tres trampas de la firma (que me costaron un intento cada una)

1. **rollback index.** Si firmas con `rollback_index 0` y el equipo espera `1`
   (anti-rollback, guardado en RPMB), el bootloader lo **rechaza → bootloop**.
   Siempre `--rollback_index 1`.
2. **La firma debe ser válida.** Un `vbmeta` con el header tocado a mano pero sin
   re-firmar = firma rota = cuelgue en el logo. Hay que re-firmar de verdad.
3. **Cada partición modificada necesita su propio vbmeta coherente.** Si cambias
   `system` **y** `product`, ambos necesitan que su verificación cuadre (o que la
   partición vacía no importe — ver [sección 8](8-Instalar-un-GSI)).

## Cómo saber si una escritura de vbmeta "entró" de verdad

No te fíes de los mensajes de la herramienta. El bootloader calcula
`ro.boot.vbmeta.digest` en cada arranque sobre la cadena de vbmeta. **Si no
cambia, el vbmeta no cambió:**

```bash
adb shell getprop ro.boot.vbmeta.digest
```

Sigue a [7 · Root con Magisk →](7-Root-con-Magisk)
