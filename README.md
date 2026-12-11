# Metal-Gear-Solid-Parche-en-Espa-ol-NTSC
Trasplante del doblaje oficial en castellano de Konami (voces y textos) a la versión americana de Metal Gear Solid (PS1): el doblaje de la edición PAL, por fin a 60 Hz. Parches xdelta para la v1.0 NTSC-U (SLUS-00594 / SLUS-00776).
[README.md](https://github.com/user-attachments/files/36246311/README.md)
# Metal Gear Solid — Trasplante del doblaje oficial al NTSC (60 Hz)

El doblaje oficial en castellano de Konami, con sus textos, trasplantado completo a la versión americana de *Metal Gear Solid* (PS1), que corre a **60 Hz (59,94 NTSC)**.

El motor, el ejecutable y la velocidad son los americanos. Lo español es el contenido: voces, textos y gráficos que viajan dentro de esa build.

## Lo que necesitas

Tu copia americana original, **v1.0 de 1998, etiqueta negra**:

- Disco 1: **SLUS-00594**
- Disco 2: **SLUS-00776**

Verificada contra el registro de Redump (disco 102): tamaño, CRC32, MD5 y SHA-1 coinciden con el dump limpio estándar, sin marca de revisión y sin LibCrypt.

MD5 esperados por el parche:

- Disco 1 `.bin`: `f1ff786c5ff2fc4c0701a1fee068ea95`
- Disco 2 `.bin`: `716e6b7d5e89b03a7eb028acb9068d91`

**No sirve la Greatest Hits.** El parche de Hizard exige justo la contraria (la GH 1.1) y declara incompatible la 1.0. Cada parche español del NTSC pide una base distinta: este pide la 1.0.

## Cómo se aplica

Parches **delta (xdelta)** contra tus imágenes americanas. **Nunca se distribuye la ISO parcheada.**

1. Ten tus dos `.bin`/`.cue` americanos v1.0.
2. Aplica el parche de cada disco con xdelta (Delta Patcher sirve, con los ajustes por defecto).
3. El propio xdelta verifica la imagen antes de aplicar: si traes la edición equivocada, el parcheo se niega y no te deja una ISO a medias.

**Tamaños de descarga:** Disco 1 ≈ 398 MB y Disco 2 ≈ 300 MB — unos 700 MB en total. No es una descarga corrupta: el parche lleva dentro los flujos de audio y cinemáticas del doblaje (VOX y DEMO), que no existen en el disco americano. MD5 de los parches: Disco 1 `725171aa6b7448ac6a657ab8ab85b8c0`, Disco 2 `aa3ac3b92c4f3437a7fc87dab2f415f7`.

## Qué está en español

- Voces oficiales de Konami en castellano (codec, cinemáticas, enemigos).
- Textos: menús, opciones, carteles de recogida, briefing, cinemáticas.
- La cinemática final, en español.
- Créditos en la pantalla de título: «TRASPLANTE AL ESPANOL / ALOXXR CON HEATHER Y CLOUD».

## Lo que queda en inglés (declarado)

- Las tarjetas del epílogo y el rollo de créditos: quedan en inglés. Los mapas de bits telop de la PAL son incompatibles con el bs americano (el bs de la PAL no se puede embarcar: difiere en 23.539 bytes y lleva los punteros absolutos de RAM de su ejecutable); con los telop españoles el juego se colgaba a negro al entrar a roll. Se revirtió a los items americanos, verificados en juego en los dos finales.
- Una línea de Liquid — «Sí, eso es.», en el careo frente a REX, justo antes de la explicación de los cuerpos Genoma — no suena ni se ve. Sus datos están trasplantados y verificados en español (registro 21 de su chunk, uno a uno contra la PAL); la causa no se pudo cerrar sin adivinar y queda como residuo declarado de una sola línea.
- La rama de Nastasha: Konami no la tradujo ni en la PAL; sus 19 subtítulos quedan en inglés por decisión.
- 26 carteles de recogida por disco (16 viven en la zona de procs del GCX y 10 en ítems cuyo oráculo de longitudes no cuadra contra la PAL).
- 19 registros por disco, declarados.
- Residuo de la 141.80 en el codec, cerrado por compuerta.
- El codec del telop sigue sin descifrarse: es la raíz de que el epílogo quede en inglés (declarado arriba).

## Build

- **Builds finales (congeladas el 2026-12-11):** **mgs-v44** (Disco 1, `.bin` MD5 `723a84e9ce09815c8f84a8916ecb9fe7`) y **mgs-d2-v8** (Disco 2, `.bin` MD5 `0acfc29ba0bd12f47c9bcb6d7049f77f`), sobre la mgs-v43 / mgs-d2-v7 — el único cambio es la carpeta roll revertida a los items americanos.
- La v42 y la d2-v6 quedan intactas como red de seguridad.

## Créditos

**AloxxR, con Heather y Cloud.**
