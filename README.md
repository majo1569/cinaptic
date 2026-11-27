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
  fotos: [{ src: 'assets/mi-foto.jpg', pos: '50% 40%' }, { src: 'assets/otra.jpg' }, { src: 'assets/video.mp4' }],
  link: 'https://enlace-a-la-noticia' },
```

- `cat`: `premios`, `eventos`, `internacional` o `difusion`.
- `fotos`: una o más fotos (o videos .mp4 livianos). En la web se ven como historias de Instagram y la primera es la portada. Agregá `fit: 'c'` para mostrar la imagen entera (flyers o capturas). Si no hay fotos, dejá `fotos: []` y poné `marca: 'TEXTO'`.
- `cat` también puede ser `formacion`.
- `pos` (dentro de cada foto): qué parte se ve cuando se recorta.
- `link`: dejalo vacío (`''`) si no hay noticia.

El primer logro de la lista es el primero de las historias y de la cronología.

## Mapa del centro

El mapa se arma solo con dos listas del script de `index.html`:

- `INV`: cada investigador/a con una clave corta y su nombre, por ejemplo `pinto: 'Noelia Pinto'`.
- `RED`: una entrada por proyecto, en el mismo orden que `PROYECTOS`, con:
  - `corto`: el nombre que se ve en el mapa;
  - `dir`: las claves de quien dirige y codirige;
  - `inv`: las claves de todo el equipo de investigación;
  - `bec`: los nombres de becarios y becarias (`becN` si solo se sabe la cantidad);
  - `rol` (opcional): roles especiales, como `{ gaona: 'Tesista' }`.

Para sumar a alguien, agregalo a `INV` y poné su clave en el `inv` de sus proyectos.

## Otros contenidos

En el mismo bloque de script están `LINEAS`, `PROYECTOS` y `GALERIA`, con el mismo formato. Los logros se ven como historias (por defecto) o como cronología.

## Publicación

Vercel publica automáticamente cada cambio que se sube a la rama `main`.
