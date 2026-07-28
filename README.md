# Boston Barber Shop — Sitio web

Sitio web oficial de **Boston Barber Shop** (C. José Arcones Gil 4, 28017 Madrid).

Página única, sin dependencias externas: el diseño y las fotos van incrustados en
`index.html`. No hay build, no hay frameworks — lo que ves en el archivo es lo
que se sirve. Fuera del HTML solo vive `assets/` (logo, favicon, og y los vídeos
del hero).

### Vídeo del hero

Se sirve en dos versiones y el navegador descarga **solo** la que le toca, según
el `media` de cada `<source>`:

| Fichero | Cuándo | Resolución |
|---------|--------|------------|
| `assets/video/hero-mobile.mp4` | `media="(max-width: 700px)"` | 864×1728 (vertical) |
| `assets/video/hero.mp4` | resto | 960×540 (apaisado, original) |
| `assets/video/hero-poster*.jpg` | primer fotograma, de fondo en `.hero-media` | — |

El original es apaisado 960×540. En un móvil vertical solo se veía ~26 % de su
ancho ampliado ~4,5×, y por eso se veía borroso. La versión vertical es un
recorte central reencodado con `lanczos` + enfoque, así que el móvil amplía
mucho menos.

> **La mejora de calidad más grande sería regenerar estos ficheros desde el
> material original.** El vídeo del repo es 960×540; si lo grabasteis con el
> móvil, el original casi seguro es 1080p o 4K. Con esa fuente el hero en móvil
> pasaría de «mejorado» a realmente nítido.

Para regenerar la versión móvil (requiere `ffmpeg`):

```bash
ffmpeg -i ORIGINAL.mp4 -an -vf "crop=270:540:345:0,scale=864:-2:flags=lanczos,unsharp=5:5:0.8:5:5:0.0" -c:v libx264 -profile:v high -preset veryslow -crf 29 -pix_fmt yuv420p -movflags +faststart assets/video/hero-mobile.mp4
```

## Despliegue

Cada push a `main` publica el sitio automáticamente en GitHub Pages mediante
[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).

- **URL de producción:** https://david-zequeira.github.io/boston-barbershop-web/
- El despliegue tarda ~1 minuto. Estado: pestaña **Actions** del repositorio.

## Cómo editar los datos del negocio

Todo está en `index.html`. Busca y cambia:

| Dato | Buscar en el archivo |
|------|----------------------|
| Teléfono / WhatsApp | `602 15 71 63` y `34602157163` |
| Dirección | `Arcones Gil` |
| Horario | `10:00 — 21:00` y las franjas de `nextChair()` |
| Servicios y precios | sección `SERVICIOS` (`menu-row`) — copiados del menú de Treatwell |
| Reseñas | sección `OPINIONES` (`blockquote`) |
| Logo | `assets/logo.png`, `assets/favicon.png` y los `src` incrustados |
| Vídeo del hero | `assets/video/hero.mp4` y `assets/video/hero-mobile.mp4` |
| Redes sociales | sección `PIE` (`Síguenos`) |

> Todos los botones de «Reservar» abren la agenda oficial de Treatwell:
> `https://widget.treatwell.es/establecimiento/boston-barber-shop/`.
> Para cambiarla, busca esa URL en `index.html` y sustitúyela.

## Dominio propio (bostonbarbershop.es)

1. En el repositorio: **Settings → Pages → Custom domain** → `bostonbarbershop.es`.
2. En el DNS del dominio: registro `CNAME` de `www` a `david-zequeira.github.io`
   y registros `A` del apex a las IPs de GitHub Pages
   (`185.199.108.153`, `.109.`, `.110.`, `.111.`).
3. Activar **Enforce HTTPS** cuando el certificado esté listo.

## Enlace de reseñas de Google

El botón «Deja tu reseña en Google» abre la ficha del negocio en Google Maps.
Para reseña directa en un clic, sustituir la URL por el enlace corto de
**Google Business Profile → Solicitar reseñas** (formato `g.page/r/…`).
