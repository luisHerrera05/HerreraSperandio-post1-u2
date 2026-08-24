# Post-contenido — Unidad 2: HTML5 Básico

## Descripción
Repositorio del laboratorio de la Unidad 2 de Programación Web —
Séptimo Semestre. Contiene dos partes: página de portafolio con
etiquetas semánticas de HTML5 (parte-1-pagina-semantica/) y
formulario de registro con validación nativa HTML5
(parte-2-formulario-registro/).

## Parte 1 — Página semántica
Página de portafolio personal que implementa header, nav, main,
section, article, aside y footer, con listas ul/ol/dl, un bloque
de multimedia (video con subtítulos WebVTT), una sección de
preguntas frecuentes con details/summary, y meta tags de SEO.
Ver parte-1-pagina-semantica/.

## Parte 2 — Formulario de registro
Formulario de registro universitario con más de 10 tipos de
input HTML5 (text, email, password, tel, url, date, number,
range, color, file, checkbox, radio, hidden, textarea, select)
agrupados en fieldsets, con validación nativa y atributos ARIA.
Ver parte-2-formulario-registro/.

## Decisiones de diseño

### 1. Estructura semántica de "Logros y Certificaciones" (Parte 1)
Se eligió la **Opción A**: cada logro como `<article>` independiente.
Se aplicó el criterio de la guía teórica (sección 2.3): "¿tiene
sentido por sí solo fuera del sitio?". Una certificación (por
ejemplo, un curso terminado o un reconocimiento) es información
autocontenida que tiene valor y sentido incluso si se extrae de
este portafolio — se podría citar en un CV, en LinkedIn o en otro
contexto sin perder significado. Por eso cada logro se marca como
contenido redistribuible por sí mismo, igual que los proyectos de
la sección anterior.

### 2. Formato multimedia de la introducción personal (Parte 1)
Se eligió la **Opción A**: video con subtítulos WebVTT vía `<track>`.
El video permite comunicar más que el audio solo (expresión,
lenguaje corporal, contexto visual), lo cual encaja mejor con el
propósito de una introducción personal en un portafolio. A cambio
de ese mayor peso de producción, se implementó el archivo
`.vtt` sincronizado como recurso de accesibilidad exigido por el
principio "Perceptible" de WCAG (guía 7.1), garantizando que el
contenido hablado también esté disponible como texto sincronizado
para personas sordas o con hipoacusia.

### 3. Marcado del campo opcional "teléfono" (Parte 2)
Se eligió la **Opción A**: texto "(opcional)" visible dentro del
`<label>`. Esta alternativa comunica la opcionalidad del campo a
cualquier usuario de forma inmediata y visual, sin depender de que
el navegador o el lector de pantalla expongan correctamente la
relación `aria-describedby`. Es la opción más simple y robusta
frente a variaciones de soporte de tecnologías de asistencia,
aunque añade una palabra extra al texto del label.

## Cómo visualizar el proyecto
1. Clonar el repositorio: `git clone [URL-del-repo]`
2. Abrir la carpeta en Visual Studio Code
3. Clic derecho en index.html o registro.html → "Open with Live Server"

## Capturas de pantalla
![Página principal](parte-1-pagina-semantica/img/captura-01.png)
![Formulario completo](parte-2-formulario-registro/img/captura-01.png)
