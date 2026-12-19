# Adding analytics to a GitHub Pages site with the Metricool tracker

**Date:** December 17–18, 2026

## The goal

My CV lives on GitHub Pages (pekasnugs.github.io). I wanted to measure visits from Metricool, where I already manage my social accounts, without adding another analytics platform.

## How it works

Metricool gives you a small JavaScript tracker: a script that loads `https://tracker.metricool.com/resources/be.js` with your account hash. On a static site there is no plugin — you paste the script just before `</body>` in your `index.html`, commit, and GitHub Pages redeploys.

## What I learned

- **Detection is not instant.** After publishing, Metricool's connection wizard stayed on step 3 ("Confirmation — we need visits to detect the tracker") even after several visits from my Mac, my phone, and an external browser. It only flipped to "Web connected" the next day.
- **Real-time shows today; the summary lags.** The general web overview updates with a day's delay, so it showed zeros at first. The real-time view (`/evolution/web/real-time`) showed the first visit, visitor, page view, country, and source right away.
- **JavaScript over pixel.** I briefly tried the image pixel version (`c3po.jpg?hash=...`) and went back to the JavaScript tracker: one line, exactly once, right before `</body>`. Duplicates or a stray pixel only create noise.
- **Verify the deployed file, not just the repo.** Checking the live page source confirmed the script was actually served after the Pages deployment.

## The lesson

On static hosting, analytics is just a script tag — the tricky part is patience: give the platform a day to detect it, and check the real-time view before assuming it failed.

---

# Agregar analytics a un sitio en GitHub Pages con el tracker de Metricool

**Fecha:** 17–18 de diciembre de 2026

## El objetivo

Mi CV vive en GitHub Pages (pekasnugs.github.io). Quería medir las visitas desde Metricool, donde ya administro mis redes, sin sumar otra plataforma de analytics.

## Cómo funciona

Metricool te da un tracker JavaScript pequeño: un script que carga `https://tracker.metricool.com/resources/be.js` con el hash de tu cuenta. En un sitio estático no hay plugin: pegas el script justo antes de `</body>` en tu `index.html`, haces commit, y GitHub Pages redespliega.

## Lo que aprendí

- **La detección no es instantánea.** Después de publicar, el asistente de conexión de Metricool se quedó en el paso 3 ("Confirmación — necesitamos visitas para detectar el tracker") aun después de varias visitas desde mi Mac, mi celular y un navegador externo. Recién al día siguiente cambió a "Web conectada".
- **El tiempo real muestra hoy; el resumen va con retraso.** El resumen general de la web se actualiza con un día de retraso, así que al principio mostraba ceros. La vista en tiempo real (`/evolution/web/real-time`) mostró de inmediato la primera visita, visitante, página vista, país y fuente.
- **JavaScript mejor que píxel.** Probé brevemente la versión de píxel de imagen (`c3po.jpg?hash=...`) y volví al tracker JavaScript: una línea, exactamente una vez, justo antes de `</body>`. Los duplicados o un píxel suelto solo crean ruido.
- **Verifica el archivo desplegado, no solo el repo.** Revisar el código de la página en vivo confirmó que el script realmente se estaba sirviendo tras el despliegue de Pages.

## La lección

En hosting estático, el analytics es solo una etiqueta de script — lo difícil es la paciencia: dale un día a la plataforma para detectarlo, y revisa la vista en tiempo real antes de asumir que falló.
