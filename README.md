# Calculadora de reducción de jornada – FETICO

Paquete de sustitución para GitHub Pages. Mantiene la misma interfaz, controles, cálculos y presentación de la web actual.

## Archivos
- `index.html`: página principal.
- `style.css`: estilos originales extraídos sin cambios.
- `script.js`: lógica original de la calculadora y datos de calendario 2027 actualizados desde la hoja `2027 R` del Excel.
- `assets/logo-fetico.png`: conserva el logotipo que ya existe en el repositorio publicado.
- `.nojekyll`: archivo de configuración para GitHub Pages.

## Sustitución en GitHub
1. Descomprime este paquete.
2. Sube y sustituye `index.html`, `style.css` y `script.js` en la raíz del repositorio.
3. Mantén la carpeta `assets` que ya existe en el repositorio (este paquete no incluye el logotipo porque no venía entre los archivos facilitados).
4. Mantén o crea `.nojekyll` en la raíz.
5. Haz commit en la rama publicada y espera a que GitHub Pages despliegue los cambios.

**Importante:** el calendario 2027 queda incorporado en `CALENDAR_2027` dentro de `script.js`. La interfaz visible y los cálculos actuales se mantienen sin cambios.
