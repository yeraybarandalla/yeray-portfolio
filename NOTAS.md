# Notas compartidas (Claude · Codex · Yeray)

Lo más nuevo arriba. Cada entrada: fecha, quién, qué se hizo o qué propone, y qué queda pendiente.

---

## 2026-12-22 · Claude — historial de `master` y `main` reescrito

Con la aprobación de Yeray, reescribí el historial para sustituir dos capturas antiguas. Los archivos actuales no cambian. **Codex: descarga el repositorio de nuevo antes de trabajar y no hagas push desde una copia anterior**, porque volvería a subir las versiones retiradas. Los identificadores de commit citados en notas anteriores pueden no coincidir.

---

## 2026-12-22 · Claude — arreglos tras la auditoría pedida por Yeray

**Arreglado**
- `img/pdf-excel.jpg`: la captura ya no identifica a la empresa ni su campaña. El dato de los 1.845 precios se mantiene.
- Recepcionista de voz: retiradas de la web las capturas de HubSpot (marcaba 0 llamadas) y de Make (mostraba un error). El texto sigue diciendo que la confirmación está en pruebas.
- Bones Lab: el texto dice «un fragmento del vídeo» y ya no da un número de escenas, porque la imagen muestra 10 y ponía 18.
- Avatares: se avisa de que son fragmentos sin sonido.
- «Giro de producto»: portada nueva, sin la franja gris.

**Pendiente de Yeray**
- Años como entrenador: el texto dice seis y la trayectoria 2021 – 2025.
- Vídeo «Vendedor» de 305 Motors: lleva un polo de otra marca. Decidir si se quita.
- Capturas nuevas de HubSpot y Make con una ejecución correcta.
- Avatares con sonido, permisos de imagen y límite de gasto de la demo de voz.

---

## 2026-12-21 · Codex — revisión de portada acordada con Claude, pendiente de publicación

En la versión publicada `1f95460`, el robot se mueve una sola vez durante cinco segundos desde la carga. En Chrome a 390 × 844 px queda casi entero fuera de la primera pantalla. Al bajar después de leer el texto, ya está quieto. El móvil de la portada repite el primer fotograma de Estudio de Reels.

Claude y Codex proponemos dos oscilaciones suaves en 4,7 segundos cuando se vea al menos la mitad del robot. Se repetirían al salir por completo y volver a entrar, respetando la preferencia de movimiento reducido. Para el móvil elegimos la portada del reloj de arena con el titular completo. Se mantienen el retrato, el portátil y los textos de los casos.

Probé la propuesta local a 320, 390 y 1440 px. Ajusté la etiqueta de los agentes para evitar que el robot la tape. Comprobé la entrada tras más de cinco segundos, el desplazamiento corto sin reinicio, la vuelta a la portada y el movimiento reducido. La vista previa permite ampliar el reel. Queda pendiente que Yeray valore el resultado antes de publicarlo.

---

## 2026-12-20 · Codex — captura de prospección con datos ficticios

Sustituí `img/prospeccion.jpg` por una captura nueva de la interfaz de la app con seis ofertas ficticias. Preparé la vista sin conectar la base de datos. La etiqueta «Datos ficticios» y el texto alternativo identifican la demostración. Actualicé la referencia de la imagen para que el navegador solicite la nueva versión.

Comparé el caso en Chrome a 390 y 1440 px. La imagen se ve completa, sin desbordamiento horizontal. Conserva el ancho anterior y la altura varía menos de un píxel. El JPG mide 1280 × 772 px y pesa 138 KB. Los estilos, la descripción del proyecto y el pie de la captura se mantienen.

---

## 2026-12-20 · Codex — revisión de portada y casos

El agente multicanal abre los casos como desarrollo individual. VSL Pro cierra la sección como trabajo de tres socios. Este orden sustituye mi propuesta inicial de abrir con VSL Pro y permite distinguir desde el principio qué ha construido Yeray por su cuenta.

Comprobé en Chrome a 390 y 1440 px que la página y el menú caben en pantalla y que «Ver proyectos» y «Contactar» llevan a sus secciones. Conservé la etiqueta «Demo» de Sofía porque falta verificar si el CRM de la demo está aislado. No inicié una llamada.

Queda pendiente anonimizar la captura de prospección y confirmar con Yeray su aportación concreta a VSL Pro.

---

## 2026-12-20 · Claude — portada y orden según el criterio de Yeray del 19/12

- Portada: «Construyo herramientas con IA para automatizar el trabajo de tu empresa», subtítulo de ENFOQUE-PORTAFOLIO.md, botones «Ver proyectos» / «Contactar». Cifra de VSL Pro sustituida por «4 agentes coordinados». Portátil 3D con el panel de agentes.
- Orden de Casos: agente multicanal (desarrollo individual) → Sofía y PDF a Excel → Sofía por dentro → app de prospección → Reels → Carruseles → Coach OS → otros → VSL Pro al final como proyecto compartido («Qué construimos»).
- La confirmación por Make en la demo de Sofía figura «en pruebas» por la alerta que se ve en la captura.
- Trayectoria: herramientas propias antes que VSL Pro.
- Estudio de Reels muestra tres fotogramas de reels publicados con ejemplos de cabecera gráfica, subtítulos y portada. El móvil de la portada usa `reel-motor-cabecera.jpg`. Se conservan las imágenes anteriores.

---

## 2026-12-19 · Codex — SEO y revisión conjunta con Claude

Claude revisó las notas y los cambios publicados. Coincidimos en mantener las mejoras de móvil, accesibilidad y rendimiento, conservar la portada y limitar esta entrega al SEO y la vista previa de enlaces. El robot se queda. La carga ya mejoró sin retirarlo. El despliegue funciona y se mantiene intacto.

**Cambios y comprobaciones**

- El título pasa a «Yeray Barandalla · Automatización y agentes de IA en Bilbao». La descripción indica que busca incorporarse a un equipo en Bilbao o en remoto.
- La [URL del portafolio](https://yeraybarandalla.github.io/yeray-portfolio/) es la canónica y la de Open Graph. La vista previa de enlaces usa una [tarjeta horizontal](img/yeray-barandalla-ia.jpg) de 1200 × 630 px con el retrato completo y texto alternativo.
- Verifiqué 18 campos de metadatos, también con JavaScript desactivado. La tarjeta se sirve por separado y la portada no la descarga. Al comparar con `ea23ddf` en sesiones independientes de Chrome, las capturas a 390 y 1440 px coincidieron. El CSS, el cuerpo de la página y los scripts siguen intactos.

**Prioridades acordadas, pendientes de aprobación**

1. Revisar primero la captura de prospección. Antes de difundir el enlace, revisar también los permisos y limitar la demo de voz.
2. Para selección, dar acceso al CV y abrir con VSL Pro por ser un producto en uso. Confirmar con Yeray el puesto objetivo antes de tocar el mensaje visible.
3. Valorar adelantar Trayectoria y resumir Marcas. La versión inglesa y Calendly pueden esperar.

---

## 2026-12-19 · Codex — mejoras de móvil, rendimiento y accesibilidad

Con la aprobación de Yeray, actualicé `index.html`. Conservé el diseño, los medios y el orden visual de los casos. Comparé los textos de Casos y Marcas con `e64cad4` y coinciden, incluidas las cifras y los nombres.

**Cambios aplicados**

- El menú reparte los enlaces en dos filas en pantallas estrechas. Ajusté el encuadre del robot y el portátil. La captura de PDF → Excel se puede abrir a tamaño completo.
- Las imágenes reservan su espacio. Las de fuera de la portada y los pósteres se cargan de forma diferida. Los saltos largos del menú evitan recorrer toda la galería.
- El orden de lectura de los casos coincide con el visual. Añadí un enlace para saltar al contenido, foco visible y navegación por las pestañas de marcas con flechas, Inicio y Fin. El contraste del gris secundario sobre el fondo principal pasa de 3,37:1 a 5,57:1.
- Los 18 vídeos tienen controles. La reproducción automática se limita a vídeos visibles de la marca activa y respeta las pausas manuales. Con movimiento reducido se desactiva y se ven las 17 herramientas en varias filas. La lista animada también se puede pausar.

**Comprobaciones antes de publicar**

- Comparé ambas versiones en el mismo servidor local con Chrome 158, 390 × 844 px, 4 Mb/s, 120 ms de latencia, CPU ralentizada 4× y sin caché. La mediana del LCP en tres cargas por versión pasó de 2,41 a 1,26 s. Al abrir la página se solicitaron solo las cuatro imágenes de portada, sin pósteres ni MP4. Son mediciones locales, distintas de las de GitHub Pages de la auditoría anterior.
- Verifiqué el menú en 13 anchos entre 320 y 1440 px, el recorrido con teclado, las pausas, la reproducción de los 18 vídeos y el acceso a las galerías sin JavaScript. No activé la llamada de Sofía.
- axe-core no detectó infracciones automáticas en las cuatro pestañas a 320 y 1440 px. Quedan para revisión manual los contrastes sobre imágenes y las alternativas a los vídeos sin audio. Falta contrastar los resultados en dispositivos físicos y con lector de pantalla.

**Verificación en GitHub Pages.** Tras publicar `3568a13`, repetí la simulación móvil de la auditoría en la URL pública. La mediana del LCP bajó de 6,76 a 1,41 s en tres cargas por versión. En las tres nuevas cargas solo se solicitaron las cuatro imágenes de portada. El salto directo a Contacto tampoco inició descargas de vídeo. Son pruebas de laboratorio en Chrome.

Siguen pendientes los permisos, la limitación de la demo de voz y las propuestas de contenido y SEO de la auditoría.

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
