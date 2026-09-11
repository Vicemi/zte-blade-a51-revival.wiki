# 4 · Bootloader unlock

**English** · [Español](#español)

These Unisoc bootloaders don't unlock with the normal `fastboot flashing unlock`.
It's done with **TomKing062's** work, which exploits a boot ROM vulnerability
(**CVE-2022-38694**) to unlock.

> Repo: **github.com/TomKing062/CVE-2022-38694_unlock_bootloader**

I won't re-explain his tool here (his repo documents it well and he maintains it).
The conceptual summary:

1. Enter the **boot ROM** (phone off, VOL+ and VOL−, connect USB).
2. His tool writes a patched `splloader`/FDL that allows unlocking.
3. The bootloader ends up **unlocked** (`ro.boot.flash.locked = 0`,
   `verifiedbootstate = orange`).

## The important thing I learned about the "unlocked" state here

Unlocked on this device does **NOT** mean "the bootloader ignores verification".
It means something subtler, which is the basis of the whole project:

- The bootloader **still runs full AVB**.
- When an image is signed with a key that is **not** ZTE's, the bootloader
  detects it and gives an error like:
  `Public key used to sign data does not match key in chain partition descriptor`.
- **But because it's unlocked, it TOLERATES that error and continues** (that's why
  a boot re-signed with another key boots).

That tolerance is what makes everything else possible: we can sign our images with
a known public key (TomKing062's) and the bootloader accepts them because it's
unlocked. What it does **not** tolerate is a **broken** signature or a
`rollback index` lower than expected — that does bootloop. See
[section 6](6-La-Clave-Firma-AVB) and [section 9](9-Errores-y-Topes).

## Verify it's unlocked

```bash
adb shell getprop ro.boot.flash.locked        # -> 0
adb shell getprop ro.boot.verifiedbootstate   # -> orange
adb shell getprop ro.boot.vbmeta.device_state # -> unlocked
```

Next: [5 · Full backup →](5-Respaldo-Completo)

---
---

## Español

[English](#4--bootloader-unlock) · **Español**

El bootloader de estos Unisoc no se desbloquea con el `fastboot flashing unlock`
normal. Se hace con el trabajo de **TomKing062**, que aprovecha una
vulnerabilidad del boot ROM (**CVE-2022-38694**) para desbloquear.

> Repo: **github.com/TomKing062/CVE-2022-38694_unlock_bootloader**

No voy a re-explicar su herramienta aquí (su repo lo documenta bien y lo mantiene
él). El resumen conceptual:

1. Se entra al **boot ROM** (equipo apagado, VOL+ y VOL−, conectar USB).
2. Su herramienta escribe un `splloader`/FDL parcheado que permite el desbloqueo.
3. Queda el bootloader **desbloqueado** (`ro.boot.flash.locked = 0`,
   `verifiedbootstate = orange`).

## Lo importante que aprendí sobre el estado "desbloqueado" aquí

Desbloqueado en este equipo **NO** significa "el bootloader ignora la
verificación". Significa una cosa más sutil, que es la base de todo el proyecto:

- El bootloader **sigue corriendo AVB completo**.
- Cuando una imagen está firmada con una clave que **no** es la de ZTE, el
  bootloader lo detecta y da un error tipo:
  `Public key used to sign data does not match key in chain partition descriptor`.
- **Pero al estar desbloqueado, TOLERA ese error y continúa** (por eso arranca un
  boot re-firmado con otra clave).

Esta tolerancia es la que permite todo lo demás: podemos firmar nuestras
imágenes con una clave pública conocida (la de TomKing062), y el bootloader las
acepta porque está desbloqueado. Lo que **no** tolera es una firma **rota** o un
`rollback index` menor al esperado — ahí sí hace bootloop. Ver
[sección 6](6-La-Clave-Firma-AVB) y [sección 9](9-Errores-y-Topes).

## Verificar que quedó desbloqueado

```bash
adb shell getprop ro.boot.flash.locked        # -> 0
adb shell getprop ro.boot.verifiedbootstate   # -> orange
adb shell getprop ro.boot.vbmeta.device_state # -> unlocked
```

Sigue a [5 · Respaldo completo →](5-Respaldo-Completo)
