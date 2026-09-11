# ZTE Blade A51 (P963F60) — Revive it, root it, and give it a decent Android

**English** · [Español](#español)

Welcome to this project's wiki. Here is **everything** I learned reviving and
modifying a ZTE Blade A51 (Unisoc SC9863A, `P963F60`), from scratch and through
trial and error, until I got it running **LineageOS 20 (Android 13) with Google
Play and root**.

I'm an Android developer — I build Android apps with Android Studio and Flutter,
and I also work as a programmer, graphic designer, video editor, music composer
and web developer (portfolio: [vicemi.dev](https://vicemi.dev)). I had done a port
before — CyanogenMod on a Samsung J1 — but I hadn't touched porting in a long
time; I usually just flashed community-made ports. This time there was **nothing**
for this phone, so I took it on myself, through a lot of struggle, because many
things have changed since then — this time using **LineageOS**, CyanogenMod's
successor. I document every stumble so it costs you hours, not weeks.

> ⚠️ **Warning**: everything here modifies critical partitions. You can
> soft-brick the phone (it happened to me many times). It's all recoverable if
> you follow the backups, but **do it at your own risk**. I'm not responsible for
> your device.

## Where to start

| If you want to... | Go to |
|---|---|
| Understand the story and why it was hard | [1 · The story](1-La-Historia) |
| Know what device this is and why it's special | [2 · The device](2-El-Dispositivo) |
| The tools and environment | [3 · Tools and environment](3-Herramientas-y-Entorno) |
| Unlock the bootloader | [4 · Bootloader unlock](4-Desbloqueo-del-Bootloader) |
| Take a full backup | [5 · Full backup](5-Respaldo-Completo) |
| **The key findings** | [★ Key findings](Hallazgos-Clave) |
| **The key to everything: AVB signing** | [6 · The key — AVB signing](6-La-Clave-Firma-AVB) |
| Root with Magisk | [7 · Root with Magisk](7-Root-con-Magisk) |
| Install a GSI / LineageOS | [8 · Install a GSI](8-Instalar-un-GSI) |
| **Every error and roadblock** | [9 · Errors and roadblocks](9-Errores-y-Topes) |
| What I learned | [10 · Lessons](10-Aprendizajes) |
| Credits and sources | [11 · Credits](11-Creditos) |

The **quick install guide** is in the [repo README](https://github.com/Vicemi/zte-blade-a51-revival#readme).
This wiki is the long detail, with the why behind each step.

## What was achieved

- ✅ Full, verified backup of the **V1.13** firmware (62 partitions).
- ✅ **Permanent root** with Magisk.
- ✅ First **GSI** to boot on this device: TrebleDroid AOSP a64 (Android 13).
- ✅ **LineageOS 20 (Android 13) with Google Play Store** working.
- ✅ Discovered **why** no ROM booted before, and how to fix it (AVB signing —
  see [section 6](6-La-Clave-Firma-AVB)).
- ✅ All telephony, WiFi and hardware still work with the stock vendor.

## What is NOT shared (privacy)

The published backups **exclude** the partitions with personal data: IMEI,
calibration, MAC addresses, serial number and device keys (`l_fixnv*`,
`l_deltanv`, `l_runtimenv*`, `prodnv`, `persist`, `ztepersist`, `miscdata`,
`ztecfg`, `teecfg`). Those are **unique to each phone** and must not be flashed on
another. See [5 · Full backup](5-Respaldo-Completo).

---
---

## Español

[English](#zte-blade-a51-p963f60--revive-it-root-it-and-give-it-a-decent-android) · **Español**

Bienvenido a la wiki de este proyecto. Aquí está **todo** lo que aprendí
reviviendo y modificando un ZTE Blade A51 (Unisoc SC9863A, `P963F60`), desde
cero y a fuerza de prueba y error, hasta dejarlo corriendo **LineageOS 20
(Android 13) con Google Play y root**.

Soy desarrollador de Android — hago apps de Android con Android Studio y Flutter,
y además trabajo como programador, diseñador gráfico, editor de video, compositor
de música y desarrollador web (portfolio: [vicemi.dev](https://vicemi.dev)). Ya
había hecho un port antes — CyanogenMod en un Samsung J1 — pero hacía tiempo que
no me dedicaba a portear; solía usar los ports hechos por la comunidad. Esta vez
**no había nada** para este celular, así que me animé a hacerlo yo, a base de
pelearla, porque muchas cosas cambiaron desde entonces — esta vez usando
**LineageOS**, el sucesor de CyanogenMod. Documento cada tropiezo para que a ti te
cueste horas y no semanas.

> ⚠️ **Aviso**: todo lo que hay aquí modifica particiones críticas del teléfono.
> Puedes dejarlo inservible temporalmente (a mí me pasó muchas veces). Todo es
> recuperable si sigues los respaldos, pero **hazlo bajo tu propio riesgo**. Yo
> no me hago responsable de tu equipo.

### Por dónde empezar

| Si quieres... | Ve a |
|---|---|
| Entender la historia y por qué fue difícil | [1 · La historia](1-La-Historia) |
| Saber qué equipo es y por qué es especial | [2 · El dispositivo](2-El-Dispositivo) |
| Las herramientas y el entorno | [3 · Herramientas y entorno](3-Herramientas-y-Entorno) |
| Desbloquear el bootloader | [4 · Desbloqueo del bootloader](4-Desbloqueo-del-Bootloader) |
| Sacar un respaldo completo | [5 · Respaldo completo](5-Respaldo-Completo) |
| **Los hallazgos clave** | [★ Hallazgos clave](Hallazgos-Clave) |
| **La clave de todo: la firma AVB** | [6 · La clave — Firma AVB](6-La-Clave-Firma-AVB) |
| Rootear con Magisk | [7 · Root con Magisk](7-Root-con-Magisk) |
| Instalar un GSI / LineageOS | [8 · Instalar un GSI](8-Instalar-un-GSI) |
| **Todos los errores y topes** | [9 · Errores y topes](9-Errores-y-Topes) |
| Lo que aprendí | [10 · Aprendizajes](10-Aprendizajes) |
| Créditos y fuentes | [11 · Créditos](11-Creditos) |

La **guía rápida de instalación** está en el
[README del repo](https://github.com/Vicemi/zte-blade-a51-revival#readme).
Esta wiki es el detalle largo, con el porqué de cada paso.

### Qué se logró

- ✅ Respaldo completo y verificado del firmware **V1.13** (62 particiones).
- ✅ **Root permanente** con Magisk.
- ✅ Primer **GSI** que arranca en este equipo: TrebleDroid AOSP a64 (Android 13).
- ✅ **LineageOS 20 (Android 13) con Google Play Store** funcionando.
- ✅ Se descubrió **por qué** ninguna ROM arrancaba antes, y cómo resolverlo
  (la firma AVB — ver [sección 6](6-La-Clave-Firma-AVB)).
- ✅ Toda la telefonía, WiFi y hardware siguen funcionando con el vendor de fábrica.

### Qué NO se comparte (por privacidad)

Los respaldos publicados **excluyen** las particiones con datos personales:
IMEI, calibración, direcciones MAC, número de serie y claves del equipo
(`l_fixnv*`, `l_deltanv`, `l_runtimenv*`, `prodnv`, `persist`, `ztepersist`,
`miscdata`, `ztecfg`, `teecfg`). Esas son **únicas de cada teléfono** y no se
deben flashear en otro. Ver [5 · Respaldo completo](5-Respaldo-Completo).
