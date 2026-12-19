# Portafolio de Yeray Barandalla — reglas para agentes (Codex, Claude y otros)

Web pública: https://yeraybarandalla.github.io/yeray-portfolio/
Se publica sola con GitHub Actions en cada push a `master` (tarda 1–2 min).

## Cómo trabajamos
- Fuente única: este repositorio, rama `master` (la de siempre; `main` es antigua, no usar). El artefacto de Claude y la carpeta local `CODEX\Prospeccion\portafolio\` son copias viejas: no editarlas ni publicar desde ellas.
- Un agente a la vez. Antes de empezar: `git pull`. Al terminar: commit con mensaje claro y `git push`.
- Ediciones puntuales: cambia solo lo necesario, sin reescribir el archivo entero.
- Toda revisión, decisión o pendiente se apunta en `NOTAS.md` (lo más nuevo arriba, firmado: Claude / Codex / Yeray).
- No cambies textos de casos de clientes, cifras ni nombres sin que Yeray lo confirme. Nada de datos inventados.
- Sin claves, tokens, `.env` ni datos personales de clientes en el repo (es público).

## Estructura
- `index.html`: toda la web (HTML + CSS + JS en un solo archivo).
- `img/`: imágenes y vídeos que usa la web. Si añades uno, enlázalo en `index.html`.
- `material/`: piezas que no salen en la web ahora (escenas extra de Bones, etc.). Se pueden reutilizar.
- `.github/workflows/deploy.yml`: despliegue a GitHub Pages. No tocar salvo que falle.

## Formato de medios
- Vídeos: MP4 H.264, 720p, sin audio, en bucle, menos de 2 MB cada uno, con imagen `poster` (.jpg) del mismo nombre.
- Imágenes: JPG, lado mayor ≤ 1280 px, idealmente < 250 KB.
- Atributos `alt` descriptivos en español.

## A quién va dirigido
Empresas y reclutadores de Bilbao o remoto. Mensaje principal: Yeray busca incorporarse a un equipo para aplicar IA; también acepta proyectos concretos. Idioma: español (versión en inglés pendiente).
