# DUNA Bath — sitio web (borrador)

Borrador estático de [dunabath.com](https://www.dunabath.com) para revisión. Idioma principal: español. Versión en inglés en `/en/`.

**Vista previa en GitHub Pages:** https://egarcia-commits.github.io/dunabath/

Este repositorio es independiente de DUNADRON y de `egarcia-commits.github.io`. No está indexado (`noindex`, `robots.txt` Disallow).

## Qué es

DUNA Bath, marca de WSO Operations S.L., es un socio de diseño y desarrollo de producto para el sector de la mampara: herrajes, sistemas Slim, vidrio, proyectos a medida y colecciones con la marca del cliente, con suministro y logística acordables en España. El público principal son compradores en volumen (centrales de compras, fabricantes, constructoras, arquitectos y diseñadores).

La colección Slim sigue disponible: 25 selecciones, kits de herrajes sin vidrio, pedido mínimo de 50 kits por modelo. El vidrio se puede pedir por separado o a un cristalero local.

## Imágenes provisionales de la portada

Las fotografías reales se irán sustituyendo. Mientras tanto, la portada usa imágenes provisionales generadas (fotorealistas), sin etiqueta visible de IA en la página. Cada una lleva un comentario HTML `Placeholder image — replace with a real photograph` junto al `<picture>`.

| Archivo | Uso |
|---|---|
| `public/img/home/PLACEHOLDER-slim-hero.webp` | Hero a sangre y tesela «Sistemas Slim» |
| `public/img/home/PLACEHOLDER-hinge.webp` | Tesela «Herrajes y bisagras» |
| `public/img/home/PLACEHOLDER-glass-volume.webp` | Tesela «Vidrio en volumen» |
| `public/img/home/PLACEHOLDER-slim-kit.webp` | Tesela «Sets listos para distribuir» |

Método: tool GenerateImage, con fotos del catálogo Slim y del kit real (`public/img/hero/portada.jpg`, `seleccion-11.jpg`, `kit-embalado.jpg`, `kit-presentacion.jpg`) como referencia en hero, bisagra y kit. El vidrio en volumen no tenía foto de racks o contenedor; se generó de nuevo. También hay fotos reales de embalaje y expedición en `public/img/sistema/` (y en Drive, carpeta 05_Fotos_Video) para cuando se quieran sustituir.

Hay copia JPG de cada placeholder junto al WebP.

## Cómo se genera

```bash
node build.js          # escribe dist/
npm run preview        # http://127.0.0.1:4173/dunabath/
```

Sin dependencias de npm. Contenido en `site.config.json`, `content/i18n.json` y `content/products.json`. Imágenes y fuentes en `public/`.

## Correo provisional

En este borrador el correo es `ventas@dunabath.com`. Hay que confirmarlo antes de la web definitiva. El catálogo PDF de `public/downloads/` sustituye la dirección personal del documento original por esa dirección provisional.

## Publicar el borrador

El contenido de `dist/` se publica en la rama `gh-pages` (GitHub Pages, raíz del proyecto). Tras cambiar el sitio:

```bash
node build.js
git add -A && git commit -m "…" && git push
git subtree split --prefix dist -b gh-pages-new
git push -f origin gh-pages-new:gh-pages
git branch -D gh-pages-new
```

## Pendiente antes de producción

- Confirmar el correo (y, si aplica, teléfono o WhatsApp).
- Revisión jurídica del aviso legal y de la política de privacidad.
- Precios, acabados, plazos, certificaciones y fichas técnicas: no se han inventado y no figuran en la web.
- Cómo se publicará en dunabath.com (el dominio está en Bluehost).
