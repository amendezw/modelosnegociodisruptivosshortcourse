# Modelos de Negocio Disruptivos — sitio

Página de una sola vista del programa ejecutivo de 20 horas.

## Subir a Vercel

1. Entra a vercel.com y elige **Add New… → Project → Deploy**.
2. Arrastra **la carpeta completa** `modelos-negocio-disruptivos`, no solo el `index.html`.
   Las tipografías viven en `fonts/` y sin ellas la página pierde el diseño.
3. Vercel detecta el sitio estático solo. No hay build ni dependencias.

## Qué hay adentro

- `index.html` — la página entera, con los estilos embebidos. No carga nada de internet.
- `fonts/` — Space Grotesk, Newsreader y JetBrains Mono, autoalojadas (140 KB).
- `vercel.json` — caché de un año para las fuentes y cabeceras de seguridad.

## Notas

- La página no tiene ningún enlace. Cuando exista el formulario de inscripción,
  se agrega un botón en el bloque de cierre.
- Las cifras del sector que se usan en clase (bloque 03) se actualizan cada año
  con el Colombia Tech Report. La página no publica ninguna, así que no caduca.
- Para cambiar textos, busca el comentario de la sección dentro de `index.html`.
