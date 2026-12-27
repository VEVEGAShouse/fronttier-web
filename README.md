# fronttier.io

Web de FRONTTIER AS: «The backstage of new territories», un atlas de los proyectos de Virginia E. Vegas. Una sola página en HTML, CSS y JavaScript, publicada gratis con GitHub Pages.

- `index.html`: textos (portada, Enclave, cierre).
- `app.js`: los proyectos (lista `T` al principio: nombre, tipo, año, enlace y una línea) y el dibujo de las islas.
- `styles.css`: diseño.

Para añadir o cambiar un proyecto: edita la lista `T` en `app.js`. Si `url` es `null`, aparece como «Sealed».

Analítica: `door.js` cuenta las visitas para el Studio de VE VEGAS (Analytics › Overview), sin cookies y sin guardar nada de quién entra. Cuenta de dónde llegan, hasta qué parte de la página bajan (`data-at` en `index.html`), cuánto se quedan y qué pulsan (`data-do`). Si cambias o añades una parte o un botón con esos nombres, cámbialo también en el Studio (`src/lib/analytics/sites.ts`): un nombre que no esté en los dos sitios no se cuenta.

Aviso de cookies: `consent.js` enseña el aviso y es la única puerta de Google Analytics y Microsoft Clarity. Hasta que alguien pulsa Accept no se pide nada a Google ni a Microsoft; con Decline, nunca. La elección se guarda en el navegador (`vv_consent`) y se cambia desde «Cookies», al pie; al retirarla se borran `_ga`, `_clck` y `_clsk`. La publicidad va siempre denegada. Los códigos están arriba del todo (`GA`, `CLARITY`): si uno se deja vacío, ese no carga. `door.js` va aparte y no depende del permiso. `privacy.html` cuenta todo esto a quien visita: si cambia lo que hace la página, cambia también ese texto. Los campos donde alguien escribe llevan `data-clarity-mask`.

Letras: están en `fonts/` (los mismos archivos de Google Fonts, licencia SIL OFL, en `fonts/LICENSES.txt`), para no pedir nada a Google al abrir la página.

Prueba: `node _dev/consent-test.cjs` abre la página en un navegador (hace falta Playwright) y comprueba lo anterior. GitHub Pages no publica las carpetas que empiezan por `_`.
