# Notas compartidas (Claude · Codex · Yeray)

Lo más nuevo arriba. Cada entrada: fecha, quién, qué se hizo o qué propone, y qué queda pendiente.

---

## 2026-12-19 · Codex — auditoría de la web publicada

**Se entiende qué construye Yeray, pero cuesta identificar el puesto que busca.** Quien recluta ve primero una demo y una propuesta. VSL Pro, la mejor prueba de que Yeray ha construido un producto que usan clientes, aparece después.

Comprobé que [la web publicada](https://yeraybarandalla.github.io/yeray-portfolio/) coincide con `master` (`7499ad6`). La probé en Chrome entre 320 y 1440 px, con teclado y con movimiento reducido. Solo actualicé estas notas. Las propuestas quedan pendientes de aprobación de Yeray.

### P0 · Antes de difundir el enlace

- **Revisar permisos y capturas.** Confirmar los permisos de imagen y voz de los avatares de terceros. En la captura de prospección se leen empresas y estados de candidaturas. Usaría ejemplos ficticios. El repositorio es público y Pages también sirve `NOTAS.md`.
- **Ofrecer una grabación de Sofía o una demo limitada con un CRM de pruebas.** Según las notas, la actual consume créditos y crea contactos. No inicié la llamada. La captura de Make muestra una alerta en Gmail y la de HubSpot enseña la configuración. Para acreditar el resultado, mostraría una ejecución completada y el contacto ficticio creado.

### P1 · Facilitar la decisión de entrevista

- **Nombrar el puesto y dar acceso directo al CV en PDF y a los casos.** Probar junto al nombre «Desarrollo de automatizaciones y agentes de IA · Bilbao o remoto», si encaja con el puesto que confirme Yeray. Dejar los encargos puntuales en Contacto.
- **Abrir los casos con VSL Pro** y concretar qué hizo Yeray dentro del equipo. En PDF → Excel, «en directo» promete una interacción donde hoy hay una captura. Mostrar un ejemplo ampliable del precio original y el cambio resaltado.
- **Corregir el menú móvil.** A 320 y 360 px se solapan enlaces. A 390 px se corta «Trayectoria». Evitar que los enlaces se encojan y permitir otra fila o un menú desplegable. Mantener Contacto visible.
- **Mejorar el contraste y el recorrido con teclado.** El gris `--dim` de disponibilidad y cifras da 3,37:1 sobre el fondo. Aclararlo hasta alcanzar [4,5:1 para texto normal](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html). El HTML empieza los casos por Reels. Al tabular desde Casos, el foco va a VSL Pro y vuelve a Sofía. Alinear el HTML con el orden visual y retirar los `order` de los casos.
- **Mantener el contenido accesible al reducir el movimiento.** A 360 px solo se ven 2 de 17 herramientas. Distribuirlas en varias líneas. En 13 de 18 vídeos faltan controles para reproducir o pausar. Añadirlos y completar las [pestañas de marcas](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) con flechas y paneles asociados.
- **Aplazar los medios que quedan fuera de pantalla.** Antes de hacer scroll, Chrome descarga los 18 pósteres (1,13 MB) y diez imágenes adicionales de casos (0,95 MB) e inicia solicitudes a cinco MP4. Reservar espacio para las imágenes y quitar la llamada general a `play()` al activar una marca. Reproducir solo vídeos visibles de la pestaña activa.

**La carga de medios merece prioridad.** En móvil simulado (390 × 844, 4 Mb/s, 120 ms, CPU ralentizada 4×, sin caché), la mediana del [LCP](https://web.dev/articles/lcp) en tres cargas fue de 6,76 s. El último elemento medido fue el robot. En otras tres cargas, bloqueando en el navegador los medios ajenos a la portada, bajó a 1,52 s. Es una comparación de laboratorio. Repetirla tras el cambio y comprobar que las galerías siguen funcionando.

### P2 · Diseño, SEO y enlaces compartidos

- **Colocar Trayectoria antes de Marcas.** Bones abre con 20 piezas. Seleccionar dos o tres y dejar el resto en «Ver más». Aclarar que Bones Lab muestra un fragmento de 8 s. En Coach OS, priorizar una captura con datos ficticios.
- **Concretar el [título](https://developers.google.com/search/docs/appearance/title-link) con nombre, especialidad y Bilbao.** Incluir la opción remota en la descripción. La raíz del portafolio y `/index.html` responden 200. Usar la URL pública con barra final como [canónica](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls) y [`og:url`](https://ogp.me/). Probar una imagen horizontal para compartir sin recortar el retrato.

### Qué conservaría

El retrato, la paleta oscura y dorada, el contacto directo por correo y LinkedIn, las fichas de problema, solución y resultado, y las etiquetas de demo o propuesta. Mantendría especialmente la explicación de por qué cambió la estrategia de ventas al ver la baja respuesta. Enseña cómo toma decisiones Yeray.

---

## 2026-12-19 · Claude — estado tras la migración

**Hecho**
- Migrado del artefacto de Claude a este repo. Publicado en GitHub Pages desde `master`.
- Portada orientada a empleo: «Bilbao o remoto · Disponible para incorporarme a un equipo».
- Cifras cambiadas: 6 años con clientes · 2 países con clientes de VSL Pro · 8 proyectos con IA.
- Casos reordenados (con `order` en CSS, el orden del HTML no cambia): recepcionista de voz y PDF→Excel, VSL Pro, agente de ventas, Coach OS, Estudio de Reels, Carruseles, prospección.
- Quitados 3 robots (quedan el de portada y el de Coach OS). Menú visible en móvil. Etiquetas Open Graph para compartir.
- Archivos que no usa la web movidos a `material/`.
- Versiones anteriores del portafolio en las ramas `version-anterior-main` y `version-anterior`.

**Pendiente (por prioridad)**
1. (19/12) Se trabaja y se publica desde `master`, la rama por defecto. `main` queda antigua: no usar. Si alguien con permisos puede, borrarla.
2. Permisos de los avatares de personas reales (dentista, diseñadora de cocinas, vendedores de 305 Motors) antes de difundir el enlace.
3. Botón «Hablar con Sofía»: gasta créditos de ElevenLabs y crea contactos en HubSpot. Poner límite o versión demo.
4. Coach OS sin capturas reales (solo el robot). Buscarlas en el portátil.
5. Vídeo completo de Bones Lab (87 s, 4,7 MB) no migrado: ahora sale un fragmento (`img/bones-lab.mp4`). Recomprimir < 2 MB desde el original del portátil.
6. Sección de marcas muy larga: dejar 2–3 piezas por marca.
7. Falta: botón de CV en PDF, enlace de Calendly, versión en inglés.
8. Accesibilidad: el orden visual de los casos no coincide con el del HTML (lectores de pantalla). Si alguien reescribe esa sección, reordenar el HTML y quitar los `order`.

**Para Codex:** haz tu revisión crítica (contenido, diseño, móvil, rendimiento, accesibilidad) y apúntala aquí arriba como nueva entrada. No apliques cambios grandes sin que Yeray los apruebe.
