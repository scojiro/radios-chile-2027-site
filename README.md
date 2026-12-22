# radios-chile-2027-site

Sitio web estático de **Radios Chile 2027**, reproductor de radio online chilena para Android y Windows con diseño «Onda Austral».

- `index.html`: sitio completo y autocontenido (HTML + CSS + JS en un solo archivo, sin dependencias externas). Incluye modo claro/oscuro persistente, navegación sticky, funciones, capturas reales, cómo funciona y regiones, política de privacidad, estado/descarga y contacto.
- `capturas/radio-home.webp` y `capturas/radio-playing.webp`: capturas reales de la app en Android, optimizadas a 720 px de ancho.
- `.nojekyll`: evita que GitHub Pages procese los archivos con Jekyll.
- `capturas/og-radios-chile-2027.jpg`: imagen Open Graph de 1200 × 630 px.
- `.nojekyll`: evita el procesado de Jekyll en GitHub Pages (archivos servidos tal cual).

## Vista previa local

```bash
cd radios-chile-2027-site
python3 -m http.server 8080
# abrir http://localhost:8080/
```

## Publicación

Pensado para GitHub Pages en `https://scojiro.github.io/radios-chile-2027-site/` (rama `main`, carpeta raíz). Las URL canónicas y de Open Graph ya apuntan a esa dirección.

## Mantenimiento

- Estado del proyecto: **en desarrollo**; Google Play próximamente. Actualizar la sección `#estado` cuando cambie.
- Fecha de la política de privacidad: 21 de diciembre de 2026 (sección `#privacidad`).
- Las capturas y la imagen Open Graph se generaron con Pillow a partir de las capturas reales de la app.
- Sin cookies, analítica ni recursos de terceros: solo `localStorage` para la preferencia de tema (`tema`).
