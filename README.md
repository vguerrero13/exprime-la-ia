# Taller Exprime la IA — GrowUp

Sitio del taller "Exprime la IA" de GrowUp, pensado para publicarse en GitHub Pages.

## Contenido

- `index.html`: página de inicio con el temario de las 5 sesiones de 3 horas (15 h en total).
- `sesion-01.html` a `sesion-05.html`: guías de cada sesión. Las que aún no están listas aparecen como "Próximamente" en el índice (hoy están listas la 1, la 2, la 3 y la 4).
- `practica/`: páginas de práctica (directorio de proveedores y formulario), usadas con Claude en Chrome.
- `archivo/`: guías de la versión anterior del taller (8 sesiones de 2 h), solo como respaldo.

## Cómo publicarlo en GitHub Pages

1. Entra a [github.com](https://github.com) y crea un repositorio nuevo (público o privado; si es privado, GitHub Pages requiere un plan de pago).
2. Sube el contenido de esta carpeta. Desde esta carpeta puedes correr:
   ```
   git remote add origin https://github.com/TU-USUARIO/TU-REPOSITORIO.git
   git branch -M main
   git push -u origin main
   ```
3. En GitHub, entra a **Settings → Pages**, elige la rama `main` y la carpeta `/ (root)`, y guarda.
4. GitHub te dará una URL como `https://TU-USUARIO.github.io/TU-REPOSITORIO/`, que es la que compartes con los estudiantes.

## Notas

- Los archivos HTML son autocontenidos (solo usan fuentes de Google Fonts), así que no necesitan build ni instalación.
- El logo de GrowUp está incrustado en cada HTML como imagen en base64.
