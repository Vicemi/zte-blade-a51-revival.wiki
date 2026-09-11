# 1 · The story

**English** · [Español](#español)

## It was born to revive an old phone

I had a **ZTE Blade A51**. A humble device: Unisoc SC9863A, 2 GB of RAM, and on
top of that it shipped as **Android 11 Go**, that stripped-down version of Android
for low-end phones. In Go there's no split screen, no floating windows, it won't
even let you "display over other apps" ("disabled because it slows down the
phone", it said). And it was full of bloatware: system Facebook, Gameloft games,
the carrier (Telcel) apps, an old Google Assistant that no longer even worked.

I had already moved to a more modern phone — a **Xiaomi Redmi Note 11S 5G** — but I
didn't want to leave the A51 abandoned, nor be left with the bad taste of how badly
it had been going. I wanted to leave it **functional and improved**. The idea was
simple in my head: *put a better, cleaner Android on it, with everything enabled*.
What I didn't know is what I was getting into.

## I worked with AI (Claude + DeepSeek), but it wasn't magic

I did all of this with **Claude** (Anthropic's AI) as a technical assistant for
the heavy lifting, and with **DeepSeek**, which helped a lot with the research —
searching forums, repos and data about compatible GSIs and more. And I want to be
honest about how it went, because it wasn't "I asked and it did it":

- **I had to teach it a lot.** This device is weird (you'll see why in
  [section 2](2-El-Dispositivo)) and many "standard" Android assumptions don't
  apply. Every time the AI deduced instead of **reading** the device, it was
  wrong. Every time I forced it to look at the real logs, we got it right.
- **I had to push back several times.** There were moments when the AI gave
  something up for lost or insisted on a path that didn't work, and it was me who
  brought the lead that unlocked it — like the XDA thread and the GitHub issue
  about AVB signing, which turned out to be **the key to the whole project**.
- **It was hard, and it cost me my patience.** There were dozens of reboots,
  bootloops, freezes, and nights of "stuck on the ZTE logo again". But every
  stumble got documented, and that's why this wiki exists.

In the end, we did it. I credit the tools for the heavy lifting (reading logs,
decoding the AVB format, writing the scripts, digging through forums and repos),
but the project moved forward because I didn't give up and because I insisted on
verifying instead of assuming.

## The timeline, summarized

1. **Black screen at boot.** The first scare. It turned out to be an old
   bootloader (V1.0.0) that didn't recognize the `icnl9911c` panel. Fixed with the
   right firmware.
2. **Full backup.** Before touching anything, I dumped all 62 partitions through
   the Unisoc **boot ROM** (with `spd_dump`). This literally saved me ~10 times.
   See [section 5](5-Respaldo-Completo).
3. **Attempts to compile a ROM.** We tried building LineageOS 19.1 for the device
   on a server. Bootloop after bootloop. We found a missing critical 32-bit kernel
   flag (`TARGET_USES_64BIT_BINDER`). Even so, it wouldn't boot.
4. **GSI attempts.** We tried generic GSIs. They installed but froze on the ZTE
   logo. We didn't know why.
5. **The wall.** For a long time, **nothing custom would boot**. Not a compiled
   ROM, not a GSI. Always died on the logo. With no clear logs, it was picking at
   stone blindfolded.
6. **Debloat and no-root tuning.** Meanwhile, I cleaned up the stock: removed 60
   junk apps, enabled gestures, bubbles, etc. A patch, not the solution.
7. **The finding.** I found an XDA thread and a GitHub issue where someone had
   rooted this same device. The key was not "disable verification" (which on this
   bootloader **can't be done**), but **re-signing the images** so verification
   **accepts** them. That was the moment everything changed.
8. **Root.** With that technique, Magisk booted first try. Permanent root.
9. **The first GSI that boots.** Applying the same signing idea to the system, an
   Android 13 GSI **finally booted**. The first in the whole project.
10. **LineageOS 20 + Google Play.** The finale: reflashed to LineageOS 20
    (Android 13) with GApps. It booted, with Play Store, root and all hardware.

From a 2 GB Go phone bound for the drawer, to LineageOS 13 with Play Store.
That's the journey.

## The common thread

If I keep **one** lesson from all this, it's this: **on this device, reading
always beats assuming.** Every success came from reading something real — the
u-boot log, the `fstab`, the kernel config, the AVB descriptors. Every error came
from assuming it behaved "like a normal Android". It doesn't.

Next: [2 · The device →](2-El-Dispositivo)

---
---

## Español

[English](#1--the-story) · **Español**

## Nació para revivir un celular viejo

Tenía un **ZTE Blade A51**. Un equipo humilde: Unisoc SC9863A, 2 GB de RAM, y
encima venía en modo **Android 11 Go**, esa versión recortada de Android para
equipos de gama baja. En Go no hay pantalla dividida, no hay ventanas flotantes,
ni siquiera te deja "mostrar sobre otras apps" ("se desactivó porque ralentiza el
teléfono", decía). Y venía lleno de bloatware: Facebook de sistema, juegos de
Gameloft, las apps de Telcel, un asistente de Google viejo que ya ni funcionaba.

Ya me había pasado a un teléfono más moderno — un **Xiaomi Redmi Note 11S 5G** —
pero no quería dejar el A51 abandonado, ni quedarme con la mala espina de lo mal
que me iba con él. Quiero dejarlo **funcional y mejorado**. La idea era simple en
mi cabeza: *ponerle un Android mejor, más limpio, con todo habilitado*. Lo que no
sabía es en lo que me estaba metiendo.

## Trabajé con IA (Claude + DeepSeek), pero no fue magia

Hice todo esto acompañado de **Claude** (la IA de Anthropic) como asistente
técnico para el trabajo pesado, y de **DeepSeek**, que ayudó muchísimo con la
investigación — buscar en foros, repos y datos sobre los GSIs compatibles y más. Y
quiero ser honesto sobre cómo fue, porque no fue "le pedí y lo hizo":

- **Tuve que enseñarle mucho.** Este equipo es raro (ya verás por qué en la
  [sección 2](2-El-Dispositivo)) y muchas de las suposiciones "estándar" de
  Android no aplican. Cada vez que la IA deducía en lugar de **leer** el equipo,
  se equivocaba. Cada vez que la obligué a mirar los logs reales, acertamos.
- **Tuve que llevarle la contraria varias veces.** Hubo momentos en que la IA
  daba algo por perdido o insistía en un camino que no funcionaba, y fui yo
  quien trajo la pista que lo destrabó — como el hilo de XDA y el issue de
  GitHub sobre la firma AVB, que resultó ser **la clave de todo el proyecto**.
- **Le costó, y a mí me costó la paciencia.** Hubo decenas de reinicios, bucles,
  cuelgues, y noches de "otra vez en la pantalla de ZTE". Pero cada tropiezo
  quedó documentado, y por eso esta wiki existe.

Al final, lo logramos. Les doy crédito a las herramientas por el trabajo pesado
(leer logs, decodificar el formato AVB, escribir los scripts, rebuscar en foros y
repos), pero el proyecto salió adelante porque no me rendí y porque insistí en
verificar en lugar de suponer.

## La línea de tiempo, resumida

1. **Pantalla negra al inicio.** El primer susto. Resultó ser un bootloader viejo
   (V1.0.0) que no reconocía el panel `icnl9911c`. Se resolvió con el firmware
   correcto.
2. **Respaldo total.** Antes de tocar nada, saqué un volcado completo de las 62
   particiones por el **boot ROM** del Unisoc (con `spd_dump`). Esto me salvó
   literalmente unas 10 veces. Ver [sección 5](5-Respaldo-Completo).
3. **Intentos de compilar una ROM.** Se intentó compilar LineageOS 19.1 para el
   equipo en un servidor. Bootloop tras bootloop. Descubrimos que faltaba una
   bandera crítica del kernel de 32 bits (`TARGET_USES_64BIT_BINDER`). Aun así, no
   arrancaba.
4. **Intentos de GSI.** Probamos GSIs genéricos. Se instalaban pero se colgaban
   en el logo de ZTE. No sabíamos por qué.
5. **El muro.** Durante mucho tiempo, **nada custom arrancaba**. Ni ROM
   compilada, ni GSI. Siempre moría en el logo. Sin logs claros, era como picar
   piedra a ciegas.
6. **Debloat y optimización sin root.** Mientras tanto, dejé el stock limpio:
   quité 60 apps basura, activé gestos, burbujas, etc. Un parche, no la solución.
7. **El hallazgo.** Encontré un hilo de XDA y un issue de GitHub donde alguien
   había rooteado este mismo equipo. La clave no era "desactivar la verificación"
   (que en este bootloader **no se puede**), sino **re-firmar las imágenes** para
   que la verificación las **acepte**. Ese fue el momento en que todo cambió.
8. **Root.** Con esa técnica, Magisk arrancó a la primera. Root permanente.
9. **El primer GSI que arranca.** Aplicando la misma idea de firma al sistema,
   un GSI de Android 13 **por fin arrancó**. El primero en todo el proyecto.
10. **LineageOS 20 + Google Play.** El cierre: reflasheamos a LineageOS 20
    (Android 13) con GApps. Arrancó, con Play Store, root y todo el hardware.

De un celular Go de 2 GB destinado al cajón, a un LineageOS 13 con Play Store.
Ese es el viaje.

## El hilo conductor

Si me quedo con **una** lección de todo esto, es esta: **en este equipo, leer
gana a suponer, siempre.** Cada acierto vino de leer algo real — el log del
u-boot, el `fstab`, la config del kernel, los descriptores AVB. Cada error vino
de asumir que se comportaba "como un Android normal". No lo es.

Sigue a [2 · El dispositivo →](2-El-Dispositivo)
