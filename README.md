# Diatrofi · Arquitectura Flutter

Página estática (un solo `index.html`, sin dependencias ni build) que explica la arquitectura de la app Diatrofi: MVVM, flujo de datos, sesión, red, pruebas y preguntas de defensa. Funciona en teléfono y en computadora.

## Publicar en Vercel

1. Entra a https://vercel.com/new e importa este repositorio.
2. **Framework Preset:** `Other`. Deja vacíos *Build Command* y *Output Directory*.
3. Pulsa **Deploy**. Vercel te da una URL como `https://diatrofi-arquitectura.vercel.app`.

## Actualizar la página

Reemplaza `index.html` y haz `git push`. Vercel vuelve a publicar solo.

## Notas

- `vercel.json` activa URLs limpias y pide a los buscadores que no la indexen (`noindex`). Solo la ve quien tenga el enlace.
- No contiene contraseñas, llaves ni tokens. Si algún día agregas ejemplos, revisa antes de subir.