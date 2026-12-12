# Filosofía de la Mente y Ciencia Cognitiva desde Cero

Curso abierto sobre el problema mente–cuerpo, la mente como cómputo y sus objeciones, la representación, el conexionismo, la cognición corporizada, el cerebro predictivo, las teorías científicas de la conciencia, el lenguaje y el sujeto desde Saussure hasta el postestructuralismo, y las mentes artificiales de hoy.

## Publicación

Cada clase es un Markdown con encabezado de Jekyll. El tema es Just the Docs, el mismo de los demás cursos del blog. Las fórmulas se escriben entre `$$` y KaTeX las dibuja en el navegador. El flujo `.github/workflows/pages.yml` compila con Jekyll y publica en GitHub Pages en cada push a `main`.

Para activar la publicación la primera vez: `Settings → Pages → Build and deployment → Source: GitHub Actions`.

## Cómo ampliar el curso

- Cada módulo es una carpeta con un `index.md` y una clase por archivo, numeradas `01-`, `02-`, …
- Una clase nueva lleva `parent` con el título exacto del módulo y un `permalink` propio.
- Al agregar una clase, enlázala en el `index.md` del módulo y actualiza el estado en la portada.
- Cada clase cita fuentes que se pueden leer gratis, como la Stanford Encyclopedia of Philosophy, y separa los libros comerciales.

## Desarrollo local

- `bundle install && bundle exec jekyll serve`
- Los experimentos de las clases usan solo Python estándar: `python3` basta para ejecutarlos.
