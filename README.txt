CALENDARIO DE ADVIENTO - PUBLICAR EN GITHUB PAGES

Contenido:
- index.html: código de la página.
- assets/: imágenes originales del calendario y sus sorpresas.

IMPORTANTE:
No subas solamente index.html. Debes subir también la carpeta assets completa,
porque el código carga las imágenes desde assets/1.png hasta assets/26.png.

PUBLICAR:
1. Crea un repositorio público en GitHub.
2. Sube index.html y la carpeta assets (mantén esa estructura).
3. En Settings > Pages, selecciona Deploy from a branch.
4. Selecciona la rama main y la carpeta /(root), y guarda.
5. Espera a que GitHub Pages genere el enlace.

DESBLOQUEO:
El código utiliza la fecha y zona horaria America/Costa_Rica. Es una comprobación
hecha en el navegador; alguien que cambie deliberadamente la fecha de su dispositivo
podría adelantarla. Para impedir eso de verdad hace falta validar la fecha en un servidor.
