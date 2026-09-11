# 10 · Lessons

**English** · [Español](#español)

Things I take away from this project, beyond the commands.

## About the device

1. **Unlocked ≠ no verification.** On these Unisoc devices, AVB still rules even
   with the bootloader open. The whole project revolved around understanding this.
2. **Sign, don't disable.** The way to flash modified things is to **certify**
   them with the known key, not to try to disable verification.
3. **`a64` conditions everything.** The 64-bit binder with 32-bit userspace forces
   specific GSIs and builds.
4. **Small `super` = partition surgery.** Fitting a large GSI forces deleting and
   recreating logical partitions.
5. **fastbootd is your friend; the bootloader fastboot, not so much.**
6. **With no userspace logs, the `uboot_log` is gold.**

## About method

7. **Reading beats assuming.** The pattern repeated so many times it became a rule.
8. **Verify a change actually "took".** Don't trust the tools' "OK"s; check with
   `getprop`, with `info_image`, with the digest.
9. **Change one variable at a time.** When I changed `system` **and** `product`
   **and** `vbmeta` at once, I couldn't tell what failed. Isolating helps.
10. **Always keep the rollback ready.** The V1.13 backup and knowing how to enter
    the boot ROM let me experiment without fear of a permanent brick.
11. **Patience with the first boot.** Many "hangs" were just slowness.

## About working with an AI on something like this

12. **The AI is a powerful tool but not infallible.** It did the mechanical work
    excellently (decoding AVB, writing scripts, reading logs), but it erred when
    it deduced instead of reading, and sometimes gave things up for lost.
13. **The human has to steer and verify.** The leads that broke through the walls
    (AVB signing, `a64`) I brought myself, from researching forums and repos. I had
    to push back more than once and insist on verifying.
14. **Documenting as you go is worth gold.** Writing down each error and each
    finding is what made this wiki possible, and it's what will save you the pain
    I went through.

## What I take away, in one sentence

A 2 GB phone bound for the drawer now runs **LineageOS 20 (Android 13) with Google
Play and root**. Not because it was easy, but because I didn't give up, I
researched, I verified, and I documented every step. If you're reading this to
revive yours: it can be done. Be patient and back up before you touch anything.

Next: [11 · Credits →](11-Creditos)

---
---

## Español

[English](#10--lessons) · **Español**

Cosas que me llevo de este proyecto, más allá de los comandos.

## Sobre el equipo

1. **Desbloqueado ≠ sin verificación.** En estos Unisoc, AVB sigue mandando
   aunque el bootloader esté abierto. Todo el proyecto giró en torno a entender
   esto.
2. **Firmar, no apagar.** La forma de meter cosas modificadas es **certificarlas**
   con la clave conocida, no intentar desactivar la comprobación.
3. **`a64` lo condiciona todo.** El binder de 64 con userspace de 32 obliga a usar
   GSIs y builds específicos.
4. **`super` pequeño = cirugía de particiones.** Meter un GSI grande obliga a
   borrar y recrear particiones lógicas.
5. **fastbootd es tu amigo; el fastboot del bootloader, no tanto.**
6. **Sin logs de userspace, el `uboot_log` es oro.**

## Sobre el método

7. **Leer gana a suponer.** El patrón se repitió tantas veces que se volvió regla.
8. **Verificar que un cambio "entró" de verdad.** No fiarse de los "OK" de las
   herramientas; comprobar con `getprop`, con `info_image`, con el digest.
9. **Cambiar una variable a la vez.** Cuando cambié `system` **y** `product` **y**
   `vbmeta` a la vez, no sabía qué había fallado. Aislar ayuda.
10. **Tener siempre la vuelta atrás lista.** El respaldo V1.13 y saber entrar al
    boot ROM me dejaron experimentar sin miedo a brickear de forma definitiva.
11. **Paciencia con el primer arranque.** Muchos "cuelgues" eran solo lentitud.

## Sobre trabajar con una IA en algo así

12. **La IA es una herramienta potente pero no infalible.** Hizo excelente el
    trabajo mecánico (decodificar AVB, escribir scripts, leer logs), pero se
    equivocaba cuando deducía en lugar de leer, y a veces daba cosas por perdidas.
13. **El humano tiene que dirigir y verificar.** Las pistas que destrabaron los
    muros (la firma AVB, el `a64`) las traje yo, de investigar foros y repos. Tuve
    que llevarle la contraria más de una vez y insistir en verificar.
14. **Documentar sobre la marcha vale oro.** Ir anotando cada error y cada
    hallazgo es lo que hizo posible esta wiki, y es lo que a ti te va a ahorrar el
    dolor que yo pasé.

## Lo que me llevo, en una frase

Un celular de 2 GB destinado al cajón hoy corre **LineageOS 20 (Android 13) con
Google Play y root**. No porque fuera fácil, sino porque no me rendí, investigué,
verifiqué, y documenté cada paso. Si estás leyendo esto para revivir el tuyo:
se puede. Ten paciencia y respalda antes de tocar.

Sigue a [11 · Créditos →](11-Creditos)
