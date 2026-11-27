# CInApTIC · sitio web

Sitio del Centro de Investigación Aplicada en Tecnologías de la Información y la Comunicación (CInApTIC), UTN Facultad Regional Resistencia.

Es un sitio estático: `index.html` más la carpeta `assets/` con fotos y logos. No necesita instalar nada ni compilar.

## Ver el sitio en tu compu

Abrí `index.html` con doble clic en el navegador.

## Sumar un logro

1. Subí la foto a `assets/` (JPG, idealmente de unos 1200 px de ancho).
2. En `index.html`, buscá `const LOGROS = [` y copiá un bloque como este:

```js
{ cat: 'premios', fecha: 'Noviembre 2026', titulo: 'Título del logro',
  texto: 'Una o dos oraciones que cuenten qué pasó.',
  foto: 'assets/mi-foto.jpg', pos: '50% 40%', link: 'https://enlace-a-la-noticia' },
```

- `cat`: `premios`, `eventos`, `internacional` o `difusion`.
- `foto`: dejala vacía (`''`) si no hay foto; en ese caso podés poner `marca: 'TEXTO'` para mostrar una palabra grande sobre el fondo de puntos.
- `pos`: qué parte de la foto se ve cuando se recorta (horizontal y vertical).
- `link`: dejalo vacío (`''`) si no hay noticia.

El primer logro de la lista sale destacado en grande.

## Otros contenidos

En el mismo bloque de script están `LINEAS`, `PROYECTOS` y `GALERIA`, con el mismo formato.

## Publicación

Vercel publica automáticamente cada cambio que se sube a la rama `main`.
