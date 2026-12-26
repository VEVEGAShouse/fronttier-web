# fronttier.io

Web de FRONTTIER AS: «The backstage of new territories», un atlas de los proyectos de Virginia E. Vegas. Una sola página en HTML, CSS y JavaScript, publicada gratis con GitHub Pages.

- `index.html`: textos (portada, Enclave, cierre).
- `app.js`: los proyectos (lista `T` al principio: nombre, tipo, año, enlace y una línea) y el dibujo de las islas.
- `styles.css`: diseño.

Para añadir o cambiar un proyecto: edita la lista `T` en `app.js`. Si `url` es `null`, aparece como «Sealed».

Analítica: `door.js` cuenta las visitas para el Studio de VE VEGAS (Analytics › Overview), sin cookies y sin guardar nada de quién entra. Cuenta de dónde llegan, hasta qué parte de la página bajan (`data-at` en `index.html`), cuánto se quedan y qué pulsan (`data-do`). Si cambias o añades una parte o un botón con esos nombres, cámbialo también en el Studio (`src/lib/analytics/sites.ts`): un nombre que no esté en los dos sitios no se cuenta.
