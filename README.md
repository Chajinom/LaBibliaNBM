# LaBibliaNBM

<p align="center">
  <a href="#espanol"><strong>Español</strong></a>
  |
  <a href="#english"><strong>English</strong></a>
</p>

> Then God said to him: “Look, I am making a covenant. Before all your people I will do wonders that have never been seen in any nation on earth. All the people among whom you live will see the work of the Lord, because what I will do through you will be awe-inspiring.”<br>
> — Exodus 34:10, English rendering of LaBibliaNBM

> Entonces Dios le dijo: —Mira, yo hago un pacto. Delante de todo tu pueblo haré maravillas que no se han visto en ninguna nación de la tierra. Todo el pueblo entre el que vives verá la obra del Señor, porque lo que yo haré por medio de ti será imponente.<br>
> — Éxodo 34:10, LaBibliaNBM

---

<a id="english"></a>

## English

**LaBibliaNBM** is a complete Bible paraphrase in contemporary Latin American Spanish, written to sound clear, direct and close — as if a friend were telling you the story in a café.

> **Status:** public edition in active development. All 66 books of the Protestant canon are included; editorial review continues.

### Why this project exists

Many modern Bible translations are protected by copyright. Even free projects, nonprofit apps and small commercial products often need permissions, licenses or subscriptions before they can distribute them.

LaBibliaNBM exists to offer an open alternative: a biblical text that anyone may read, copy, print, translate, adapt and reuse in software, with or without commercial purposes, without asking permission.

The project began from the tradition of the old public-domain Reina-Valera. From that starting point, the text was modernized, editorially rewritten and paraphrased in present-day Latin American Spanish. This repository publishes only the open editorial text, not internal working materials or copyrighted source materials.

### How we got here

LaBibliaNBM was not produced in a single automatic pass. It is the result of a long iterative editorial process:

1. starting from a public-domain Spanish biblical tradition;
2. modernizing archaic language and restructuring the text for contemporary reading;
3. dividing the Bible into verse-level and pericope-level editions;
4. developing editorial rules for voice, factual preservation, neutral Latin American Spanish, names, numbers, measurements and cross-chapter references;
5. using AI-assisted drafting and auditing alongside human editorial judgment;
6. building project tooling, including **BibleParaphrase Studio**, to organize, review and produce biblical paraphrase more systematically;
7. repeatedly checking chapter coverage, verse numbering, internal consistency, formatting, factual details and readability;
8. publishing the first open snapshot: **pericopes v31** and **verse-by-verse v29**.

The history matters because the goal was never merely to generate text quickly. The goal was to create a readable, useful and openly reusable Spanish Bible paraphrase — and to leave the door open for others to improve it, translate it and build upon it. Read the fuller project history in [HISTORY.md](HISTORY.md).

### What is included

#### `pericopas/`

Pericope or scene edition, corresponding to editorial version **v31**. It is designed for continuous reading: the text is grouped by narrative or thematic units, with headings and biblical reference ranges.

#### `versiculos/`

Verse-by-verse edition, corresponding to editorial version **v29**. It is designed for lookup, search, applications, comparison with other Bibles and technical reuse.

The two editions share the spirit of the project, but they are not necessarily identical word for word: they represent different states of the editorial work.

### Format conventions

In `pericopas/`:

- `##` marks the heading of each scene.
- `**Book chapter:verse - Book chapter:verse**` gives the biblical range.
- `---` separates one pericope from the next.
- `---CAP---` is a technical marker indicating an internal chapter boundary when a pericope crosses chapters. Applications may use it to reconstruct references or simply omit it when displaying the text.

In `versiculos/`:

- `## Capítulo N` begins each chapter.
- `**N**` at the beginning of a line marks the verse number.

### License: CC0 1.0 Universal

LaBibliaNBM is published under **CC0 1.0 Universal**. To the extent allowed by law, the text is dedicated to the public domain.

You may:

- copy and redistribute it;
- print it;
- translate it into any language;
- adapt, summarize or reorganize it;
- use it in applications, websites, audio, video or AI systems;
- use it commercially;
- do all of this without permission and without paying royalties.

Attribution is **not required**. If you voluntarily wish to acknowledge the project, you may cite it like this:

> LaBibliaNBM, open Bible text in Spanish, CC0 1.0.<br>
> https://github.com/Chajinom/LaBibliaNBM

### Translate it into any language

Yes — **every language is welcome**.

One of the goals of LaBibliaNBM is to serve as an open base for new translations and adaptations. You may translate all or part of it into any language, publish the result under the license you prefer, and use it for any purpose. You are not required to use CC0, contribute the translation back, or mention this project — although all those things are welcome.

If you start a translation and want others to find it, open an issue with:

- the target language;
- the repository or project link;
- the status of the translation;
- whether you are looking for collaborators.

### Current translation preview

An English pericope translation is already underway at [`translations/en/pericopas/`](translations/en/pericopas/). It currently includes twelve complete books: Ruth plus the New Testament books from Matthew through Philippians. It is a draft preview, not a finished English edition. See [`translations/en/README.md`](translations/en/README.md).

### Editorial caution

LaBibliaNBM is a **paraphrase**, not a literal translation or an academic edition of the original languages. For exegesis, academic work or precision doctrinal decisions, compare it with formal translations and with the Hebrew, Aramaic and Greek text.

### Contribute

Corrections, observations and proposals are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

---

<a id="espanol"></a>

## Español

**LaBibliaNBM** es una paráfrasis completa de la Biblia en español latinoamericano, escrita para lectura contemporánea: clara, directa y cercana, como si un amigo la contara en un café.

> **Estado:** edición pública en desarrollo. Los 66 libros del canon protestante están incluidos; la revisión editorial continúa.

### Nuestro Rhema

> Entonces Dios le dijo: —Mira, yo hago un pacto. Delante de todo tu pueblo haré maravillas que no se han visto en ninguna nación de la tierra. Todo el pueblo entre el que vives verá la obra del Señor, porque lo que yo haré por medio de ti será imponente.<br>
> — Éxodo 34:10, LaBibliaNBM

Este es el versículo Rhema del proyecto: la convicción de que lo que Dios hace delante de su pueblo también puede abrir camino para que su Palabra llegue a todos los idiomas.

### Por qué existe

Muchas traducciones bíblicas modernas están protegidas por copyright. Incluso un proyecto gratuito, una aplicación sin fines de lucro o un producto comercial pequeño pueden necesitar permisos, licencias o suscripciones para distribuirlas.

LaBibliaNBM nace para ofrecer una alternativa abierta: un texto bíblico que cualquier persona pueda leer, copiar, imprimir, traducir, adaptar y usar en software, con o sin fines comerciales, sin pedir permiso.

El punto de partida es la tradición Reina-Valera antigua, de dominio público. A partir de esa base, el texto fue modernizado, reelaborado editorialmente y parafraseado en un español latinoamericano actual. Este repositorio publica únicamente el texto editorial abierto, no materiales internos de trabajo ni fuentes protegidas por copyright.

### Cómo llegamos hasta aquí

LaBibliaNBM no nació de una sola pasada automática. Es el resultado de un proceso editorial largo e iterativo:

1. partir de una tradición bíblica española de dominio público;
2. modernizar el lenguaje arcaico y reorganizar el texto para la lectura contemporánea;
3. construir una edición por versículos y una edición por perícopas;
4. desarrollar reglas editoriales para la voz, la preservación de datos, el español latinoamericano neutro, los nombres, números, medidas y referencias entre capítulos;
5. combinar borradores y auditorías asistidos por inteligencia artificial con criterio editorial humano;
6. desarrollar herramientas del proyecto, entre ellas **BibleParaphrase Studio**, para organizar, revisar y producir paráfrasis bíblicas de forma más sistemática;
7. verificar repetidamente la cobertura de capítulos, la numeración de versículos, la coherencia interna, el formato, los datos factuales y la legibilidad;
8. publicar esta primera entrega abierta: **perícopas v31** y **versículos v29**.

Contar este camino importa porque el objetivo nunca fue solamente generar texto rápido. El objetivo fue crear una paráfrasis bíblica en español que fuera legible, útil y abiertamente reutilizable, dejando la puerta abierta para que otras personas la mejoren, la traduzcan y construyan sobre ella. Lee la historia más completa en [HISTORY.md](HISTORY.md).

### Qué contiene

#### `pericopas/`

Edición por perícopas o escenas, correspondiente a la edición editorial **v31**. Está pensada para lectura continua: agrupa el texto por unidades narrativas o temáticas, con títulos y rangos de referencia.

#### `versiculos/`

Edición versículo por versículo, correspondiente a la edición editorial **v29**. Está pensada para consulta, búsqueda, aplicaciones, comparación con otras Biblias y reutilización técnica.

Las dos ediciones comparten el espíritu del proyecto, pero no son necesariamente idénticas palabra por palabra: representan estados distintos del trabajo editorial.

### Convenciones de formato

En `pericopas/`:

- `##` encabeza el título de cada escena.
- `**Libro capítulo:versículo - Libro capítulo:versículo**` indica el rango bíblico.
- `---` separa una perícopa de la siguiente.
- `---CAP---` es un marcador técnico que indica una frontera interna de capítulo cuando una perícopa atraviesa capítulos. Las aplicaciones pueden usarlo para reconstruir la referencia o simplemente omitirlo al mostrar el texto.

En `versiculos/`:

- `## Capítulo N` encabeza cada capítulo.
- `**N**` al inicio de línea marca el número de versículo.

### Licencia: CC0 1.0 Universal

LaBibliaNBM se publica bajo **CC0 1.0 Universal**. En la medida permitida por la ley, el texto se dedica al dominio público.

Esto significa que puedes:

- copiarlo y redistribuirlo;
- imprimirlo;
- traducirlo a cualquier idioma;
- adaptarlo, resumirlo o reorganizarlo;
- usarlo en aplicaciones, sitios web, audio, video o inteligencia artificial;
- usarlo con fines comerciales;
- hacerlo sin pedir permiso y sin pagar regalías.

La atribución **no es obligatoria**. Si deseas reconocer el proyecto voluntariamente, puedes citarlo así:

> LaBibliaNBM, texto bíblico abierto en español, CC0 1.0.<br>
> https://github.com/Chajinom/LaBibliaNBM

### Tradúcela a cualquier idioma

Sí: **todos los idiomas son bienvenidos**.

Uno de los objetivos de LaBibliaNBM es servir como base abierta para nuevas traducciones y adaptaciones. Puedes traducir todo el texto o partes de él a cualquier idioma, publicar el resultado bajo la licencia que prefieras y usarlo para cualquier propósito. No estás obligado a usar CC0, ni a devolver la traducción a este repositorio, ni a mencionar este proyecto, aunque todas esas cosas son bienvenidas.

Si empiezas una traducción y quieres que otras personas la encuentren, abre un issue con:

- el idioma de destino;
- el enlace al repositorio o proyecto;
- el estado de la traducción;
- si estás buscando colaboradores.

### Avance de traducción actual

Ya está en marcha una traducción inglesa de las perícopas en [`translations/en/pericopas/`](translations/en/pericopas/). Por ahora incluye doce libros completos: Rut más los libros del Nuevo Testamento desde Mateo hasta Filipenses. Es un borrador de avance, no una edición inglesa terminada. Consulta [`translations/en/README.md`](translations/en/README.md).

### Advertencia editorial

LaBibliaNBM es una **paráfrasis**, no una traducción literal ni una edición académica de las lenguas originales. Para estudio exegético, trabajo académico o decisiones doctrinales de precisión, conviene compararla con traducciones formales y con el texto hebreo, arameo y griego.

### Contribuir

Las correcciones, observaciones y propuestas son bienvenidas. Consulta [CONTRIBUTING.md](CONTRIBUTING.md).
